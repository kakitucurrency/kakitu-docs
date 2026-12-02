---
title: Configuration (GET /config)
---

# Configuration: `GET /config`

```http
GET https://walletapi.kakitu.org/config
```

**Public and unsigned.** It is what the Kakitu app, the extension and your server read to talk to the chain and to know what is switched on right now. Kakitu changes most of these values without a release, so read them in code rather than copying the numbers on these pages.

Every key below is always present. A switch that is off reads `false`, an unset text value reads `""`, and an empty list reads `[]`, never `null`. The one exception is `cashout_capacity_kes`, which is `null` when it is not known.

## The chain

| Key | Meaning |
|---|---|
| `chain_id` | `8453`, Base mainnet. |
| `kshs_contract` | The KSHS token. A payment to you is a `Transfer` log on this contract. |
| `forwarder` | The forwarder that relays signed transfers (the `Relay` intent's verifying contract). See [Transfers](./transfers#signing-a-transfer). |
| `usdc_contract` | USDC on Base, which backs KSHS. |
| `treasury_address` | Kakitu's hot treasury, where a cash-out's KSHS are sent before they are burned. |
| `public_rpc_url` | A public Base RPC you may use to read the chain. |

## Sending KSHS

| Key | Meaning |
|---|---|
| `relay_max_per_tx_kes` | The largest single transfer Kakitu relays, in whole shillings. `50000` today. See [Pricing](./pricing#limits). |

## M-Pesa

Each M-Pesa rail has its own `*_enabled` key, already folded with every switch that governs it. **Read the `*_enabled` key; do not combine switches yourself.** `kes_onramp_enabled` (top-ups) is folded with `mpesa_rails_visible`; `kes_offramp_enabled` (the cash-out) is folded with the customer cash-out's own switch instead, not with `mpesa_rails_visible`.

| Key | Meaning |
|---|---|
| `mpesa_rails_visible` | Whether M-Pesa **top-ups** are shown. **`false` today.** While it is `false`, a new top-up quote or confirm is refused with `409 mpesa_hidden`, even when the rail is switched on. It does not govern the cash-out. See [Errors](./errors#codes-that-are-not-in-v1). |
| `kes_offramp_enabled` | Whether [cash-out to M-Pesa](./cash-out) can be used now: built, switched on for customers and not paused. Whether a given wallet may use it, and how much, is `GET /ramp/kes/limits`. |
| `kes_offramp_crypto_funded_only` | Whether only money that came in as USDT or USDC may be cashed out to M-Pesa (`true`), or any wallet may (`false`). |
| `kes_offramp_min_kes`, `kes_offramp_max_kes` | The band for one cash-out: the shillings that land. |
| `kes_offramp_fee_schedule` | Which rule prices a cash-out: `"mpesa_table"` (at least an agent cash-out's fee for the same KSHS, from `agent_cashout_fee_table`) or `"bps"` (the two keys below). The quote is the price either way. See [Cash out](./cash-out#limits-and-fees). |
| `kes_offramp_fee_bps`, `kes_offramp_fee_min_kes` | Under `"bps"`, the cash-out fee, on top of the payout: `max(fee_min, ceil(payout × bps / 10000))`. `kes_offramp_fee_min_kes` is the floor under either schedule. |
| `customer_stk_enabled` | Whether a customer can **add money with M-Pesa** in the Kakitu app now: an M-Pesa prompt on their phone, confirmed with a one-time code sent to the number first. Switched on, rail built and not paused. |
| `customer_stk_fee_bps`, `customer_stk_fee_min_kes` | That top-up's fee, taken out of what is paid: `max(fee_min, ceil(pay × bps / 10000))`. |
| `customer_stk_min_kes`, `customer_stk_max_kes` | The band for one such top-up, in shillings paid. |
| `kes_onramp_enabled` | Whether the **older** M-Pesa top-up route can be used now. Folded with `mpesa_rails_visible`. |
| `kes_onramp_min_kes`, `kes_onramp_max_kes` | The band for one top-up: the shillings paid. |
| `kes_onramp_fee_bps`, `kes_onramp_fee_min_kes` | The top-up fee, taken out of what is paid: `max(fee_min, ceil(pay × bps / 10000))`. |
| `kes_onramp_unproved_max_kes` | The largest top-up from an M-Pesa number the wallet has not proved it owns. |
| `kes_onramp_max_now_kes` | The largest top-up a quote would accept right now, rounded down to a thousand. `0` when nothing can be taken. |
| `customer_phone_proof_required` | Whether a customer must prove a phone number before a deposit address, a deposit, a swap, a payout address or a cash-out. |
| `cashout_capacity_kes` | The largest KSHS amount one cash-out may send right now that the treasury can back. `null` when not known, which is not `0`; `0` means nothing can be cashed out right now. |

## Agents and USDT

| Key | Meaning |
|---|---|
| `agent_fee_schedule` | Which agent fee schedule prices counter orders now: `"legacy"` (the four keys below) or `"table"` (the band table and the `agent_cash*` keys). `""` when settings cannot be read. |
| `agent_fee_bps`, `agent_fee_cap_kshs` | Under `"legacy"`: the agent's fee for cash in or out at a counter, and its cap. |
| `platform_fee_bps`, `platform_fee_cap_kshs` | Under `"legacy"`: Kakitu's share of that agent fee, and its cap. Paid inside the agent fee, never on top. |
| `agent_cashout_fee_table` | Under `"table"`: the cash-out fee bands, a list of `{ "max_kshs", "fee_kshs" }` in rising order. An amount pays the fee of the first band whose `max_kshs` it does not exceed. `[]` when settings cannot be read. Also the floor of an M-Pesa cash-out's fee under `kes_offramp_fee_schedule` `"mpesa_table"`. |
| `agent_cashout_min_kshs` | Under `"table"`: the smallest agent cash-out. |
| `agent_cashin_fee_bps`, `agent_cashin_fee_cap_kshs` | Under `"table"`: the agent cash-in fee and its cap. A cap of `0` means no cap. |
| `agent_platform_share_bps` | Under `"table"`: Kakitu's share **of the fee** (not of the amount). |
| `mint_rate_kes_per_usdc`, `mint_spread_bps` | The rate and spread an agent counter prices KSHS at. A decimal string and a number. |
| `mint_rate_source` | Where that rate comes from: `"manual"` or `"auto"` today. |
| `mint_rate_updated_at` | When the rate was last saved (or, under `"auto"`, confirmed against the market), RFC 3339 UTC. `null` when it has never been saved. |
| `agent_min_float_usdc` | The smallest float an agent must hold. |
| `order_expiry_minutes` | How long a quoted agent order holds its price. |
| `agency_mode` | Always `"gated"`. Kept for older app builds that read it. |
| `agent_float_networks` | Chain ids agents can load USDT float on. `[]` while that feature is off. |
| `customer_usdt_networks` | Chain ids a customer can deposit and cash out USDT on, in the Kakitu app. `[]` while that feature is off. |
| `crypto_deposit_tokens`, `crypto_withdraw_tokens` | For each chain in `customer_usdt_networks`, the tokens a customer can deposit or withdraw there, for example `{ "base": ["USDT", "USDC"] }`. `{}` while the feature is off. |
| `agent_float_tokens` | For each chain in `agent_float_networks`, the tokens an agent can load float in. `{}` while the feature is off. |
| `buy_rate_kes_per_usd`, `sell_rate_kes_per_usd` | The rates a customer's USDT or USDC deposit is credited at and a withdrawal is paid at, as strings with two decimals (`"129.45"`). `"0"` when no rate is set. A signed-in wallet sees the network fee per chain; it is not published here. |
| `usdc_cashout_open` | Whether a cash-out to USDC at the customer's own Base address can be used now. |
| `usdc_cashout_min_kes`, `usdc_cashout_max_kes` | The band for one USDC cash-out, in shillings. |
| `agent_kes_rails_enabled`, `agent_kes_payout_enabled`, `agent_kes_topup_enabled` | Whether the Kakitu Agent app offers an agent's own cash-out of float to M-Pesa or a bank, and a float top-up in shillings. `agent_kes_rails_enabled` is either of the other two. Agents only. |
| `merchant_crypto_checkout_enabled` | Whether a merchant can take a sale priced in KES and paid in USDT or USDC: the Kakitu app's crypto checkout and the developer [checkouts](./checkouts). `false` while it is off; [`POST /v1/checkouts`](./checkouts) then answers `404 checkouts_off`. |
| `shop_qr_crypto_enabled` | Whether a shop's printed poster may show its single deposit-address QR ("USDT / USDC accepted here"). Independent of `merchant_crypto_checkout_enabled`. |
| `agent_app_url_android`, `agent_app_url_ios` | The Kakitu Agent app's store pages. `""` where there is none. |

## The older ramp

| Key | Meaning |
|---|---|
| `deposit_min_per_order_usd`, `deposit_max_per_order_usd` | The band of the older deposit route, which Kakitu no longer uses. Do not price anything with them. |
| `withdraw_min_per_order_kes`, `withdraw_max_per_order_kes` | The band of the older M-Pesa withdrawal route, which Kakitu no longer uses. Do not price anything with them. |

## The apps

| Key | Meaning |
|---|---|
| `min_supported_build`, `latest_build` | Build numbers for the Kakitu app's update prompt. `0` means none. |
| `store_url_android`, `store_url_ios` | The Kakitu app's store pages. `store_url_ios` is `""` today: the app is not on the App Store. |
| `app` | Which app's release the four keys above describe (`"agent"`, or `""`). |
| `support_phone` | The support line the apps show. `""` when none is set. |
| `directory_bucket_hex`, `directory_max_buckets` | Used by the Kakitu app's contact lookup. Not for integrations. |

## What is not here

`/config` is public, so it deliberately leaves out anything that tells an attacker what to aim at: approval thresholds, daily caps, float levels and the payout switches. Your own payout limits are on [`GET /v1/limits`](./limits).
