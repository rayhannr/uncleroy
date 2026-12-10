---
title: 'Hajj Ticket War Part 7: High-Level Design'
image: ./images/hajj-ticket-war-part-7.webp
imageCaption: 'An image with the text "hajj ticket war part 7: high-level design"'
imageLink: https://unsplash.com/photos/ornate-teal-building-interior-with-multiple-floors-and-columns-qkBLawJcAqQ
imageCredit: Ameer Albahouth
description: The components, the database, and how many replicas the peak needs
metaDescription: Part 7 of a hajj ticket war series. The load profile, the case for Postgres, where Redis and read replicas fit, and how many instances the peak of stages 3 and 4 needs.
status: published
publishedAt: 2026-12-10T14:49:08.990Z
---

[Part 4](/blog/hajj-ticket-war-part-4#the-number-that-limits-the-design) found the hard part, one seat counter per province under a burst. [Part 5](/blog/hajj-ticket-war-part-5#quota-and-the-seat-counter) built the tables around it and [part 6](/blog/hajj-ticket-war-part-6#one-rule-for-every-move) made every status change safe. This part picks the components and puts them together.

## The load profile

Most of the season is quiet. The busiest of stages 0 to 2 is stage 1, which invites about 200k pilgrims, roughly the national quota. [Part 4](/blog/hajj-ticket-war-part-4#stages-0-1-and-2-are-light) assumed a fifth of them pay in the first 10 minutes. That's 40k payments in 600 seconds, or about 67 a second.

Stage 0 has no payments and stage 2 only invites as many people as there are seats left. Nobody competes for a seat in any of them, so the design only has to be careful in stages 3 and 4.

| | Stage 3 | Stage 4 |
|---|---|---|
| Reads | 240k a second at 10% ready | About 500k a second, using part 4's reload assumption on its 1 million people |
| Seat requests | 24k a second in the first 10 seconds | About 50k a second in the first 10 seconds |
| Writes that succeed | 1k in total | Up to 203k in total |
| What hurts | Thousands of requests a second for seats that are already gone | Thousands of successful updates to one row |

These are the assumptions from [part 4](/blog/hajj-ticket-war-part-4#reads-and-writes), so the 10% ready is a scenario and not a forecast. The two stages fail in different ways and the design has to handle both.

## The components

A request goes through these, from the outside in:

| Component | Job |
|---|---|
| Load balancer | Spreads requests over the servers |
| Waiting room | Holds the crowd and lets people in at a rate the core can take |
| API servers | Run the checks from [part 6](/blog/hajj-ticket-war-part-6#checks-before-a-reservation) and the transactions |
| Redis, counters | The gate in front of each province's seat counter |
| Redis, cache | Data that changes fast and can be a little out of date |
| Postgres primary | Every write and the source of truth |
| Postgres replicas | Reads that need data from the tables |
| Payment provider | Takes the money, outside our system |

The waiting room is its own stateless service behind its own load balancer. It scales on its own because it takes the whole burst and each request it handles is cheap. A later part covers it.

There is no CDN. The servers and the pilgrims are both in Indonesia, so latency isn't the reason to add one. The static files come from the same servers. A CDN could take static traffic off the bandwidth from [part 4](/blog/hajj-ticket-war-part-4#bandwidth), but it's optional.

## Why Postgres

Postgres is the database. The guarantees in [part 5](/blog/hajj-ticket-war-part-5) come from a row lock, a `CHECK`, a partial unique index, and one transaction that covers the reservation and the counter. The data is small, about 1.2 GB for the whole queue. The writes are bounded by the seats, roughly 600k in a season as [part 6](/blog/hajj-ticket-war-part-6#where-each-move-runs) counted. A database that enforces those rules is enough, and one built for huge volume isn't needed.

I looked at four others:

| Database | Why not |
|---|---|
| MySQL | No partial index, so one active reservation per pilgrim needs a generated column. `CHECK` is only enforced from 8.0.16. It works with workarounds and Postgres needs none |
| DynamoDB | A single item takes at most 1k writes a second. East Java's counter sees about 4.8k a second of requests in the first 10 seconds if every one reaches it |
| MongoDB | An update to one document is atomic, which fits the counter. I didn't check how multi-document transactions hold up when the reservation and the counter have to commit together |
| Redis | Replication is asynchronous, so a failover can lose the last increments. Losing them means giving out seats that don't exist, which [part 3](/blog/hajj-ticket-war-part-3#what-it-must-never-do) forbids |

Postgres costs a hot row. Every seat request in stage 4 updates one row per province and they queue behind each other's row lock. I haven't measured how many a second one row takes, and published benchmarks disagree. That belongs to the load testing part. The next section covers the design's answer in the meantime.

## Redis in front of the counter

Redis sits between the traffic and the Postgres seat counter during stages 3 and 4. If a province has sold out, Redis rejects the request without touching Postgres. Postgres stays the source of truth and its `CHECK` remains the final guard.

Lock waits do not explain why Redis helps in stage 3. Redis can stop requests after the seats are gone. That leaves Postgres to handle only the few requests that might still succeed.

An update waits for a row lock only when seats remain and another transaction is changing the counter. East Java's 200 seats in stage 3 sell out at 4.8k requests a second. It takes about 40 ms. After that, most requests should be rejected by Redis instead of reaching Postgres.

Stage 4 puts the heavier load on the hot row. Thousands of updates a second can all succeed against the same province counter. Redis may protect stage 3 from useless traffic, but we cannot know how much help it gives without a load test.

Redis cannot replace Postgres as the authority. Its copies replicate asynchronously, so a backup can miss recent updates. During a failover, Redis rebuilds the counter from the reservation rows using the background check in [part 5](/blog/hajj-ticket-war-part-5#quota-and-the-seat-counter). Stages 0 to 2 don't use Redis as a gate because they are invitations and not races.

## Reads, cache, and replicas

At 240k reads a second against 24k seat requests, the reads outnumber the writes 10 to 1 at the peak. The primary shouldn't serve them.

They split in two. Redis caches what changes fast and can be a little out of date, such as whether a stage is open, roughly how many seats are left, and a pilgrim's place in the waiting room. Postgres replicas serve reads that need table data, such as a pilgrim's own status and reservation history.

A replica lags behind the primary, so what it returns is for display only. The checks inside the reservation transaction run on the primary, as [part 6](/blog/hajj-ticket-war-part-6#checks-before-a-reservation) said because a check on stale data can let in someone who shouldn't be. The cache has the same limit. It can turn someone away early and it never lets someone in.

The cache adds its own costs. It can be out of date, entries have to be invalidated, and it is one more place that has to agree with the database.

Between the API servers and the primary sits a connection pooler. A pool keeps database connections open for reuse. Many API requests share a few connections, so Postgres does not need to create one connection for every request.

## How many instances

Cost depends on how many instances the peak needs. Three numbers are assumptions I can't back with data. One cache node handles 100k reads a second, one replica handles 5k, and the cache answers 95% of reads. The read numbers come from [part 4](/blog/hajj-ticket-war-part-4#reads-and-writes) and each scenario scales them from the 10% case.

| Ready | Reads a second | Cache nodes | Reads that reach replicas | Replicas |
|---|---|---|---|---|
| 5% | 120k | 2 | 6k | 3 |
| 10% | 240k | 3 | 12k | 4 |
| 25% | 600k | 6 | 30k | 7 |

Stage 4 has about 500k reads a second. With the same assumptions, 475k of them go to the cache (5 nodes) and 25k reach replicas (5 plus the spare, so 6), close to the 25% row and well above the 10% one. Part 4 doesn't estimate stage 4 reads, so that figure is my extension of its reload assumption.

The replica count includes one spare, so losing a replica doesn't drop the capacity below the load. A replica also has to be there for failover, so there is at least one even when the load is small. If the cache answered 90% of reads, the 10% scenario would send 24k a second to replicas and need 6.

The seat counters get their own Redis node and a replica for it, apart from the cache nodes. A busy cache can't slow down the gate that way.

The peak lasts minutes in each stage and the schedule is announced months before. So the capacity can go up before stages 3 and 4 and come down after. Only the peak count matters for sizing, and it isn't paid for all season.

The API servers are stateless and scale out. I don't size them here because the waiting room decides how many requests reach them.

## What this gives up

The hot row is still there. The Redis gate works around it and leaves it in place. There is more to run, more to keep in agreement, and a cache that can be wrong for a moment. Every number in the table above rests on an assumption until a load test replaces it.

Next is the hot counter with Redis.
