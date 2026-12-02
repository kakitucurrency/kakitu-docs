---
sidebar_position: 3
title: Cash out
---

# Cash out

**A business takes its money out the same way a person does: from its own wallet, in the Kakitu app or the Kakitu extension.** There are two ways out:

- **At a Kakitu agent**, for cash. Live today.
- **To M-Pesa.** Kakitu pays M-Pesa itself. `kes_offramp_enabled` in [`GET /config`](./config) says whether it can be used now (switched on and not paused), and `GET /ramp/kes/limits` says whether **this** wallet may use it and how much it can take right now. While it is closed:
  - with cash-out not built on the server, every route below answers `404 kes_offramp_disabled`;
  - with the customer cash-out switched off by Kakitu, a new quote or confirm answers `409 mpesa_hidden` ("M-Pesa isn't available right now. Use an agent."). Orders already under way keep settling, and reading them still works.

  `mpesa_rails_visible` (the older top-up route's switch, `false` today) does not govern this cash-out. Read `kes_offramp_enabled` for it.

Paying **other people** from a server is the [payouts API](./payouts), which is not open for integration.

## Cash out in the app or the extension

Open the business wallet (the one you made in the Kakitu app and restored in the extension, see [the quickstart](./quickstart)) and choose the M-Pesa cash-out. Type the shillings that must land on your phone. The confirm screen shows the fee and the KSHS that will leave the wallet; nothing leaves until you approve.

## Which number is paid {#your-own-number}

**By default the money goes to this wallet's own proved M-Pesa number**: the server reads the number this wallet has proved it owns in the Kakitu app. A quote may instead name any Kenyan mobile number (`phone`); a number that is not Kenyan mobile is refused with `400 invalid_phone`.

- Paying the wallet's own number needs one: a wallet with no proved number is refused with `403 phone_not_verified`. Prove the number in the Kakitu app first.
- **A number proved less than 24 hours ago cannot receive a cash-out yet** (`403 phone_too_new`, with `retry_after`). The wait protects a wallet whose phone or phrase has been taken: a thief who adds their own number has to wait a day. The 24 hours is set by Kakitu.
- **The first payout to a number this wallet has never been paid on waits for a person** above KES 5,000 (**default**). It is held, not refused.
- **Kakitu can limit the cash-out to money that came in as crypto.** `kes_offramp_crypto_funded_only` in `GET /config` says whether it does; it is `false` today, so any wallet may cash out. While it is `true`, a wallet that has never had a USDT or USDC deposit credited is refused with `403 kes_offramp_not_crypto_funded`, and a wallet never cashes out more KSHS this way than it deposited in crypto (`409 kes_offramp_over_crypto_funded`, with `remaining_kshs`).

## Limits and fees {#limits-and-fees}

| | Today | Read it from |
|---|---|---|
| One cash-out | **KES 100 to KES 20,000** landed | `kes_offramp_min_kes`, `kes_offramp_max_kes` in `/config` |
| Fee | At least what a [Kakitu agent](./pricing#fees) would charge to hand out the same KSHS, and never below **KES 10**, on top of the payout | `kes_offramp_fee_schedule` (`mpesa_table`), `agent_cashout_fee_table` and `kes_offramp_fee_min_kes` (10) in `/config` |
| Per wallet, rolling 24 hours | **KES 50,000** | Set by Kakitu |
| Waits for a person's approval | Cash-outs **above KES 10,000** | Set by Kakitu |

The values in `/config` are the live ones; read them rather than hard-coding these. The fee is added on top, so the KSHS that leave your wallet are the payout plus the fee:

```
burn_kshs = payout_kes + fee_kes
```

**How the fee is worked out.** `kes_offramp_fee_schedule` says which rule prices a cash-out:

- `mpesa_table` (the default): the fee is the band fee from `agent_cashout_fee_table` for the KSHS that leave the wallet (payout plus fee), never less than an agent's own fee on the same amount, and never less than `kes_offramp_fee_min_kes`.
- `bps`: `max(kes_offramp_fee_min_kes, ceil(payout_kes × kes_offramp_fee_bps / 10000))`, so 1% with a KES 10 minimum at the published values.

**Example**, at the values in `/config` on 2 December 2026 (`mpesa_table`). You cash out KES 1,000. KSHS 1,000 plus the fee falls in the band up to 2,500, whose fee is 29, so `fee_kes` is 29: **KSHS 1,029 leave the wallet** and KES 1,000 land on M-Pesa. **The quote is the price**: use its `fee_kes` and `burn_kshs`, not your own sum. The wallet must hold the whole `burn_kshs`: short of it, the quote is refused with `insufficient_balance`, which says what you have and what you need.

Each cash-out is also one gasless transfer from your wallet, so it counts against the **50 relayed transfers a day** each address gets. See [Pricing, limits and settlement](./pricing).

## What happens {#what-happens}

1. **Quote.** The app asks for a price (`POST /ramp/kes/quote` with `amount_kes`, and optionally `phone`). The answer has `payout_kes`, `fee_kes`, `burn_kshs`, the masked number it will pay, whether it `needs_approval`, and when it expires.
2. **Confirm.** You approve, and the wallet signs one gasless transfer of `burn_kshs` to Kakitu's treasury (`POST /ramp/kes`).
3. **Payout.** Kakitu pays the M-Pesa number. A cash-out above KES 10,000 waits for a person's approval first (`awaiting_approval`).
4. **Burn.** Only after the M-Pesa payout is final are the KSHS burned. **A payout that cannot be made sends back the whole `burn_kshs`, fee included**, and the refund's transaction hash is on the order.

The app shows the order as it moves: `processing`, `awaiting_approval`, `paid` (with the M-Pesa code), `refunding`, `refunded`, `failed` or `checking`. **`processing` and `checking` mean your KSHS have left the wallet and the payout is under way or being looked at: do not send it again.** `failed` is only ever shown when nothing left your wallet. If an order is still not `paid` after an hour, write to kakitu@kakitu.org with the reference the app shows.

Kakitu can close the customer cash-out (`409 mpesa_hidden`, nothing taken), pause cash-outs for a while (`409 kes_offramp_paused`, nothing taken), and refuses a quote it cannot pay right now (`503 payout_unavailable`, or `409 kes_offramp_float_low` with the `max_kes` it can pay; nothing taken either way). Every code is on the [Errors](./errors#wallet-cash-out-codes) page.

## Locked merchants {#locked-merchants}

A merchant that has [locked itself to its saved payout destinations](./payouts#saved-destinations-and-the-lock) is refused with `403 destination_locked`, because its own phone is not one of those destinations. Lift the lock with `POST /v1/payout-destinations/lock` and `{"locked": false}`; it takes effect after `payout_cooling_off_hours`, and then the cash-out works.

## Agents

An agent wallet cashes out in the Kakitu Agent app, under the agent rules. Here it is refused with `403 use_agent_cashout`.

## USDC instead of M-Pesa

The Kakitu **browser extension** can also cash out to **USDC on Base**, to an address you name ("Cash out to USDC"). The treasury's balance is checked before your shillings are taken, so a short treasury refuses the order rather than holding it. A Base address is final and nothing can reverse a payment to the wrong one; double-check it. The phone app does not offer this. The extension is on the [Chrome Web Store](https://chromewebstore.google.com/detail/ebcjlgfjbbgoldipdhbcmciebdiadifg); see [the extension page](./extension).
