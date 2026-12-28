---
title: 'Hajj Ticket War Part 12: The Waiting Room'
image: ./images/hajj-ticket-war-part-12.webp
imageCaption: 'An image with the text "hajj ticket war part 12: the waiting room"'
imageCredit: Imam Abiyyu
imageLink: https://unsplash.com/photos/a-gazebo-with-benches-and-lights-in-the-evening-R50mTvhtf0M
description: A waiting room controls how quickly reservation requests reach the API
metaDescription: Part 12 of the Hajj ticket war series. A waiting room limits how many reservation requests reach Redis and Postgres during the burst.
status: draft
---

[Part 8](/blog/hajj-ticket-war-part-8) put Redis in front of the province seat counters. If too many requests pass through at once, the API servers or connection pool can run out of capacity. This part adds a waiting room to control their arrival rate.

## The burst needs a buffer

At the start of stage 3, many ready pilgrims reload within seconds. [Part 4](/blog/hajj-ticket-war-part-4#reads-and-writes) estimated about 24k seat requests a second for the first 10 seconds. Stage 4 could reach about 50k a second.

Sending that burst straight to Redis and Postgres risks exhausting API capacity and database connections. The waiting room sits between the load balancer and the API.

![Pilgrims enter a waiting room, a controlled admission stream reaches the API servers, and the API servers pass eligible requests to Redis and Postgres](./images/hajj-waiting-room-flow.svg)

The waiting room is a stateless service on its own server. It keeps queue entries and permits in a separate Redis instance, apart from the instance that gates province seat counters.

The room records a waiting identity and issues a short-lived permit when that pilgrim is admitted. The API then uses [Redis' cache](/blog/hajj-ticket-war-part-7#reads-cache-and-replicas) to reject obvious failures, such as a closed stage. A permit controls when a pilgrim can try, not their eligibility.

## Admission order

A strict first-in-first-out queue rewards whoever reaches the service first, including small differences in connection speed. A pure lottery ignores who joined earlier.

A compromise is to divide arrivals into short windows, process those windows in order, then randomize the order among pilgrims who joined in the same window. If a window is larger than the available capacity, its remaining pilgrims stay ahead of later arrivals. Once a window closes and its order is fixed, the page can show each pilgrim's position in the province-and-stage queue. That position changes as permits are issued or expire. It does not promise a wait time because that depends on the admission rate.

The room tracks a small set of states:

| State | Meaning |
|---|---|
| `waiting` | Waiting for a permit |
| `admitted` | Holds a current permit |
| `reserving` | Reservation request is in progress |
| `completed` | Request has a final result |
| `expired` | Permit window ended |
| `removed` | Left the room or joined under a duplicate identity |

A permit expires if the pilgrim does not start a reservation within the window.

![A waiting pilgrim receives an admission permit, starts reservation work, and moves to completed. Expiry or removal ends the permit](./images/hajj-waiting-room-states.svg)

Redis sorted sets can hold one waiting list per province and stage for the waiting room. Each entry is ordered by its arrival window and a random rank assigned once to that identity. Retries keep the same rank. An atomic Redis operation checks the rate and in-flight limits before issuing a short-lived permit to the next identity.

## Rate and concurrency

When Redis marks a province sold out, the room stops issuing permits for it. Load tests establish the admission rate and in-flight cap the API and Postgres can sustain.

A fixed release of permits once a second can still create a burst. A token bucket spreads permits over time and stops when empty. Load tests determine its rate.

A rate limit controls how quickly requests arrive, not how many remain in progress. Slow requests can still pile up inside the API, so the room also caps concurrent work.

## Retries and identity

Each pilgrim has one join key for the season. Rejoining returns the existing entry instead of adding another. While a permit is valid, retries return that permit instead of using another slot.

Permits are tied to the season, province, stage, and admission window. The API rejects an expired permit or one replayed for a different province or stage. These checks prevent duplicate tabs from taking extra capacity.

## Stage 3 and stage 4 need different limits

Stage 3 sends far more requests than can win. [Part 7](/blog/hajj-ticket-war-part-7) estimates about 1k successful updates in total. As provinces sell out, Redis can reject the losing requests. The waiting room protects the API during the opening burst.

Stage 4 has a different problem. [Part 4](/blog/hajj-ticket-war-part-4#stage-4-without-the-old-queue) describes a future when the old queue is gone and new registrants compete for the full quota. The waiting room has to pace successful writes as seats remain and limit concurrent work when Postgres slows down.

The next part deals with bot traffic and authentication.
