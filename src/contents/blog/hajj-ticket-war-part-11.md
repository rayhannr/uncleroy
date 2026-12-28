---
title: 'Hajj Ticket War Part 11: Payment in Flight'
image: ./images/hajj-ticket-war-part-8.webp
imageCaption: 'Temporary cover for the draft'
imageCredit: Mahbub Mishu
imageLink: https://unsplash.com/photos/brown-wooden-door-on-gray-concrete-wall-BDH9DxB9s6U
description: A reservation and a payment stay safe when a response is lost or the provider is slow
metaDescription: Part 11 of the Hajj ticket war series follows a reservation and payment through idempotency, webhooks, retries, and reconciliation.
status: draft
---

[Part 9](/blog/hajj-ticket-war-part-9) covered holds and expiry. [Part 12](/blog/hajj-ticket-war-part-12) controls when reservation requests reach the core system. Neither decides whether the payment succeeds.

## The hold and the payment have different clocks

A reservation starts as `held` and has an `expires_at` deadline. The payment provider has another deadline. It may take a long time to confirm a charge even if the payer has already submitted the payment.

Both clocks create normal races. The provider can confirm after the hold expires. The user can retry after the browser loses the response. The provider can send the success webhook more than once.

The system needs one rule for each of these cases. The first successful event wins and every repeated event leaves the same result.

[Part 6](/blog/hajj-ticket-war-part-6#one-rule-for-every-move) already made the reservation status move conditional. If the reservation is not held, a late payment cannot change it to paid. This part adds the matching payment flow.

## One request creates one payment attempt

The payment screen opens with an idempotency key. It can come from the reservation and pilgrim, but it should be a separate key generated once for that payment attempt. Retries use the same key.

The first step is to insert a payment row if the key has not been used before.

```sql
INSERT INTO payment (
  id,
  reservation_id,
  pilgrim_id,
  idempotency_key,
  amount,
  status,
  created_at
)
VALUES ($1, $2, $3, $4, $5, 'pending', now())
ON CONFLICT (idempotency_key) DO NOTHING;
```

The unique idempotency key makes the payment table responsible for duplicate attempts. The API reads the row after the insert and returns the existing attempt if a retry found a conflict.

The payment row does not become a charge by itself. It records that the provider call is in progress and gives the rest of the system one place to reconcile it.

The provider also needs the idempotency key. A browser retry and a server retry may submit two different HTTP requests, but the provider must recognize both as one charge.

## The provider call can finish in three places

The provider call can return success, return failure, or lose the response. A successful response updates the payment to `succeeded`. A final provider failure updates it to `failed`.

A lost response leaves the payment pending. The next step is not to call the provider again immediately. It is to ask the provider for the state of the original idempotency key.

```text
Client request
  -> create or find pending payment
  -> call provider with idempotency key
  -> provider returns success, failure, or no response

No response
  -> reconcile by idempotency key
  -> read provider state
  -> write the local result
```

Only the reconciliation worker should decide what an unknown state means. The browser should not mark a payment succeeded based on a successful redirect. Redirects can arrive after payment, arrive early, or never arrive.

The provider call and the provider state are external side effects. Local state cannot prove that a provider charge exists.

## Webhooks are retries, not a command channel

The payment provider can send a success webhook, a failure webhook, or both as it retries delivery. The service must accept the same event more than once.

A webhook stores the provider event id first. The unique event id prevents two deliveries from running the payment state change twice.

```sql
INSERT INTO payment_event (
  id,
  provider_event_id,
  payment_id,
  event_type,
  received_at
)
VALUES ($1, $2, $3, $4, now())
ON CONFLICT (provider_event_id) DO NOTHING;
```

After storing the event, the worker loads the payment and checks its current status. A succeeded payment stays succeeded. A failed payment stays failed. A pending payment can move to one of those states.

The worker then changes the reservation with the conditional update from [part 6](/blog/hajj-ticket-war-part-6#one-rule-for-every-move).

```sql
UPDATE reservation
SET status = 'paid'
WHERE id = $1
  AND status = 'held';
```

This update only runs after a successful provider result. A success webhook can arrive once, twice, or after polling has already found the payment.

The update has no time check. It succeeds only if the reservation is still held. It also has to run with the payment update in one transaction, otherwise the service could show the payment as succeeded while the reservation is still held.

## The hold may expire during payment

Two processes can act on the hold at once. The expiry job reads the reservation and the provider callback confirms payment.

If expiry updates the reservation first, the payment callback cannot change it to paid. The callback marks the payment succeeded but leaves the reservation expired. The provider charge has to be returned because the pilgrim no longer owns a seat.

If the payment update succeeds first, it changes the reservation to paid while the expiry job is running. The expiry job sees `paid` instead of `held` and does not give the seats back.

Whichever process reaches the conditional update first decides the result. The provider side has to perform the refund or settlement for the losing path. The local database cannot take back a provider charge by changing a status.

A late payment after expiry does not return the seat to its queue position. The reservation is gone and the seat remains with whoever held it next.

## The outbox makes provider events durable

A webhook or polling worker should not rely on a direct call to make two changes. The payment status and the outbox row can be committed together in Postgres.

One move writes the payment status and adds an outbox record. A worker reads the outbox and sends the notification or reconciliation result elsewhere.

```sql
INSERT INTO outbox (
  id,
  aggregate_type,
  aggregate_id,
  event_type,
  payload,
  sent_at
)
VALUES ($1, 'payment', $2, 'payment.succeeded', $3, NULL);
```

The worker can deliver the outbox event more than once. The receiver must use the event id to ignore duplicates.

The outbox does not solve the provider call. Before sending a charge, the API stores the pending payment and links it to the provider idempotency key. If the API response is lost, the caller can reconcile the payment instead of assuming it never happened.

At-least-once delivery means duplicates can appear everywhere. Idempotency keys and status updates keep those duplicates from changing a reservation twice.

## Reconciliation closes the gap

Polling and reconciliation answer a question that webhooks cannot guarantee to answer: is this payment still pending in the provider?

A reconciliation job finds payments that have been pending longer than an interval. That interval is larger than the provider's normal confirmation time. The job asks the provider for the original key and records the result.

The job has to handle missing provider records. A provider may not know an attempt yet, or the reconciliation request may lose its response. A missing record stays pending until the next pass.

A provider can be authoritative for the money and the local database can still be authoritative for the seat. Reconciliation compares the two and records which side needs correction.

For a successful payment, reconciliation runs the same transaction as the webhook. For a failed payment, it marks the local payment failed. For a still unknown payment, it delays and tries again.

The reconciliation interval can be short enough to catch a lost hold, but it should not create a provider request for every browser retry. The pending payment already has the provider idempotency key and the provider event state may arrive by webhook.

## Refunds and reversals need the same key

A payment that succeeds after the reservation expires is not a reusable credit. It is a refund or reversal for the same provider charge.

The refund call needs an idempotency key of its own. Repeated refund attempts must not create repeated refunds.

A refund can take time. The local reservation stays expired while the provider refund is pending. A row records that pending state and reconciliation closes it later.

A partial refund is different. A pair pays two separate amounts, so one pilgrim's payment can fail while the other succeeds. The pair should not hold one seat in an inconsistent state. [The pair reservation](/blog/hajj-ticket-war-part-5#reservation) stays held until both required payments pass and every payment points to the same reservation.

## A successful payment is the final status for the seat

When the seat reservation becomes `paid`, it stays paid until the pilgrim withdraws. The payment row is no longer the only record that matters. The reservation records who owns the seat and the payment records the money received.

The provider can retry a webhook after a successful callback. The payment event table and conditional reservation update make those retries harmless.

The browser can lose the final response. The pilgrim may refresh or retry. Reconciliation reads the existing payment and returns the final local status.

The service now has one order of truth. The provider owns the money and Postgres owns the reservation and seat. Neither side gets to infer success from the missing response.

The next part covers the waiting room that controls stage 3 and stage 4 traffic.
