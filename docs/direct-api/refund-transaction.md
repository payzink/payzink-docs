---
sidebar_position: 8
title: Refund a Transaction
description: API reference for requesting a refund of a transaction.
---

# Refund a Transaction

<span class="badge badge--post">POST</span> `/api/v1/payment/transaction/{reference}/refund`

Request a refund of a purchased or captured transaction. Full and partial amounts are supported.

:::info Refunds are reviewed by Payzink
This endpoint opens a **refund request**. It does not move money at once: Payzink reviews the request and, once it is
approved, refunds the customer. The call returns the transaction unchanged together with a `refundRequest` object.
When the refund is made you receive the [`PAYMENT.REFUNDED`](/webhooks/events#paymentrefunded) webhook and the
transaction state changes.
:::

## How it works

1. You call this endpoint. A refund request is created with status `pending`.
2. Payzink approves or rejects the request.
3. On approval the customer is refunded. The transaction becomes `REFUNDED` or `PARTIALLY_REFUNDED` and the
   `PAYMENT.REFUNDED` webhook is sent.
4. Until then you can follow the request in `refundRequest` of [Transaction Info](/direct-api/transaction-info).

A transaction can have one open request at a time. A new request can be sent after the previous one is refunded,
rejected or canceled.

## Endpoint

| Environment | URL                                                                              |
|-------------|----------------------------------------------------------------------------------|
| Sandbox     | `https://merchant-dev.payzink.com/api/v1/payment/transaction/{reference}/refund` |
| Production  | `https://merchant.payzink.com/api/v1/payment/transaction/{reference}/refund`     |

## Request

### Path parameters

| Parameter   | Type     | Required | Description                          |
|-------------|----------|----------|--------------------------------------|
| `reference` | `string` | Yes      | The transaction reference to refund. |

### Body parameters

| Parameter             | Type      | Required | Description                                                                                         |
|-----------------------|-----------|----------|-----------------------------------------------------------------------------------------------------|
| `amount`              | `object`  | Yes      | Refund amount.                                                                                      |
| `amount.currencyCode` | `string`  | Yes      | Must match the transaction currency.                                                                |
| `amount.value`        | `integer` | Yes      | Amount in minor units, at least `1`. Must be ≤ the amount that is still refundable.                 |
| `reason`              | `string`  | No       | `duplicate`, `fraud`, `customer-requested` or `other`. Defaults to `other`.                         |
| `description`         | `string`  | No       | Why you are asking for the refund, up to 500 characters. It helps Payzink review the request faster. |

### Example

```json
{
  "amount": {
    "currencyCode": "USD",
    "value": 5000
  },
  "reason": "customer-requested",
  "description": "Customer returned the order."
}
```

## Response

### Success — `200 OK`

The transaction is returned as it is now (its `state` has not changed yet) with the request that was opened.

```json
{
  "result": {
    "reference": "5a12782e-d539-4479-b419-ef9b9d728b9a",
    "state": "PURCHASED",
    "refundRequest": {
      "reference": "0b6f6f0e-3c1a-4a7e-9a55-0f0f8a1f2c11",
      "status": "pending",
      "amount": {
        "currencyCode": "USD",
        "value": 5000
      },
      "reason": "customer-requested",
      "description": "Customer returned the order.",
      "decisionNote": null,
      "cancelReason": null,
      "createdAt": "2026-12-21T09:30:00+00:00",
      "decidedAt": null,
      "completedAt": null,
      "canceledAt": null
    }
  }
}
```

### The `refundRequest` object

| Field          | Type             | Description                                                                                     |
|----------------|------------------|-------------------------------------------------------------------------------------------------|
| `reference`    | `string`         | Reference of the refund request.                                                                |
| `status`       | `string`         | `pending`, `approved`, `completed`, `rejected` or `canceled`. See the table below.              |
| `amount`       | `object`         | Requested amount (`value` in minor units, `currencyCode`).                                      |
| `reason`       | `string`         | The reason you sent.                                                                            |
| `description`  | `string \| null` | The description you sent.                                                                       |
| `decisionNote` | `string \| null` | Payzink's note when the request is rejected.                                                    |
| `cancelReason` | `string \| null` | Why a canceled request was closed: `merchant`, `chargeback`, `amount` or `payment`.             |
| `createdAt`    | `string`         | When the request was opened (ISO 8601).                                                         |
| `decidedAt`    | `string \| null` | When Payzink approved or rejected it.                                                           |
| `completedAt`  | `string \| null` | When the refund was made.                                                                       |
| `canceledAt`   | `string \| null` | When the request was canceled.                                                                  |

### Request statuses

| Status      | Meaning                                                                                               |
|-------------|-------------------------------------------------------------------------------------------------------|
| `pending`   | Waiting for Payzink's review.                                                                         |
| `approved`  | Approved. The refund is being made.                                                                   |
| `completed` | The customer was refunded. `PAYMENT.REFUNDED` was sent and the transaction state changed.             |
| `rejected`  | Payzink did not approve the request. `decisionNote` says why.                                         |
| `canceled`  | Closed without a refund: withdrawn from the console, or the payment changed (for example a chargeback). |

### Errors — `403 Forbidden`

| Code     | Meaning                                                         |
|----------|-----------------------------------------------------------------|
| `400010` | The currency does not match the transaction currency.           |
| `400011` | The transaction is in a state that cannot be refunded.          |
| `400012` | The amount is more than what is still refundable.               |
| `400026` | The transaction already has an open refund request.             |

## Code examples

```bash
curl -X POST https://merchant-dev.payzink.com/api/v1/payment/transaction/{reference}/refund \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {accessToken}" \
  -d '{"amount": {"currencyCode": "USD", "value": 5000}, "reason": "customer-requested"}'
```

## Next steps

- **[Refund an Action](/direct-api/refund-action)** — Request a refund of a specific action.
- **[Transaction Info](/direct-api/transaction-info)** — Follow the request until the refund is made.
- **[Payment States](/payment-lifecycle/payment-states)** — Understand refund states.
