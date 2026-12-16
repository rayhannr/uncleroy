---
title: 'Hajj Ticket War Part 8: Redis and the Hot Counter'
image: ./images/hajj-ticket-war-part-8.webp
imageCaption: 'An image with the text "hajj ticket war part 8: redis and the hot counter"'
imageCredit: Mahbub Mishu
imageLink: https://unsplash.com/photos/brown-wooden-door-on-gray-concrete-wall-BDH9DxB9s6U
description: Redis gates the seat counter without becoming the source of truth
metaDescription: Part 8 of the Hajj ticket war series. Redis can reject sold-out seat requests quickly, but Postgres remains the authority for reservations and the seat counter.
status: published
publishedAt: 2026-12-16T14:42:38.2602776Z
---

[Part 7](/blog/hajj-ticket-war-part-7#redis-in-front-of-the-counter) put Redis in front of the province seat counters. This part fills in that gate. It covers the Redis state, its atomic operations, the work that reaches Postgres, and the behavior after the two systems disagree.

## Redis decisions

The gate only answers whether a request should continue. It does not create the reservation and it does not decide the pilgrim is eligible.

Redis keeps a counter for each province and season.

The counter starts at `seats_total - seats_taken`. For East Java in [the part 1 example](/blog/hajj-ticket-war-part-1#rules-per-stage), that is 40k in stage 0. Redis can reject the request when the value is zero or lower than the requested seats.

This check is local to Redis. It happens before the API server starts the reservation transaction and before the request reaches the [province's hot row](/blog/hajj-ticket-war-part-5#quota-and-the-seat-counter) in Postgres.

## Redis atomic operation

A pair of pilgrims asks for two seats. A normal read followed by a subtraction would let two requests read the same remaining seat count and both pass.

Redis needs one atomic operation that checks and changes the remaining count. In the script, `remaining_seats` is Redis's available inventory and `requested_seats` is the number in the current user's request.

```lua
local remaining_seats = tonumber(redis.call("GET", KEYS[1]))
local requested_seats = tonumber(ARGV[1])

if remaining_seats == nil or remaining_seats < requested_seats then
  return 0
end

redis.call("DECRBY", KEYS[1], requested_seats)
return 1
```

Redis runs the script as one operation. It cannot switch to another script in the middle of it. The gate either reserves all requested seats or reserves none.

A successful Redis result means the request has permission to continue. It does not mean it owns the seats. The Postgres transaction still has to insert the reservation and update the source-of-truth counter.

## The two-stage flow

For a seat request, the API server runs these steps.

1. Run the [cheap checks for stage, readiness, health, and active reservations](/blog/hajj-ticket-war-part-6#checks-before-a-reservation).
2. Ask Redis to reserve the requested number of seats atomically.
3. If Redis rejects the request, return that no seat remains.
4. If Redis accepts it, start the Postgres transaction.
5. Insert the reservation and run the [conditional quota update](/blog/hajj-ticket-war-part-5#quota-and-the-seat-counter).
6. Commit the transaction.
7. If the transaction fails or rolls back, add the requested seats back to Redis.

The Redis check makes the Postgres counter less busy, but it is only an optimization. The conditional update in Postgres remains the final guard.

```sql
UPDATE quota
SET seats_taken = seats_taken + $1
WHERE id = $2
  AND seats_taken + $1 <= seats_total;
```

Two processes can still race. Redis may say a seat is available while Postgres says it is not. Redis has the cheaper check, so it is stale about the result. Postgres decides whether the reservation commits.

## Stage 3 uses the gate for its main traffic

Stage 3 has few seats but many ready pilgrims. After Redis reaches zero, it can turn away later requests without touching Postgres.

[The 1k seats nationwide](/blog/hajj-ticket-war-part-4#stage-3-is-the-burst) are spread across province counters. Each province can reject local traffic before those requests reach its hot Postgres row.

Redis also limits retries. A user who repeats the same request has already used no new Redis capacity after the counter reaches zero. A successful result still needs a reservation check, so Redis should not create a reservation by itself.

Stage 4 has a different load. It can have successful updates as seats continue to change during its window. Redis will still stop traffic after it reports zero, but it cannot remove all Postgres contention while seats remain.

## Rollback is part of the gate

Redis and Postgres have separate transactions. A Redis decrement can happen even if Postgres rolls back the reservation for [one of the five checks](/blog/hajj-ticket-war-part-6#checks-before-a-reservation) or for a database failure.

The failed request has to give those seats back. The rollback script below does that.

```lua
redis.call("INCRBY", KEYS[1], tonumber(ARGV[1]))
```

An idempotency key matters here. A payment retry or a duplicate API request must not add the seats back twice after Redis accepted the first request.

The reservation id can record whether Redis reserved, committed, or released the seats. The release operation should be conditional on that reservation's key, so a delayed retry cannot release seats owned by a later attempt.

This is a compensating action, not an atomic distributed transaction. Redis can be unavailable, but PostgreSQL can still find out whether a seat exists.

## Redis gets ahead of Postgres

Redis usually decrements before the reservation transaction commits. It can therefore show fewer seats than Postgres believes are available.

That delay is acceptable for the gate because Redis is allowed to turn people away. It is not allowed to let in a seat that Postgres rejects. The [`CHECK` and conditional update](/blog/hajj-ticket-war-part-5#quota-and-the-seat-counter) keep the source of truth safe.

Redis may become too far ahead because requests spend time in Postgres or because transactions fail. The API should let the next request continue only as Redis permits. A [background reconciliation](/blog/hajj-ticket-war-part-5#quota-and-the-seat-counter) can repair Redis from Postgres, but it must not run against stale replica data.

The reconciliation reads the primary, as in this SQL.

```sql
SELECT seats_total, seats_taken
FROM quota
WHERE province_id = $1
  AND season = $2;
```

It sets Redis to `seats_total - seats_taken`. This repair is safe only when the reconciliation value is authoritative and another reconciliation is not writing an older snapshot afterward.

## Redis falls behind Postgres

Postgres can sell seats faster than Redis learns about them. That happens if Redis was unavailable or if a transaction committed but a Redis update failed.

Redis can still allow too many requests to reach Postgres. Redis is then a loose prefilter, not a reservation system. Postgres rejects the excess requests and the reconciliation process restores the counter.

Redis cannot become more permissive during a failover. A stale replica might contain an old higher counter and allow requests that Postgres would reject. The reservation transaction is still the final check, but the extra traffic can put the hot row back under pressure.

## Expiry and withdrawal give seats back

A [held reservation](/blog/hajj-ticket-war-part-6#one-rule-for-every-move) expires and a paid seat can be withdrawn. Those moves increase the number of available seats.

The expiry job or withdrawal transaction should update Postgres first, then add the returned seats to Redis. A transaction that changes the counter in Postgres does so with the same conditional rules covered in [part 6](/blog/hajj-ticket-war-part-6#one-rule-for-every-move).

Redis should add seats only after the Postgres move has committed. If it cannot do that, the reconciliation job will eventually replace the Redis value from the primary.

The return operation must not run twice. The [reservation status change](/blog/hajj-ticket-war-part-6#one-rule-for-every-move) is the idempotency point. Only a successful move from `held` to `expired` or from `paid` to `withdrawn` releases those seats.

## Failover is a rebuild problem

Redis is not the source of truth, so its failover is not the same as a database failover. A backup that missed recent decrements must not keep serving old seat values.

On promotion or restart, Redis rebuilds province counters from the Postgres primary. It may also isolate the gate until rebuilding finishes. It is safer to let Postgres reject the extra traffic briefly than to let stale Redis data overestimate available seats.

Redis replicas can continue to handle reads, but the counter that accepts a decrement should have one authoritative owner. Automatic failover has to prevent split-brain writes where an old primary and a new primary both accept decrements.

## Redis benefits and costs

Redis keeps the sold-out province counters away from Postgres. It turns most stage 3 requests into one fast Redis operation and leaves the small number of real contenders to the database.

It also adds another state machine. Redis can be ahead or behind Postgres, reconciliation can be stale, retries need idempotency, and failover needs a rebuild. The benefit comes only if Redis protects the rows that would otherwise receive the entire failed traffic.

Postgres remains responsible for the seat. Redis decides whether a request is worth sending to it.

The next part covers the waiting room that regulates traffic to this gate.
