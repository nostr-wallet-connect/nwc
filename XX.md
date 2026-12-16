NWC-XX
======

Scruple Layer 1 (`scruple_l1`)
------------------------------

`draft` `optional`

This specification defines the `scruple_l1` extension for Nostr Wallet Connect (NIP-47), enabling non-custodial client-to-wallet RPC for Layer 1 Scruple (`XSL`) UTXO transactions without receiver-side payment servers.

## Units

All monetary values use **grains**, where `1 XSL = 100,000,000 grains`, encoded as **base-10 unsigned integer strings** (e.g. `"100000000"`) to avoid IEEE-754 floating-point precision loss across languages.

## Transport & Security Requirements

- **Relay URLs:** All `relay` parameters in `nostr+walletconnect://` URIs MUST use `wss://` and MUST pass client-side SSRF filtering (rejecting loopback, private, link-local, CGNAT, NAT64-internal, and cloud-metadata targets, as well as non-canonical IPv4 literals). Clients and wallets MUST operate per-relay independently so one unresponsive relay cannot stall healthy relays.
- **Encryption:** `scruple_l1` connections MUST use **`nip44_v2`**. Every `kind:23194` request and `kind:23195` response MUST include `["encryption", "nip44_v2"]`. Wallets MUST verify the Nostr signature before decrypting and MUST reject `nip04` or untagged requests from authorized connections with `UNSUPPORTED_ENCRYPTION`.
- **Anti-oracle:** Wallets MUST NOT publish error replies (including `UNAUTHORIZED` or `UNSUPPORTED_ENCRYPTION`) to unknown or revoked client pubkeys.
- **Request expiration:** Clients SHOULD attach `["expiration", "<unix-ts>"]` to `pay_scruple` requests. Wallets MUST drop expired or malformed `expiration`-tagged requests before touching wallet state so delayed relays cannot replay stale payments after a budget rollover.
- **Locked wallet posture:** Wallets MUST NOT sign or broadcast payments while locked. A locked wallet MAY either keep its relay listener running and reply `WALLET_LOCKED` to authorized connections, or stop its relay listener entirely while locked (leaving clients to time out until unlocked).

## Capability Discovery (`kind:13194`)

A wallet supporting this extension advertises `scruple_l1` in the `extensions` tag of its replaceable `kind:13194` info event and lists the supported methods in `content` (both unordered sets):

```json
{
  "kind": 13194,
  "tags": [
    ["encryption", "nip44_v2"],
    ["extensions", "scruple_l1 08 09 13"]
  ],
  "content": "get_info get_balance get_budget pay_scruple lookup_payment make_scruple_address"
}
```

`08`, `09`, and `13` reference NWC-08 (Client-Initiated Connection Creation), NWC-09 (Payment Lookup), and NWC-13 (Connection Budgets). Clients pairing a single NWC URI MUST inspect `kind:13194` before dispatching `pay_scruple` so Lightning-only wallets are not sent Scruple L1 RPCs.

## Methods

### `get_info`

**Params:** `{}`

**Result:**
```json
{
  "alias": "Example Scruple Wallet",
  "network": "mainnet",
  "unit": "grains",
  "grains_per_xsl": "100000000",
  "block_height": 142850,
  "methods": ["get_info", "get_balance", "get_budget", "pay_scruple", "lookup_payment", "make_scruple_address"],
  "extensions": ["scruple_l1", "08", "09", "13"],
  "sync_backend": "electuary"
}
```

- `network`: `"mainnet" | "testnet" | "devnet"`
- `sync_backend`: `"electuary" | "electrum" | "node"`
- `methods` and `extensions` are unordered sets.

### `get_balance`

Returns spendability breakdown (permission independent of `get_budget`).

**Params:** `{}`

**Result:**
```json
{
  "spendable_grains": "450000000",
  "unconfirmed_grains": "100000000",
  "immature_grains": "0"
}
```

### `get_budget` (NWC-13 / NWC-08 parity)

Returns only the requesting connection's spending limit and usage without exposing total wallet balance.

**Params:** `{}`

**Result (configured):**
```json
{
  "unit": "grains",
  "used_budget": "50000000",
  "total_budget": "500000000",
  "max_single_payment": "100000000",
  "renews_at": 1797465600,
  "renewal_period": "daily"
}
```

- `renewal_period`: `"daily" | "weekly" | "monthly" | "yearly" | "never"`
- When no budget is configured, wallets MUST return `{}` (clients MUST distinguish absent `total_budget` from `"0"`).

### `pay_scruple`

Prepares, authorizes (auto-approving within connection budget or escalating to interactive approval), SQIsign-signs, and broadcasts a Layer 1 Scruple transaction.

**Params:**
```json
{
  "idempotency_key": "550e8400-e29b-41d4-a716-446655440000",
  "address": "xsl1...",
  "amount_grains": "100000000",
  "max_fee_grains": "50000",
  "note_id": "<optional-64-hex>",
  "recipient_pubkey": "<optional-64-hex>",
  "memo": "Optional memo"
}
```

- `idempotency_key` (**REQUIRED**): Client-generated UUIDv4 unique to this payment intent. Wallets MUST persist idempotency records for at least 7 days.
  - If a duplicate `idempotency_key` arrives for an existing `"mempool"`, `"confirmed"`, or `"unsure"` payment, the wallet MUST return the stored record without broadcasting a second transaction.
  - If a duplicate `idempotency_key` arrives for a terminal `"failed"` payment, the wallet MUST return `OTHER` (not `"unsure"`), signaling the client to stop polling and generate a fresh `idempotency_key` if retrying.
- `max_fee_grains` (OPTIONAL): Hard fee ceiling; wallet returns `FEE_EXCEEDED` if the prepared fee exceeds it.

**Result:**
```json
{
  "idempotency_key": "550e8400-e29b-41d4-a716-446655440000",
  "status": "mempool",
  "txid": "<64-char-hex>",
  "vout": 0,
  "amount_grains": "100000000",
  "fee_grains": "12000"
}
```

- `status` is strictly `"mempool"` (accepted by backend mempool) or `"unsure"` (signing completed and submission was attempted, but the network outcome could not be confirmed).
- Wallets MUST persist an `"unsure"` record (including `txid` if known pre-submit) **before** calling network broadcast, and MUST NOT return `"unsure"` for pre-sign validation errors.
- On `status: "unsure"`, clients MUST NOT blindly retry with a new `idempotency_key`, MUST NOT publish a public payment receipt yet, and MUST reconcile via `lookup_payment`.
- Wallets SHOULD charge the connection budget conservatively on both `"mempool"` and `"unsure"`, refunding the charge (clamped at `0`) if `lookup_payment` reconciles the payment to `"failed"`.

### `lookup_payment` (NWC-09)

Reconciles an `"unsure"` send or queries confirmation status.

**Params:** `{ "idempotency_key": "<uuid>" }` OR `{ "txid": "<64-hex>" }`

**Result:**
```json
{
  "idempotency_key": "550e8400-e29b-41d4-a716-446655440000",
  "status": "confirmed",
  "txid": "<64-char-hex>",
  "vout": 0,
  "amount_grains": "100000000",
  "fee_grains": "12000",
  "block_height": 142851,
  "confirmations": 1
}
```

- Valid `status` values: `"pending_approval" | "unsure" | "mempool" | "confirmed" | "failed"`.
- Transitions: `pending_approval` -> `unsure | mempool | failed`; `unsure` -> `mempool | confirmed | failed`; `mempool` -> `confirmed | failed`.
- Unknown payments MUST return `OTHER`.

### `make_scruple_address`

Derives and returns a fresh `xsl1...` receive address.

**Params:** `{}` or `{ "label"?: string }`

**Result:** `{ "address": "xsl1..." }`

## Error Codes

Inherits all NIP-47 core error codes (`RATE_LIMITED`, `NOT_IMPLEMENTED`, `INSUFFICIENT_BALANCE`, `QUOTA_EXCEEDED`, `RESTRICTED`, `UNAUTHORIZED`, `UNSUPPORTED_ENCRYPTION`, `INTERNAL`, `OTHER`) and defines six Scruple L1 codes. Any retry of `pay_scruple` MUST reuse the same `idempotency_key`.

| Code | Origin | Meaning / Client Action | Safe to Retry? |
|---|---|---|---|
| `RATE_LIMITED` | NIP-47 | Too many requests. Retry with backoff, same `idempotency_key`. | Conditional |
| `NOT_IMPLEMENTED` | NIP-47 | Method unsupported by this wallet. | No |
| `INSUFFICIENT_BALANCE` | NIP-47 | Not enough spendable grains for amount + fee. | No |
| `QUOTA_EXCEEDED` | NIP-47 | Connection spending budget exceeded; user must raise budget. | No |
| `RESTRICTED` | NIP-47 | Connection lacks permission for this method. | No |
| `UNAUTHORIZED` | NIP-47 | Unknown or revoked connection secret; re-pair required. | No |
| `UNSUPPORTED_ENCRYPTION` | NIP-47 | Request did not use `nip44_v2` or omitted `encryption` tag. | No |
| `INTERNAL` | NIP-47 | Unexpected internal error; check `lookup_payment` before any retry. | Conditional |
| `OTHER` | NIP-47 | Payment not found (`lookup_payment`), terminal `failed` duplicate, or unspecified error. | No |
| `USER_REJECTED` | SWC | User declined interactive approval prompt. | No |
| `INVALID_ADDRESS` | SWC | Malformed or wrong-network `xsl1...` address. | No |
| `DUST_AMOUNT` | SWC | Amount below Scruple L1 dust relay floor (`5,000` grains). | No |
| `FEE_EXCEEDED` | SWC | Required fee exceeds `max_fee_grains`. Retry with higher cap, same `idempotency_key`. | Conditional |
| `UTXO_LOCKED` | SWC | Spendable UTXOs locked in unconfirmed spends. Retry after sync/confirmation, same `idempotency_key`. | Conditional |
| `WALLET_LOCKED` | SWC | Wallet vault locked. Retry after unlock, same `idempotency_key`. | Conditional |
