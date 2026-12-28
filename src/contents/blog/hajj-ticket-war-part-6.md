---
title: 'Hajj Ticket War Part 6: State Machine'
image: ./images/hajj-ticket-war-part-6.webp
imageCaption: 'An image with the text "hajj ticket war part 6: state machine"'
imageLink: https://unsplash.com/photos/a-large-sign-in-a-city-uMDxBiDzG1w
imageCredit: Ghulam Sarvar
description: The statuses a reservation moves through and the checks before payment
metaDescription: Part 6 of a hajj ticket war series. The reservation and payment statuses, the order of checks before a seat is held, and how every status change stays safe when two processes race.
status: published
publishedAt: 2026-11-30T14:06:29.000Z
---

[Part 5](/blog/hajj-ticket-war-part-5#reservation) left the `status` columns on reservation and payment empty on purpose. This part fills them in and covers the checks that decide whether a reservation can be made at all.

The state machine is on the reservation. The payment has a small one of its own.

## Checks before a reservation

Creating a reservation goes through five checks:

1. The stage is open and the pilgrim belongs to it.
2. The pilgrim is ready for this season. Only stages 2 to 4 need this.
3. The health check is still valid.
4. The pilgrim has no other active reservation this season.
5. A seat is left.

Stage 1 skips check 2. Nobody re-registers there, so the reservation is created when the pilgrim opens the payment screen and the seat already follows the schedule. It holds the seat until `expires_at` and how long that is comes in a later part.

A pair of pilgrims is one reservation with two seats, as in [part 5](/blog/hajj-ticket-war-part-5#reservation), so the statuses below apply to the pair as a whole. How its two payments work comes in a later part.

The five checks run in one transaction and the order is on purpose. We start with the cheapest, checks 1 to 3, which only read a pilgrim row and a stage row. Check 4 is the partial unique index from [part 5](/blog/hajj-ticket-war-part-5#reservation), which fails at insert if the pilgrim already has a reservation that's `held` or `paid`. Check 5 is the counter update, the only one that takes a lock.

The database holds a row lock until that transaction ends. So the counter update is the last statement and the transaction commits right after it. If it updates no row, the whole transaction rolls back, including the reservation insert.

Checks 1 to 3 can also be answered early from a cache, to turn away the obvious failures without touching the primary database, the one that takes the writes.

But the cache can be out of date. It might still show a stage as open after it closed, or miss a health check that was just updated. So the cache only turns people away and the real checks still run in the transaction on the primary.

How long a health check stays valid decides what losing costs. I didn't find a rule, so I assume about 3 months. A pilgrim has to time the checkup so it's still valid on the day of the stage and `health_check_valid_until` holds that date.

Someone who loses stage 3 pays for a new checkup the next season. At [10% ready](/blog/hajj-ticket-war-part-4#stage-3-is-the-burst) there are about 480 people for each of the 1k seats nationwide, so almost everyone who gets ready loses. This design doesn't remove the cost of a wasted checkup, but nobody is forced to pay it.

Everyone in stage 3 is scheduled more than 4 years out and gets their own turn in stage 1 or 2 without a war. Playing stage 3 is a choice to try to skip ahead.

## Reservation statuses

A reservation that passes the checks starts as `held`. These are all the statuses it can have:

| Status | Meaning |
|---|---|
| `held` | The reservation waits for payment while it holds seats or counts as a reserve |
| `paid` | The payment succeeded. For a seat this is final. For a reserve it means paid, with no seat yet |
| `expired` | The pilgrim didn't pay before `expires_at` and the seats went back |
| `withdrawn` | A paid pilgrim gave up before registration closed and the seat went back |
| `promoted` | A paid reserve that got a seat |
| `rolled` | A paid reserve that got no seat before registration closed and carries into stage 0 next season |

![A reservation starts as held when the pilgrim passes the checks. From held it goes to expired when expires_at passes and the seats go back, or to paid when the payment succeeds. A paid seat can only go to withdrawn when the pilgrim gives up and the seat goes back. A paid reserve has no seat yet and goes to promoted when a seat opens or to rolled when registration closes](./images/hajj-reservation-states.svg)

These are the moves between them and what each one does to the counter:

| From | To | Trigger | Counter |
|---|---|---|---|
| none | `held` | The pilgrim passes the checks | `seats_taken` plus `seats`, or `reserve_taken` plus 1 for a reserve |
| `held` | `paid` | The payment succeeds | No change |
| `held` | `expired` | `expires_at` has passed | Gives back |
| `paid` (seat) | `withdrawn` | The pilgrim gives up | Gives back |
| `paid` (reserve) | `promoted` | A seat opens and this is the next reserve by queue number | `seats_taken` plus 1, conditional |
| `paid` (reserve) | `rolled` | Registration closes with no seat | No change |

Nothing leaves `expired`, `withdrawn`, `promoted` or `rolled`. A seat that went back can be taken by someone else, so moving the old reservation back to `held` would leave `seats_taken` lower than the seats actually held. A pilgrim who wants a seat again makes a new reservation.

A trigger enforces which move is allowed. It runs before every update of `status` and rejects any pair that isn't in the table above, such as `expired` back to `held`, even if some code forgets to check. The `WHERE` clause in each update still settles a race between two moves, as the next section shows.

## One rule for every move

Every status change is a conditional update that names the status it expects. Expiry is the example:

```sql
-- $1 is the reservation id
-- The update only happens if the reservation is still held and the seats
-- go back in the same statement, so a seat can't be given back twice.
WITH moved AS (
  UPDATE reservation
  SET status = 'expired'
  WHERE id = $1
    AND status = 'held'
  RETURNING quota_id, seats
)
UPDATE quota
SET seats_taken = seats_taken - moved.seats
FROM moved
WHERE quota.id = moved.quota_id;
```

If the reservation isn't `held`, the first update returns no rows and the second one has nothing to give back. For a reserve, the second update subtracts from `reserve_taken` instead.

This matters because two things can move the same reservation at the same time. A payment can succeed in the same moment the expiry job picks that reservation up. Whichever update runs first wins and the other one updates no row.

The payment side is the same shape:

```sql
-- $1 is the reservation id
UPDATE reservation
SET status = 'paid'
WHERE id = $1
  AND status = 'held';
```

For a reserve, this also requires `reserve_ack_at` to be filled in, the rule from [the overbooking cap](/blog/hajj-ticket-war-part-5#the-overbooking-cap).

If no row is updated, the reservation already expired and the payment can't be used. That's the late payment case from [part 5](/blog/hajj-ticket-war-part-5#payment) and the money goes back.

The payment update never looks at the clock. It only checks that the status is still `held`. `expires_at` gives the expiry worker its deadline. [Part 9](/blog/hajj-ticket-war-part-9#scheduling-the-expiry-attempt) explains how the worker is triggered and how Postgres catches missed messages.

So if the job runs a few seconds late and a payment arrives in that time, the payment still works. The seat stays in `seats_taken` until the job moves the reservation, so nobody else could have taken it.

## Payment statuses

A payment has three statuses: `pending`, `succeeded` and `failed`. It moves from `pending` to one of the other two and then stays there. When it succeeds, the reservation moves from `held` to `paid` with the `SET status = 'paid'` update in the previous section. Late payments, retries and reconciliation with the payment provider come in the part on payments in flight.

## Where each move runs

Every move writes, so every move runs on the primary. A replica only shows a status. A status page may show `held` for a moment after the payment succeeded, which is fine for a screen.

The writes are bounded by the seats. At about three writes per reservation (the insert, the status change, the payment) across 203k seats, that's roughly 600k writes in a season. It counts one payment per reservation and each retry adds one, so the real number is higher but still small.

The pressure is somewhere else. In the first seconds of stage 3, thousands of requests a second compete for 1k seats and almost all of them fail before they write anything, as [part 4](/blog/hajj-ticket-war-part-4#reads-and-writes) showed. A later part deals with them.

Next is the load profile and the high-level design.
