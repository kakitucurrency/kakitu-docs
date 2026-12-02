---
title: API keys and the sandbox
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# API keys and the sandbox

An **API key** lets your server call part of the developer API without the merchant wallet's private key. Keys belong to an **app** you make in the dashboard at [kakitu.org/merchant](https://kakitu.org/merchant), and come in two environments: **sandbox** keys for testing against simulated payments, and **live** keys for real ones.

## Status {#status}

**API keys are built but not switched on yet.** Until they are, every request carrying `X-Kakitu-Key` answers `401 api_keys_off`, and the sandbox, which is reached only with a sandbox key, is closed with it. The [wallet signature](./authentication) works as before and is unaffected. This page describes the scheme so you can build for it; nothing here needs a change on your side when it opens.

## What a key can and cannot do

**A key never moves or prices money.** Everything that sends KSHS, pays out or quotes needs the wallet's own signature, and a key that tries is refused with `403 wallet_signature_required`. A key is for selling: making [checkouts](./checkouts) and reading what happened to them.

### What a key can call {#what-a-key-can-call}

| Route | Sandbox key | Live key |
|---|---|---|
| `GET /v1/merchants/me` | Yes, even while the sandbox is off | Yes |
| `POST /v1/checkouts`, `GET /v1/checkouts`, `GET /v1/checkouts/{id}`, `POST /v1/checkouts/{id}/cancel` | Yes, on sandbox checkouts | Yes |
| `POST /v1/sandbox/checkouts/{id}/simulate` | Yes | No (`403 sandbox_only`) |
| `GET /v1/events`, `POST /v1/events/{id}/replay` | Yes, sandbox events | Yes, live events |
| Everything else in `/v1` | No (`403 wallet_signature_required`) | No (`403 wallet_signature_required`) |

A key sees **only its own app's** checkouts and events. Another app's checkout is `404 checkout_not_found`, the same answer as one that does not exist. A wallet signature sees all of the merchant's live checkouts and events.

## Keys and secrets

| | Sandbox | Live |
|---|---|---|
| Key id (public, sent on every request) | `kk_test_` + 24 characters | `kk_live_` + 24 characters |
| Secret (never sent) | `kks_test_…` | `kks_live_…` |
| Who may make one | A merchant that is `pending` or `approved` | An `approved` merchant whose app has gone live and whose email and phone are verified in the dashboard |

- **The secret is shown once**, when you make the key. Kakitu keeps only a sealed signing key derived from it and cannot show it to you again. Put it in a secret manager at once.
- An app may have up to **5 active keys** in each environment (**default**).
- **Rotate** a key in the dashboard: you get a new key and secret, and the old key keeps working for an overlap you choose (24 hours by default, up to 7 days) so you can deploy without downtime. After the overlap the old key answers `401 key_expired`.
- **Revoke** a key to stop it at once (`401 key_revoked`). Archiving an app revokes all of its keys.

## Signing a request with a key

Send three headers on every request, including `GET`:

| Header | Value |
|---|---|
| `X-Kakitu-Key` | The key id, `kk_test_…` or `kk_live_…`. |
| `X-Kakitu-Timestamp` | Unix time in **seconds**, as a decimal string. |
| `X-Kakitu-Signature` | `v1=` followed by the lowercase hex HMAC described below. |

**Send `X-Kakitu-Key` or `X-Kakitu-Address`, never both**: a request with both is `401 ambiguous_auth`.

The signature is two HMAC-SHA256 steps:

```
signing_key = HMAC-SHA256(key = secret, message = "kakitu-api-signing-v1")
canonical   = METHOD + " " + path?query + " " + timestamp + " " + hex(sha256(raw body))
signature   = "v1=" + hex(HMAC-SHA256(key = signing_key, message = canonical))
```

- `canonical` is the **same string** a wallet signature signs (see [Authentication](./authentication#the-scheme)): the method in upper case, the path with the raw query string exactly as sent, the timestamp header's value, and the hex SHA-256 of the exact body bytes. A body-less request hashes the empty string.
- The timestamp must be within **120 seconds** of our clock.
- **The same request cannot be sent twice within 5 minutes.** A second request with the same key, method, path, timestamp and body is `401` with the reason `replay`. A retry needs a fresh timestamp, and so a fresh signature; a money-safe retry of `POST /v1/checkouts` also reuses its `Idempotency-Key`.
- Bodies are limited to 1 MiB.

<Tabs groupId="lang">
<TabItem value="ts" label="Node" default>

```js title="kakitu-key.mjs"
// Node 18+, no packages.
import { createHash, createHmac, randomUUID } from "node:crypto";

const API = "https://walletapi.kakitu.org";

export function sign(secret, method, pathQuery, timestamp, body = "") {
  const signingKey = createHmac("sha256", secret).update("kakitu-api-signing-v1").digest();
  const bodyHash = createHash("sha256").update(body).digest("hex");
  const canonical = `${method.toUpperCase()} ${pathQuery} ${timestamp} ${bodyHash}`;
  return "v1=" + createHmac("sha256", signingKey).update(canonical).digest("hex");
}

export async function call(method, pathQuery, bodyObj, extraHeaders = {}) {
  const body = bodyObj === undefined ? "" : JSON.stringify(bodyObj);
  const timestamp = String(Math.floor(Date.now() / 1000));
  const res = await fetch(API + pathQuery, {
    method,
    headers: {
      ...(body ? { "Content-Type": "application/json" } : {}),
      "X-Kakitu-Key": process.env.KAKITU_KEY_ID,
      "X-Kakitu-Timestamp": timestamp,
      "X-Kakitu-Signature": sign(process.env.KAKITU_SECRET, method, pathQuery, timestamp, body),
      ...extraHeaders,
    },
    body: body || undefined,
  });
  return { status: res.status, body: await res.json() };
}

// Example: who am I?
// const { status, body } = await call("GET", "/v1/merchants/me");
// Example: a checkout (a money-safe POST, so it carries an Idempotency-Key).
// await call("POST", "/v1/checkouts", { amount_kes: 1310, reference: "order-881" },
//            { "Idempotency-Key": randomUUID() });
```

</TabItem>
<TabItem value="py" label="Python">

```python title="kakitu_key.py"
# Python 3.8+, standard library only.
import hashlib, hmac, json, os, time, urllib.error, urllib.request

API = "https://walletapi.kakitu.org"

def sign(secret, method, path_query, timestamp, body=b""):
    signing_key = hmac.new(secret.encode(), b"kakitu-api-signing-v1", hashlib.sha256).digest()
    canonical = f"{method.upper()} {path_query} {timestamp} {hashlib.sha256(body).hexdigest()}"
    return "v1=" + hmac.new(signing_key, canonical.encode(), hashlib.sha256).hexdigest()

def call(method, path_query, body_obj=None, extra_headers=None):
    body = b"" if body_obj is None else json.dumps(body_obj).encode()
    timestamp = str(int(time.time()))
    headers = {
        "X-Kakitu-Key": os.environ["KAKITU_KEY_ID"],
        "X-Kakitu-Timestamp": timestamp,
        "X-Kakitu-Signature": sign(os.environ["KAKITU_SECRET"], method, path_query, timestamp, body),
        **(extra_headers or {}),
    }
    if body:
        headers["Content-Type"] = "application/json"
    req = urllib.request.Request(API + path_query, data=body or None, method=method, headers=headers)
    try:
        with urllib.request.urlopen(req) as res:
            return res.status, json.loads(res.read())
    except urllib.error.HTTPError as err:
        return err.code, json.loads(err.read())
```

</TabItem>
<TabItem value="curl" label="Shell">

```bash title="sign.sh"
# Needs bash, openssl and curl. Prints the X-Kakitu-Signature value.
#   sign <secret> <METHOD> <path?query> <timestamp> [body]
sign() {
  local secret="$1" method="$2" path="$3" ts="$4" body="${5-}" key_hex body_hash
  key_hex=$(printf '%s' 'kakitu-api-signing-v1' | openssl dgst -sha256 -hmac "$secret" -binary | od -An -v -tx1 | tr -d ' \n')
  body_hash=$(printf '%s' "$body" | openssl dgst -sha256 | sed 's/^.* //')
  printf 'v1=%s' "$(printf '%s' "$(printf '%s' "$method" | tr '[:lower:]' '[:upper:]') $path $ts $body_hash" \
    | openssl dgst -sha256 -mac HMAC -macopt "hexkey:$key_hex" | sed 's/^.* //')"
}

TS=$(date +%s)
curl -sS https://walletapi.kakitu.org/v1/merchants/me \
  -H "X-Kakitu-Key: $KAKITU_KEY_ID" \
  -H "X-Kakitu-Timestamp: $TS" \
  -H "X-Kakitu-Signature: $(sign "$KAKITU_SECRET" GET /v1/merchants/me "$TS")"
```

</TabItem>
</Tabs>

### Test vector

Check your implementation against this before you call the API:

| | |
|---|---|
| secret | `kks_test_3q2-7wEVF3s7QNnQ6bKxkVvYcXJ0yEJm6m1b9eF4k8Q` |
| signing key (hex) | `7fb44bafd0b17c7f813307c4c0569c411ed4d2842d65a896838936c17814c41a` |
| request | `GET /v1/merchants/me`, timestamp `1764320400`, empty body |
| canonical | `GET /v1/merchants/me 1764320400 e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| signature | `v1=f096cdab747235a613a73ebaaac95f7b94542a1266d708ecd4430ab6258c4d51` |

The server's own tests and the dashboard's code samples are checked against this vector.

### When a key request is refused

A key request is checked before the route runs, and answers in the [`/v1` error envelope](./errors):

| Answer | Meaning |
|---|---|
| `401 api_keys_off` | API keys are not switched on. |
| `401 unauthorized` | A header is missing, the timestamp is not an integer or is more than 120 seconds away, the body could not be read, or this exact request was already sent (`replay`). The `message` names which. |
| `401 bad_signature` | The signature does not match, or the key does not exist. One answer for both, so key ids cannot be probed. |
| `401 key_revoked`, `401 key_expired` | Revoked or archived; past its rotation overlap. |
| `403 merchant_not_approved`, `403 contacts_unverified`, `403 app_frozen` | A live key whose merchant is not approved, whose email and phone are not verified, or whose app Kakitu has frozen. |
| `403 merchant_not_eligible` | A sandbox key whose merchant is neither `pending` nor `approved`. |
| `403 merchant_blocked` | Kakitu has blocked the merchant. |
| `403 wallet_signature_required` | Keys cannot call this route. |
| `404 sandbox_off` | A sandbox key while the sandbox is off (only `GET /v1/merchants/me` is answered). |
| `503 api_keys_unavailable` | Keys cannot be checked right now. Retry shortly. |

## Webhooks for an app

Each app has its own webhook URL and secret **for each environment**, set in the dashboard, separate from the merchant's `callback_url`. Events about a checkout made with one of the app's keys go to the app's URL for that environment; everything else (`transfer.received`, payouts, the controls events) goes to the merchant's `callback_url` as before.

- The deliveries are signed exactly as on [Webhooks](./webhooks#verifying-the-signature), with the app's secret for that environment.
- The secret is revealed once in the dashboard; rotate it there if you lose it.
- **Send test webhook** in the dashboard delivers one `webhook.test` event, up to 10 an hour per app.

## The sandbox {#the-sandbox}

The sandbox is a separate copy of checkouts, payments and webhook events, reached with a sandbox (`kk_test_`) key. Nothing in it is real money, and nothing in it can touch live data.

- A sandbox checkout looks like a live one, with `livemode: false`. Its deposit address is a simulated one, its crypto options name testnet chain ids and a zero contract address, and its `kshs_option` is unavailable (`"reason": "sandbox"`). **Do not send anything to a sandbox address.**
- Move a sandbox checkout as a payment would with `POST /v1/sandbox/checkouts/{id}/simulate`, below. Each move sends a real, signed sandbox webhook to the app's sandbox URL.
- Sandbox checkouts expire like live ones.
- Sandbox requests have their own rate-limit bucket (60 a minute by **default**) and their own `Idempotency-Key` scope.

### POST /v1/sandbox/checkouts/\{id\}/simulate

Sandbox keys only; a live key or a wallet signature is `403 sandbox_only`. No `Idempotency-Key`.

```json
{ "outcome": "paid", "network": "base", "token": "USDT" }
```

| Field | Required | Meaning |
|---|---|---|
| `outcome` | Yes | `seen`, `paid`, `underpaid`, `overpaid` or `expired`. |
| `network`, `token` | No | Which of the checkout's crypto options was "used". Defaults to the first. |
| `method` | No | `crypto` (the default) or `kshs`. |

The answer is the checkout after the move. A move the checkout cannot make from its status is `409 invalid_transition`; an outcome, network or token it does not offer is `400 invalid_request`.

## Going live

An app starts in the sandbox. To make live keys, the app goes live: you send a **go-live request** from the dashboard, signed with the merchant wallet in the Kakitu extension, and a person at Kakitu reviews it. Your merchant must be `approved` and your email and phone verified. Kakitu can freeze an app (its live keys stop at once and it takes no new checkouts) or the merchant, and the dashboard's inbox tells you why.
