---
title: 'Hajj Ticket War Part 9: Holds and Expiry'
image: ./images/hajj-ticket-war-part-9.webp
imageCaption: 'An image with the text "hajj ticket war part 9: holds and expiry"'
imageCredit: Rakan Alreqabi
imageLink: https://unsplash.com/photos/silhouette-of-man-riding-on-camel-HbixalFpY1w
description: A held reservation protects seats until its expiry job releases them safely
metaDescription: Part 9 of the Hajj ticket war series. RabbitMQ-delayed expiry messages, Postgres recovery sweeps, and idempotent Redis releases keep reservations and seat counters in agreement.
status: published
publishedAt: 2026-12-28T14:27:37.931Z
---

[Part 8](/blog/hajj-ticket-war-part-8) put a Redis gate in front of the province seat counters. [Part 6](/blog/hajj-ticket-war-part-6#reservation-statuses) made `held` a reservation status with an `expires_at` deadline.

The deadline prevents an unpaid reservation from keeping seats. The expiry system must return those seats once and keep Redis, Postgres, and retries in agreement.

## A hold has a deadline

The reservation API inserts a `held` row and returns `expires_at` to the client. It also reduces the remaining province quota.

Creating the hold and changing the quota must commit in the same Postgres transaction. [Part 6](/blog/hajj-ticket-war-part-6#one-rule-for-every-move) treats expiry and payment as conditional updates. The reservation status and quota change together.

After Postgres commits, the [released seats return to Redis](/blog/hajj-ticket-war-part-8#expiry-and-withdrawal-give-seats-back).

## Schedule the expiry attempt

When the API creates a hold, the transaction inserts the reservation, updates the quota, and writes an expiry event to an outbox. After commit, an outbox publisher sends the reservation id and `expires_at` to RabbitMQ so a worker can process it at the hold deadline.

The message is only a wake-up. The worker checks Postgres with a conditional update requiring `status = 'held'` and `expires_at <= now()`. It changes the hold to `expired`, returns the seats, and inserts a Redis-release event in the same transaction.

The worker acknowledges the RabbitMQ message only after that transaction commits. A duplicate message or a message for a paid hold changes no row.

## A recovery sweep catches misses

RabbitMQ handles the normal path. A Postgres sweep runs once a minute if a message is delayed, misrouted, or missed during recovery. A partial index finds due holds without scanning the full table:

```sql
CREATE INDEX reservation_held_expiry_idx
ON reservation (expires_at, id)
WHERE status = 'held';
```

Each sweep claims up to 100 due reservations. `FOR UPDATE SKIP LOCKED` lets workers skip rows another worker is processing:

```sql
WITH candidates AS (
  SELECT id
  FROM reservation
  WHERE status = 'held'
    AND expires_at <= now()
  ORDER BY expires_at, id
  LIMIT 100
  FOR UPDATE SKIP LOCKED
)
UPDATE reservation
SET status = 'expired'
WHERE id IN (SELECT id FROM candidates)
RETURNING id, quota_id, seats;
```

Keep the claim and its quota and Redis-outbox updates in one transaction. If any write fails, Postgres rolls back together.

## Payment and expiry race by design

Payment and expiry can arrive for the same held reservation. Both require `status = 'held'`, so whichever conditional update commits first wins. [Part 6](/blog/hajj-ticket-war-part-6#one-rule-for-every-move) covers this rule.

The loser finds no matching held row. A late RabbitMQ message or recovery sweep cannot release a paid or withdrawn reservation.

## Redis is not the decision maker

A Redis key with a deadline is only an early signal, not the hold's source of truth.

If Redis expires before Postgres, Redis may show the hold as expired or return seats while Postgres still has it as `held`. Postgres must reject the sale until it completes the expiry transaction. Otherwise Redis could release the seat twice.

If Redis expires after Postgres, Redis keeps the hold or stale counter longer. The API may block the seat briefly after Postgres has released it. This is a delay, not an overbooking risk.

A Redis outage does not stop Postgres expiry. [Part 8](/blog/hajj-ticket-war-part-8#reconciliation-is-a-rebuild-problem) rebuilds Redis from the Postgres primary by replacing stale counters with `seats_total - seats_taken`.

## Withdrawals happen at different stages

A paid pilgrim can withdraw before registration closes. The seat returns to the province quota and the reservation changes from `paid` to `withdrawn` in one transaction.

The withdrawal also checks that the reservation is still paid. If a payment retry arrives after the withdrawal, it cannot change the reservation back to `held`.

Once registration confirms a seat, the hold rules no longer apply. The seat returns to the quota only if the rules for that registration stage allow a confirmed withdrawal.

## The hold lifetime is a policy number

The hold must give users enough time to complete payment. It must also be short enough to release seats people never intend to pay for.

A short hold releases unused seats quickly but increases expiry traffic after a payment burst. A long hold gives users more payment time but blocks seats from the next pilgrim.

The stage calendar decides the lifetime. It can differ between invited stages and the last stage but it must be stored as `expires_at`, not calculated separately by each service.

The next part covers stage 2 as invitations and waves instead of a ticket war.
