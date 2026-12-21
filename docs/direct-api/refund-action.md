---
sidebar_position: 10
title: Refund an Action
description: API reference for requesting a refund of a specific action on a transaction.
---

# Refund an Action

<span class="badge badge--post">POST</span> `/api/v1/payment/transaction/{reference}/action/{action_reference}/refund`

Request a refund of a specific action on a transaction (e.g., a specific capture).

:::info Refunds are reviewed by Payzink
Like [Refund a Transaction](/direct-api/refund-transaction), this endpoint opens a **refund request** and does not
move money at once. Payzink reviews the request and, once it is approved, refunds the customer. You then receive the
[`PAYMENT.REFUNDED`](/webhooks/events#paymentrefunded) webhook.
:::

## Endpoint

| Environment | URL                                                                                                        |
|-------------|------------------------------------------------------------------------------------------------------------|
| Sandbox     | `https://merchant-dev.payzink.com/api/v1/payment/transaction/{reference}/action/{action_reference}/refund` |
| Production  | `https://merchant.payzink.com/api/v1/payment/transaction/{reference}/action/{action_reference}/refund`     |

## Request

### Path parameters

| Parameter          | Type     | Required | Description                     |
|--------------------|----------|----------|---------------------------------|
| `reference`        | `string` | Yes      | The transaction reference.      |
| `action_reference` | `string` | Yes      | The action reference to refund. |

### Body parameters

| Parameter             | Type      | Required | Description                                                                 |
|-----------------------|-----------|----------|-----------------------------------------------------------------------------|
| `amount`              | `object`  | Yes      | Refund amount.                                                              |
| `amount.currencyCode` | `string`  | Yes      | Must match the action currency.                                             |
| `amount.value`        | `integer` | Yes      | Amount in minor units, at least `1`. Must be ≤ the action's refundable amount. |
| `reason`              | `string`  | No       | `duplicate`, `fraud`, `customer-requested` or `other`. Defaults to `other`. |
| `description`         | `string`  | No       | Why you are asking for the refund, up to 500 characters.                    |

### Example

```json
{
  "amount": {
    "currencyCode": "AED",
    "value": 400
  },
  "reason": "duplicate"
}
```

## Response

### Success — `200 OK`

The transaction is returned as it is now with the request that was opened. The fields of `refundRequest` and its
statuses are described in [Refund a Transaction](/direct-api/refund-transaction#the-refundrequest-object).

```json
{
  "result": {
    "reference": "5a12782e-d539-4479-b419-ef9b9d728b9a",
    "state": "CAPTURED",
    "refundRequest": {
      "reference": "7d1c0a52-8f1e-4b0e-a1d3-5a2f9c1e7b40",
      "status": "pending",
      "amount": {
        "currencyCode": "AED",
        "value": 400
      },
      "reason": "duplicate",
      "description": null,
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

### Errors

| Status | Code     | Meaning                                                |
|--------|----------|--------------------------------------------------------|
| `404`  | `400015` | The action was not found on this transaction.          |
| `403`  | `400010` | The currency does not match.                           |
| `403`  | `400011` | The transaction is in a state that cannot be refunded. |
| `403`  | `400012` | The amount is more than what is still refundable.      |
| `403`  | `400017` | This action cannot be refunded.                        |
| `403`  | `400026` | The transaction already has an open refund request.    |

## Code examples

```bash
curl -X POST https://merchant-dev.payzink.com/api/v1/payment/transaction/{reference}/action/{action_reference}/refund \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {accessToken}" \
  -d '{"amount": {"currencyCode": "AED", "value": 400}, "reason": "duplicate"}'
```

## Next steps

- **[Transaction Info](/direct-api/transaction-info)** — Follow the request until the refund is made.
- **[Payment States](/payment-lifecycle/payment-states)** — Understand refund states.
