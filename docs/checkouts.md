---
title: Checkouts
---

# Checkouts

A **checkout** is a sale priced in shillings that your customer pays in **USDT or USDC** on any network Kakitu has switched on, or in **KSHS** from the Kakitu app. You make it from your server, send the customer to a hosted page or show the payment details yourself, and are told by webhook when it is paid. The money lands in your merchant wallet as KSHS.

## Status

**Checkouts are built but not switched on yet.** While `merchant_crypto_checkout_enabled` is `false` in [`GET /config`](./config), `POST /v1/checkouts` answers `404 checkouts_off` and nothing is made. A live checkout also needs an `approved` merchant whose wallet has proved its phone number in the Kakitu app. To test from a server without the wallet's key you need an [API key](./api-keys), which is not switched on yet either. Being paid by a plain [KSHS transfer](./transfers) with a `reference` works today and needs none of this.

## Who can call these

- A **wallet signature** (see [Authentication](./authentication)): live checkouts only, and it sees every checkout of the merchant.
- An **[API key](./api-keys)**: a sandbox key makes and reads sandbox checkouts, a live key live ones. A key sees only checkouts made with keys of its own app.

## POST /v1/checkouts

Makes a checkout. **Needs an `Idempotency-Key`** (a fresh UUID per sale, reused only to retry that sale). Body limit 8 KiB; unknown fields are refused.

```json
{
  "amount_kes": 1310,
  "reference": "order-881",
  "metadata": { "order_id": "881" },
  "success_url": "https://shop.example/thanks",
  "cancel_url": "https://shop.example/cart"
}
```

| Field | Required | Meaning |
|---|---|---|
| `amount_kes` | Yes | The price in whole shillings, at least 1. Above the largest single deposit Kakitu takes is `400 amount_above_maximum`. |
| `reference` | No | Your own order reference, 1 to 64 characters of `A-Z a-z 0-9 . _ : -`. Never shown to the payer. |
| `metadata` | No | Up to 20 string keys (1 to 40 characters of `A-Za-z0-9_.-`) with string values up to 500 characters, 4 KiB in all. Returned on the checkout and in its webhooks; never shown to the payer. |
| `success_url`, `cancel_url` | No | Where the hosted page sends the customer afterwards. https, with a host, at most 2,048 characters. |

`201` with the [checkout object](#the-checkout-object).

A merchant may have up to 50 open checkouts at once (**default**); more is `429 rate_limited` until some are paid or expire. A checkout is open for 30 minutes (**default**), and a payment that arrives up to 24 hours after it expired is still matched to it (**default**).

## The checkout object {#the-checkout-object}

```json
{
  "id": "5d0c3c4e-2f7b-4a51-9d35-1f6e9c8b2a10",
  "object": "checkout",
  "livemode": true,
  "status": "pending",
  "amount_kes": 1310,
  "reference": "order-881",
  "kakitu_reference": "…",
  "metadata": { "order_id": "881" },
  "success_url": "https://shop.example/thanks",
  "cancel_url": "https://shop.example/cart",
  "hosted_url": "https://kakitu.org/pay/5d0c3c4e-2f7b-4a51-9d35-1f6e9c8b2a10",
  "rate_kes_per_usd": "129.45",
  "amount_usd": "10.120047",
  "deposit_address": "0x…",
  "crypto_options": [
    {
      "network": "base", "network_name": "Base", "chain_id": 8453, "token": "USDT",
      "contract": "0x…", "decimals": 6, "amount": "10.120047", "amount_units": "10120047",
      "uri": "ethereum:0x…@8453/transfer?address=0x…&uint256=10120047"
    }
  ],
  "crypto_unavailable_reason": "",
  "kshs_option": { "available": true, "to": "0x…", "amount_kes": 1310, "reference": "…", "uri": "kakitu:…" },
  "payment": null,
  "app": { "id": "…", "name": "Web shop" },
  "created_at": "2026-12-02T09:00:00Z",
  "expires_at": "2026-12-02T09:30:00Z",
  "paid_at": null
}
```

| Field | Meaning |
|---|---|
| `status` | `pending`, `seen`, `paid`, `underpaid`, `overpaid`, `expired` or `cancelled`. **Release goods on `paid` (or `overpaid`), never on `seen`.** |
| `reference`, `metadata` | Yours, as you sent them. |
| `kakitu_reference` | Kakitu's reference for the sale, carried by a KSHS payment. |
| `hosted_url` | A Kakitu-hosted payment page for this checkout. Send the customer there, or build your own from the fields below. |
| `amount_usd`, `rate_kes_per_usd` | The price in dollars at the rate the sale was made at. **The amount is unique among your open checkouts**: its last digits are how a payment is matched to this sale, so the customer must send it exactly. |
| `deposit_address` | Your wallet's customer deposit address, where a crypto payment goes. |
| `crypto_options` | One entry per network and token the customer may pay with: the token contract, its decimals, the exact `amount` (and `amount_units` in the token's smallest unit), and an EIP-681 `uri` a wallet can open. `[]` when none can be offered. |
| `crypto_unavailable_reason` | Why `crypto_options` is empty: `below_minimum` (too small for any network) or `no_networks`. `""` otherwise. |
| `kshs_option` | How to pay in KSHS with the Kakitu app: `to`, `amount_kes`, `reference` and a `kakitu:` link. In the sandbox it is `{ "available": false, "reason": "sandbox" }`. |
| `payment` | `null` until a payment is linked: then `method` (`crypto` or `kshs`), `network`, `network_name`, `token`, `amount`, `credited_kshs`, `kshs_amount`, `match` (`exact`, `rounded`, `underpaid`, `overpaid`, `partial`), `late`, `held`, `hold_reason`, `seen_at` and `paid_at`. Never a payer address or a transaction hash. |
| `app` | The app whose key made it; `null` for one made by a wallet signature. |
| `livemode` | `false` in the sandbox. |

## GET /v1/checkouts

Lists checkouts, newest first: `{ "items": [ … ], "next": "<cursor>" | null }`.

| Query | Meaning |
|---|---|
| `status` | One of the seven statuses. Anything else is `400 invalid_request`. |
| `limit` | 1 to 100, default 20. |
| `starting_after` | The `next` cursor of the previous page. |

## GET /v1/checkouts/\{id\}

One checkout. Another merchant's, or for a key another app's, is `404 checkout_not_found`, the same answer as one that does not exist.

## POST /v1/checkouts/\{id\}/cancel

`POST /v1/checkouts/{id}/cancel` cancels a `pending` checkout that has not expired; anything else is `409 not_cancellable`. No body and no `Idempotency-Key`. Answers the checkout, now `cancelled`, and raises `checkout.cancelled`.

## Webhooks

Each status change of a checkout made through this API raises one event: `checkout.seen`, `checkout.paid`, `checkout.underpaid`, `checkout.overpaid`, `checkout.expired` or `checkout.cancelled`. The body carries the whole checkout; see [the checkout events](./events#checkout-events). Events of a checkout made with an API key go to that app's webhook URL for its environment; those of one made by a wallet signature go to the merchant's `callback_url`. Signatures, retries and replay are as on [Webhooks](./webhooks).

## Errors

| Answer | Meaning |
|---|---|
| `404 checkouts_off` | Checkouts are not switched on. |
| `404 sandbox_off` | A sandbox key while the sandbox is off. |
| `403 merchant_not_approved` | A live checkout needs an `approved` merchant. |
| `403 merchant_not_eligible` | A sandbox checkout needs a `pending` or `approved` merchant, and an agent wallet cannot take checkouts. |
| `409 phone_not_proved` | Prove the merchant wallet's phone number in the Kakitu app first. |
| `403 merchant_frozen`, `403 app_frozen`, `403 merchant_blocked` | Kakitu has frozen or blocked the merchant or app: no new checkouts. Checkouts already paid still settle. |
| `403 account_blocked` | This wallet cannot take checkouts. |
| `400 amount_below_minimum`, `400 amount_above_maximum` | `amount_kes` is under 1 or over the maximum for one checkout. |
| `400 invalid_request`, `400 invalid_metadata`, `400 invalid_redirect_url` | A field is malformed; the message says which. |
| `429 rate_limited` | Too many open checkouts, or too many requests. |
| `503 rail_unavailable` | No rate is available right now. Retry shortly with the same `Idempotency-Key`. |

Every code is on the [Errors](./errors) page.
