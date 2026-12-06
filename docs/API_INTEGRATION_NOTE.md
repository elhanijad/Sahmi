# Sahmi: API integration note

December 6, 2026 · Team Sahmi

## Summary

Sahmi is a practice-trading app with an AI coach for 18 to 25 year olds, opened from CIH Mobile by a redirect. Learning needs no bank call, so every CIH call sits in one step, **go real**, where a user who has built five trading habits on play money opens an account and invests a first small amount.

All CIH calls go through one Sahmi adapter. In this prototype the adapter answers from a mock; with sandbox credentials it calls the CIH Wallet API, with no change to the app.

| Status | Meaning | Calls |
| --- | --- | --- |
| Functional | Real code, running in the demo | Practice trading engine, lessons, AI coach, adapter and mock layer, failure simulation |
| Simulated | Our code calls the adapter; the adapter returns a mock shaped like the CIH response | Client creation, wallet balance, cash-in, operation status |
| Planned | Designed, not built; needs CIH access or a partner | Wallet transfer, payment link, securities orders, live market data |

CIH call names and paths in this note come from the organisers' CIH Wallet API documentation. Paths are to be confirmed against that document; any field we had to assume is marked *assumed*.

## Architecture

![Sahmi integration architecture](architecture.png)

The user enters Sahmi from a button in CIH Mobile, already logged in. Inside Sahmi, only the go-real screen reaches the bank, and only through the adapter. Switching the adapter from mock to sandbox changes nothing in the app.

## Environments, authentication and headers

In the demo the adapter is a module inside the app. In the target design the phone never talks to CIH: it calls the Sahmi backend, which holds the credentials and calls CIH server to server over TLS 1.2 or higher.

| Environment | Adapter mode | CIH base URL | Data |
| --- | --- | --- | --- |
| Demo (today) | `CIH_MODE=mock` | none | Mock responses, fictional market |
| Sandbox | `CIH_MODE=sandbox` | `{CIH_SANDBOX_BASE_URL}`, from CIH | CIH test clients and test money |
| Production | `CIH_MODE=live` | `{CIH_PROD_BASE_URL}`, after CIH approval | Real clients, capped first amounts |

**Entry from CIH Mobile.** The user taps the Sahmi button in CIH Mobile, which redirects to the Sahmi web app with a short-lived signed token (OpenID Connect single sign-on with CIH as the identity provider, *assumed* until CIH confirms its SSO method). The Sahmi backend checks the token's signature and expiry, then opens its own session, so the user never logs in twice. A Back button returns to CIH Mobile. In the demo this step is skipped: the link opens Sahmi directly with a demo user.

**Authentication.** OAuth2 client credentials. The backend posts its `client_id` and `client_secret` to the CIH token endpoint and receives a short-lived bearer token. The token is cached in memory and renewed 5 minutes before it expires; on a `401` the backend renews once and replays the call once. Secrets live in the server's environment variables, never in the app, the repository or the logs.

**Headers sent on every CIH call**

| Header | Value | Why |
| --- | --- | --- |
| `Authorization` | `Bearer <access_token>` | OAuth2 access |
| `Content-Type` | `application/json` | JSON bodies |
| `Accept` | `application/json` | JSON responses |
| `Idempotency-Key` | UUID v4, one per money operation | A repeated request is not executed twice (create and money-moving calls only) |
| `X-Request-Id` | UUID v4, one per call | Traces one call across app, adapter and CIH logs (*assumed* name; CIH's tracing header to confirm) |

## Endpoint catalogue

The app only knows the left column, our own adapter routes. The adapter translates each one into the CIH call on the right, so a change on CIH's side touches one file.

| Go-real step | Sahmi adapter route | CIH capability | CIH method and path | Status |
| --- | --- | --- | --- | --- |
| Open an account | `POST /api/v1/clients` | Wallet client creation, two steps: pre-create, then activate with a one-time code | Pre-create and activate calls of the Wallet API (paths as in the CIH document) | Simulated |
| Show balance | `GET /api/v1/wallet/balance` | GetAccountBalance | `GET /1.0/wallet/balance` | Simulated |
| Add a first amount | `POST /api/v1/wallet/cash-in` | Cash IN V2 | `/2.0/transfer/cash/in/…` | Simulated |
| Check a pending operation | `GET /api/v1/operations/{reference}` | Operation status | Status call of the Wallet API, *assumed* to exist | Simulated |
| Monthly top-up to the investment account | `POST /api/v1/transfers` | WalletToWallet transfer | `/1.0/wallet/transfer/wallet` | Planned |
| Premium plan or a parent's gift | `POST /api/v1/payment-links` | Payment link | Payment-link call of the Wallet API | Planned |
| Buy or sell a real share | `POST /api/v1/orders` | Securities order | Not in the Wallet API; CIH securities channel | Planned with CIH |
| Live quotes | `GET /api/v1/quotes/{ticker}` | Market data | Not in the Wallet API; delayed Casablanca Stock Exchange feed | Planned |

**Not used:** BaaS Pro business accounts and TPE (card terminal) calls. Sahmi serves individuals; they become relevant only for a later offer to universities or student clubs.

## Request and response contract

These are the shapes of our adapter contract. The mock returns exactly these; in sandbox mode the adapter maps CIH's fields onto them. Amounts are decimals in MAD with two places, times are ISO 8601 in UTC, and every response carries `simulated` so the screen can show the "Simulated integration" label.

**Cash-in request** — `POST /api/v1/wallet/cash-in`, header `Idempotency-Key: 6f1c…`

```json
{
  "clientId": "sahmi-demo-client-001",
  "amount": 200.00,
  "currency": "MAD",
  "reference": "sahmi-ci-20261206-0001"
}
```

**Cash-in response** — `201 Created`

```json
{
  "status": "CREDITED",
  "operationId": "op-demo-48213",
  "reference": "sahmi-ci-20261206-0001",
  "amount": 200.00,
  "currency": "MAD",
  "createdAt": "2026-12-06T11:02:14Z",
  "simulated": true
}
```

`status` is one of `CREDITED`, `PENDING` or `FAILED`. A `PENDING` operation is resolved by polling `GET /api/v1/operations/{reference}`.

**Balance response** — `GET /api/v1/wallet/balance`, `200 OK`

```json
{
  "clientId": "sahmi-demo-client-001",
  "available": 200.00,
  "currency": "MAD",
  "asOf": "2026-12-06T11:02:15Z",
  "simulated": true
}
```

**Error response** — one format for every route

```json
{
  "error": {
    "code": "INSUFFICIENT_BALANCE",
    "message": "Available balance is lower than the requested amount.",
    "requestId": "b7e2…",
    "retryable": false
  }
}
```

## Call sequence for the go-real flow

The go-real screen unlocks only after five habits on play money: a first practice trade, a stop-loss, no position above 25%, two companies held, one lesson finished. Steps 1 to 4 run in the demo against the mock.

1. **Open an account.** `POST /api/v1/clients` → CIH pre-create. CIH sends a one-time code by SMS; the user types it; the adapter calls activate. Skipped if the user is already a CIH client.
2. **Add a first amount.** The user picks 100, 200 or 500 MAD. `POST /api/v1/wallet/cash-in` with a new `Idempotency-Key` → Cash IN V2.
3. **Confirm.** If the response is `PENDING` or times out, the app shows "pending" and polls `GET /api/v1/operations/{reference}` every 3 s for up to 60 s, then hands over to a push notification.
4. **Read the balance.** `GET /api/v1/wallet/balance`. The first real investment is capped at the credited amount.
5. **Fund the investment account.** `POST /api/v1/transfers` → WalletToWallet. Planned, and only if CIH confirms a wallet can fund a securities account.
6. **Place the first real order.** `POST /api/v1/orders` → CIH securities channel. Planned, to agree with CIH.

## Error handling, timeouts, retries and idempotency

Money is never moved twice and never retried silently. Read calls may retry; money calls may not.

| Adapter code | HTTP | Cause | What the user sees | In the mock |
| --- | --- | --- | --- | --- |
| `VALIDATION_ERROR` | 400 | Missing or malformed field | The field is highlighted | Yes |
| `TOKEN_EXPIRED` | 401 | CIH token expired | Nothing: backend renews once and replays | Yes |
| `INVALID_OTP` | 403 | Wrong one-time code at activation | "Wrong code", 3 tries, then a new code | Yes |
| `DUPLICATE_REQUEST` | 409 | `Idempotency-Key` already used | The original result, not a second charge | Yes |
| `INSUFFICIENT_BALANCE` | 422 | Amount above balance | "Not enough balance" and a smaller amount offered | Yes |
| `LIMIT_EXCEEDED` | 429 | Wallet limit or rate limit hit | "Limit reached, try later" | Yes |
| `UPSTREAM_TIMEOUT` | 504 | No CIH answer in time | "Pending", then status polling | Yes |
| `UPSTREAM_ERROR` | 502 | CIH 5xx | "Service unavailable", nothing charged | Yes |

HTTP codes and adapter codes are ours. The adapter maps CIH's own error codes onto them; that mapping table is filled once we have the sandbox.

**Timeouts.** 10 s per CIH call, 3 s to the token endpoint.

**Retries.** Read calls (balance, status) retry up to 3 times with backoff of 0.5 s, 1 s and 2 s. Money calls (cash-in, transfer, order) are never retried automatically; a timeout becomes `PENDING` and is resolved by a status check.

**Idempotency.** The app creates one UUID per money operation and reuses it for any repeat of that same operation, for example after a double tap or a lost connection. The adapter stores each key with its result for 24 h and returns the stored result for a repeat. If CIH supports `Idempotency-Key`, we pass it through; if not, our `reference` field plays that role.

## Security and data protection

These are design rules; in the demo only the mock's behaviour is implemented.

- **No secrets on the phone.** CIH credentials and tokens stay on the backend. The app holds only its own Sahmi session, opened from the CIH Mobile SSO token, and never sees the user's CIH password.
- **Transport.** HTTPS with TLS 1.2 or higher on every hop; certificate pinning in the mobile app.
- **Strong confirmation.** Account activation and every money call need the CIH one-time code or the CIH Mobile PIN.
- **First-amount cap.** Real cash-in is limited to 100, 200 or 500 MAD in the first month, below the wallet's own ceiling.
- **AI coach is read-only.** It sees screen events and practice data, never tokens, and has no route to a banking endpoint. It cannot place an order or move money.
- **Minimal personal data.** Sahmi stores a client id, practice history and lesson progress. Identity data stays with CIH. Processing follows Law 09-08 and the CNDP declaration, with explicit consent before go real.
- **Logs.** Each line carries `X-Request-Id`; amounts are kept, while names, phone numbers and tokens are masked.

## Other integrations: AI coach and market data

| Integration | How it works today | Status | Production plan |
| --- | --- | --- | --- |
| AI coach | The app sends the coach screen events (screen open, button tapped, idle time, trade placed) and the guide step. The coach answers, highlights the next button or corrects a mistake. It calls Claude through the claude.ai sampling capability, with a rules-based fallback when that is unavailable. | Functional | Hosted model API behind the Sahmi backend, with a token budget per user |
| Market data | A fictional market (Atlas Bank, Atlas All-Share and others) with prices generated in the app | Functional (simulated prices) | Delayed Casablanca Stock Exchange quotes through CIH or a licensed data vendor |
| Practice engine | Orders, stop-losses, portfolio limits and P&L on play money, entirely in the app | Functional | Unchanged; it never touches real money |

**Tools.** Plain HTML, CSS and JavaScript in one file, with no framework and no external library.

## Mock to real: switching, testing and open points

**Switching.** One environment variable, `CIH_MODE`, picks `mock`, `sandbox` or `live`. Both the mock and the CIH client implement the same adapter interface and return the same shapes, so the app and its screens do not change.

**Testing plan.**

- Contract tests run the same cases against the mock and the sandbox and compare the response shapes.
- Failure injection: a header `X-Mock-Scenario` (for example `INSUFFICIENT_BALANCE`, `TIMEOUT`, `DUPLICATE`) makes the mock return each error in the table above, so every error screen can be demoed.
- End-to-end: one scripted run from practice to a credited first amount, checked before each demo.

**Open points to settle with CIH**

- [ ] Sandbox access, test credentials and the token endpoint URL
- [ ] Confirm the exact pre-create and activate paths, and whether an operation-status call exists
- [ ] Whether the Wallet API accepts an `Idempotency-Key`, and how it reports a pending or failed payment
- [ ] CIH's error codes, to fill our mapping table
- [ ] Which CIH channel takes securities orders and quotes, and whether wallet funds can reach it
- [ ] Consent and CNDP declarations needed for a practice-to-real flow inside CIH Mobile
