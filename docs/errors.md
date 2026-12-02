---
sidebar_position: 14
title: Errors
---

# Errors

Every `/v1/` endpoint answers an error with one envelope:

```json
{
  "error": {
    "code": "merchant_name_frozen",
    "message": "The business name is fixed once your account has been reviewed, …",
    "request_id": "…"
  }
}
```

**`code` is the contract. `message` is for humans and may be reworded at any time. Never branch on `message`.** Codes are a closed set, and each code has exactly one HTTP status, so you can handle errors by code alone.

`request_id` is always present. Quote it when you contact support; it is the only handle we have on your request. For `internal` errors the message is always the same fixed sentence, because the real cause can contain somebody else's or a payer's details and is kept in our logs.

## Every code

| `code` | HTTP | Meaning |
|---|---|---|
| `invalid_request` | 400 | The body or a field is malformed, unknown or out of range. The message says which. |
| `unauthorized` | 401 | The request reached a handler without a verified wallet. |
| `merchant_not_registered` | 404 | This wallet has no merchant record. Becoming a merchant is the application at [kakitu.org/merchant](https://kakitu.org/merchant); no API route makes one, and `POST /v1/merchants` answers this rather than creating one. Nothing was saved. |
| `merchant_not_approved` | 403 | The merchant is not `approved`. An operator must approve it first. |
| `merchant_suspended` | 403 | The merchant is suspended. |
| `merchant_name_frozen` | 409 | `business_name` is not the name on your record. `POST /v1/merchants` cannot change it: pending applications change it at kakitu.org/merchant, reviewed ones need Kakitu. Nothing was saved. |
| `open_loan` | 409 | This wallet has an open Kakitu loan, so it cannot become a merchant until the loan is closed. Nothing was saved. |
| `account_blocked` | 403 | Kakitu has blocked a wallet this request touches (yours, or on a transfer the recipient), or the money is on hold. **Nothing was charged or sent.** Contact support; retrying will not help. |
| `idempotency_key_required` | 400 | A money-moving POST has no Idempotency-Key. |
| `idempotency_key_invalid` | 400 | The Idempotency-Key is longer than 255 characters. |
| `idempotency_key_reuse` | 409 | This key was already used with a different request. |
| `idempotency_key_in_progress` | 409 | A request with this key is still running. Retry with the same key. |
| `idempotency_key_acted` | 409 | The original request acted but its outcome was not recorded. Do not retry; check first. |
| `idempotency_unavailable` | 503 | The idempotency store is down. Retry with the same key. |
| `request_too_large` | 413 | The body exceeds the limit for that endpoint. See [Sizes](./rate-limits#sizes). |
| `amount_below_minimum` | 400 | The amount is under the minimum that can be collected. |
| `amount_above_maximum` | 400 | The amount is over the per-charge or rail maximum. |
| `daily_cap_exceeded` | 429 | The merchant's daily collection cap is reached. |
| `payer_velocity_exceeded` | 429 | This payer has been prompted too often today. |
| `rate_limited` | 429 | Too many requests per minute, too many charges per minute, too many prompts, or too many transfers this hour. See [Rate limits](./rate-limits). |
| `charge_not_found` | 404 | No such charge for this merchant. |
| `reference_reused` | 409 | This merchant already has a charge with that reference. |
| `rail_unavailable` | 503 | The feature is unavailable or paused, capacity is short right now, or our own check of whether a wallet is blocked could not run. Retry shortly. On a route that moves money it means **nothing was sent**. |
| `order_not_found` | 404 | No such order. See [Orders](./orders). |
| `event_not_found` | 404 | No such webhook event. See [Events](./events). |
| `payouts_disabled` | 403 | Payouts are not switched on for this merchant. Payouts are [not open for integration](./payouts#not-available). Also the answer to saving a payout destination while they are off. |
| `payout_daily_cap_exceeded` | 429 | The merchant's daily **payout** budget is spent. Not the collection cap. Resets at midnight EAT. |
| `payout_amount_above_maximum` | 400 | Over the largest single payout allowed for this merchant. |
| `payout_not_found` | 404 | No such payout for this merchant. See [Payouts](./payouts). |
| `payout_quote_not_found` | 404 | The payout quote does not exist, has expired, or has already been spent. |
| `payout_approval_required` | 409 | The payout is above your `hold_above_kes` and no person has approved it, so there is nothing to sign. Ask at `POST /v1/payouts/requests`. See [Approve first](./payouts#approve-first). |
| `payout_not_approved` | 409 | The `payout_id` cannot be quoted or signed now: undecided, rejected, lapsed or already used. Read the payout. (A removed destination is `payout_destination_locked` or `bank_unavailable`.) |
| `payout_approval_mismatch` | 409 | The amount or beneficiary is not what a person approved. It is a different payout, so it is a new request. |
| `payout_open_requests_exceeded` | 429 | You already have as many payout requests waiting as you may. A decision or a lapsed approval frees a place. |
| `payout_destination_locked` | 403 | You hold your payouts to your saved destinations, and this is not one that can be paid now. The answer does not say whether it is unsaved, cooling off or removed. See [the lock](./payouts#saved-destinations-and-the-lock). |
| `payout_destination_not_found` | 404 | No saved destination with that id for this merchant. |
| `payout_destinations_full` | 409 | You have as many saved destinations as you may (50). Remove one. |
| `bank_unavailable` | 403 | A paybill or bank that is not a saved destination past its cooling-off, or a kind of destination that is not available now. Nothing was quoted. |
| `unknown_bank` | 400 | `bank_code` is not a bank we can pay. |
| `account_not_found` | 422 | The bank does not hold that account, or no longer under the name it was saved with. |
| `insufficient_balance` | 400 | The wallet does not hold the KSHS this payout or withdrawal burns. Nothing was quoted or sent. |
| `profile_required` | 409 | This wallet has no profile yet: a phone number and name. There is no `/v1` route for it; save one with `POST /profile` or in the Kakitu app. |
| `identity_verification_required` | 403 | The amount needs the customer's identity verified first. |
| `internal` | 500 | Something went wrong on our side. Quote the request_id. |
| `ambiguous_auth` | 401 | The request carries both `X-Kakitu-Key` and `X-Kakitu-Address`. Send one way of signing, not both. See [API keys](./api-keys). |
| `api_keys_off` | 401 | API keys are not switched on. Sign with the wallet instead. See [API keys](./api-keys#status). |
| `api_keys_unavailable` | 503 | API keys cannot be checked right now. Retry shortly. |
| `bad_signature` | 401 | An API-key request whose signature does not match, or whose key does not exist. The two are one answer, so key ids cannot be probed. |
| `key_revoked` | 401 | The API key was revoked, or its app was archived. |
| `key_expired` | 401 | The API key passed the end of its rotation overlap. Use the key that replaced it. |
| `merchant_not_eligible` | 403 | This merchant cannot use API keys or checkouts: no merchant record for the key, a merchant that is neither `pending` nor `approved` for a sandbox key, or an agent wallet. |
| `contacts_unverified` | 403 | A live key needs the merchant's email and phone verified in the dashboard at kakitu.org/merchant. |
| `wallet_signature_required` | 403 | API keys cannot call this route. Everything that moves or prices money needs the wallet's own signature. See [what a key can call](./api-keys#what-a-key-can-call). |
| `sandbox_only` | 403 | `POST /v1/sandbox/checkouts/{id}/simulate` works only with a sandbox (`kk_test_`) key. |
| `live_only` | 403 | This works only in the live environment. |
| `checkout_not_found` | 404 | No such checkout for this merchant (or, for a key, for this app). See [Checkouts](./checkouts). |
| `checkouts_off` | 404 | Checkouts are not switched on. Nothing was made. |
| `invalid_metadata` | 400 | `metadata` is outside its limits: at most 20 keys of 1 to 40 characters `[A-Za-z0-9_.-]`, values at most 500 characters, 4 KiB in all. |
| `invalid_redirect_url` | 400 | `success_url` or `cancel_url` is not an https URL with a host, at most 2,048 characters. |
| `phone_not_proved` | 409 | The merchant wallet has not proved its phone number. Prove it in the Kakitu app first. |
| `not_cancellable` | 409 | Only a `pending` checkout that has not expired can be cancelled. |
| `sandbox_off` | 404 | The developer sandbox is not switched on. A sandbox key may still call `GET /v1/merchants/me`. |
| `invalid_transition` | 409 | A sandbox checkout cannot move to that outcome from its current status. |
| `merchant_blocked` | 403 | Kakitu has blocked this merchant. Every `/v1` route refuses it, whether signed by the wallet or a key. Contact support. |
| `merchant_frozen` | 403 | Kakitu has frozen this merchant: no new sales. Money already owed still settles. |
| `app_frozen` | 403 | Kakitu has frozen this app: its live keys are refused and it takes no new checkouts. |

Sixty-six codes, and that is all of them.

Eight answer the same way for a thing that does not exist and a thing that belongs to somebody else: `merchant_not_registered`, `charge_not_found`, `checkout_not_found`, `order_not_found`, `event_not_found`, `payout_not_found`, `payout_quote_not_found` and `payout_destination_not_found`. Same status, same code, same sentence, deliberately. An error that told the two apart would turn the endpoint into a way of asking whether somebody else's id is real.

## The payout codes are not the collection codes

`payouts_disabled`, `payout_daily_cap_exceeded` and `payout_amount_above_maximum` are deliberately separate from `merchant_not_approved`, `daily_cap_exceeded` and `amount_above_maximum`, and they are never folded into them.

**Paying money out is a different permission from collecting it in**, on different settings and a different counter. A payout cap refusal must never arrive as `daily_cap_exceeded`: an integrator who saw that would go and ask an operator to raise their *collection* cap, the operator would raise the wrong number, nothing would change, and the real limit would stay a mystery. Branch on the payout codes when you are paying out. See [Payouts](./payouts#payout-caps-are-not-your-collection-caps).

Codes are never reused and never renamed: a code you branch on today means the same thing tomorrow. New codes can be added (`open_loan` and `account_blocked` were added in November 2026, and the API-key, checkout, sandbox and freeze codes in late November 2026), so treat a code you do not recognise by its HTTP status, and log it.

## Codes that are not in `/v1`

The wallet's own routes (`/ramp/*`, which the Kakitu app and extension call) answer in the older shape, `{"error": "<code>"}`, and a few of their codes have no `/v1` equivalent. The ones worth knowing if you cash in or out for a customer:

| `error` | HTTP | Meaning |
|---|---|---|
| `deposits_paused` | 409 | M-Pesa top-ups are paused. **Nothing was charged** and no prompt was sent. Not a failure to retry in a loop. |
| `mpesa_hidden` | 409 | That M-Pesa rail is closed to customers: a top-up while `mpesa_rails_visible` is `false` in [`GET /config`](./config), or a cash-out while Kakitu has the customer cash-out switched off. Answered by a new quote or confirm (`/ramp/kes`, `/ramp/kes-deposit`). Nothing was taken or charged. The message reads "M-Pesa isn't available right now. Use an agent." |
| `treasury_short` | 409 | The hot treasury cannot pay this cash-out right now. Refused at the quote or the confirm, before anything was signed or taken. Try a smaller amount or later. |
| `account_blocked` | 403 | Kakitu has blocked this wallet, or the other wallet on a transfer. Nothing moved. |
| `cashout_on_hold` | 403 | Money paid in from an M-Pesa number new to this wallet can be held for a while before it may leave. Nothing moved. |

On those routes `insufficient_balance` is the same fact as the `/v1` code above, and `rail_unavailable` is not used: an upstream failure is `502 provider_error`.

### Codes from the wallet cash-out (`/ramp/kes`) {#wallet-cash-out-codes}

The [cash-out to M-Pesa](./cash-out) answers in the same older shape. These codes are not part of the sixty-six `/v1` codes; some carry extra fields beside `error`.

| `error` | HTTP | Meaning |
|---|---|---|
| `kes_offramp_disabled` | 404 | Cash-out to M-Pesa is not switched on. |
| `mpesa_hidden` | 409 | Cash-out is built but switched off for customers (`kes_offramp_enabled` is `false`). Nothing was taken. Checked before every other refusal below. |
| `kes_offramp_paused` | 409 | Kakitu has paused cash-outs for now. Nothing was taken from the wallet. |
| `phone_not_verified` | 403 | This wallet has no proved M-Pesa number. Prove it in the Kakitu app. |
| `phone_too_new` | 403 | The number was proved less than 24 hours ago. `retry_after` says when it can be paid. |
| `amount_below_minimum` | 400 | Under `kes_offramp_min_kes`. The answer carries `min_kes` and `max_kes`. |
| `amount_over_limit` | 400 | Over `kes_offramp_max_kes`. The answer carries `min_kes` and `max_kes`. |
| `daily_limit_reached` | 409 | Over the rolling 24-hour limit. `remaining_kes` is what is left. |
| `insufficient_balance` | 400 | The wallet does not hold the payout plus the fee. `balance_kes` and `need_kes` say by how much. |
| `payout_unavailable` | 503 | Kakitu cannot pay this right now. Nothing was taken; try later or a smaller amount. |
| `quote_expired` | 400 | The price ran out. Ask for a new quote. |
| `invalid_relay` | 400 | The signed transfer does not match the quote. Nothing moved. |
| `relay_failed` | 400 | The transfer was refused before it was sent. Nothing left the wallet; try again. |
| `use_agent_cashout` | 403 | An agent wallet cashes out in the Kakitu Agent app. |
| `destination_locked` | 403 | This merchant is [locked to its saved payout destinations](./cash-out#locked-merchants). |
| `invalid_phone` | 400 | `phone` is not a Kenyan mobile number. |
| `kes_offramp_not_crypto_funded` | 403 | While `kes_offramp_crypto_funded_only` is `true`, only a wallet that has had a USDT or USDC deposit credited can cash out to M-Pesa. Nothing was taken. |
| `kes_offramp_over_crypto_funded` | 409 | A wallet never cashes out to M-Pesa more KSHS than it deposited in crypto. `remaining_kshs` is what is left. |
| `kes_offramp_float_low` | 409 | This payout is larger than can be paid right now. `max_kes` is the most that can. Nothing was taken. |
| `stk_cooling` | 409 | KSHS that arrived by an M-Pesa top-up from a new number can be spent and sent now, and cashed out after a wait. `unlocks_at` and `available_kshs` say when and how much. |
| `loan_overdue` | 409 | This wallet has an overdue Kakitu loan. Repay it first. |
| `loan_check_unavailable` | 503 | The loan check could not run. Nothing was taken; try again shortly. |

## Authentication failures

Signature checking happens before the API, and it answers with an **older shape**:

```json
HTTP 401
{ "error": "unauthorized", "reason": "replay" }
```

Here `error` is a string and `reason` is one of `missing_auth_headers`, `bad_timestamp`, `timestamp_out_of_range`, `bad_signature`, `replay`, `unreadable_body`, `auth_unavailable`. Handle it by checking whether `error` is a string or an object. Meanings are on the [Authentication](./authentication#when-you-get-401) page.

That older shape is the **wallet-signature** path. A request signed with an [API key](./api-keys) is checked by the same layer but answers in the `/v1` envelope: `unauthorized` with the reason as its `message` (`missing_auth_headers`, `bad_timestamp`, `timestamp_out_of_range`, `unreadable_body`, `replay`, `auth_unavailable`), or one of the API-key codes in the table above (`bad_signature`, `key_revoked`, `key_expired`, `api_keys_off`, and so on).

## Retrying

| Situation | What to do |
|---|---|
| `503` (`idempotency_unavailable`, `rail_unavailable`) | Retry with backoff, same `Idempotency-Key`. |
| `409 idempotency_key_in_progress` | Wait, retry with the same key. |
| `429` | Back off. See [Rate limits](./rate-limits). |
| `409 idempotency_key_acted` | **Do not retry**, with this key or a new one. The money may already have moved — check state first. On charges, [transfers](./transfers#the-two-answers-that-are-not-retry) and [payouts](./payouts#the-one-answer-that-is-not-retry) you can get this on the first attempt. |
| `reference_reused` after a refused charge | Same key, **new reference**. |
| `4xx` otherwise | Fix the request. Retrying will not help. |
