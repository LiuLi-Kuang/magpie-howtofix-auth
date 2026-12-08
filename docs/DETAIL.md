# HowToFix for magpie — implementation notes

## Hooks

| hook | Does |
|---|---|
| `config` | Declares provider `howtofix` and the default models |
| `auth.methods` | `api` (paste an `sk-` key) |
| `auth.loader` | Adds `Authorization: Bearer <key>` to every request (OpenAI-compatible) |
| `auth.usage` | Credit pool (`/api/cli/auth/check`) + plan (`/v1/dashboard/billing/*`), cached 10 min |
| `auth.checkin` | Runs `howtocode checkin [--status]`, one isolated agent dir per account for the device id |
| `auth.action` | Usage-card buttons (`Check in now (staggered)`, `Refresh`) |
| `provider.models` | `GET /v1/models`, per-key allow-list |

## HowToFix endpoints

| Purpose | Endpoint | Auth |
|---|---|---|
| Models | `GET https://api.howtofix.id/v1/models` | Bearer |
| Credit pool | `GET https://api.howtofix.id/api/cli/auth/check` | Bearer |
| Plan limit | `GET https://api.howtofix.id/v1/dashboard/billing/subscription` | Bearer |
| Used | `GET https://api.howtofix.id/v1/dashboard/billing/usage` | Bearer |
| Check-in status | `GET https://api.howtofix.id/v1/cli/checkin` | Bearer + HMAC signature |
| Check-in claim | `POST https://api.howtofix.id/v1/cli/checkin` | Bearer + HMAC signature |

> The check-in endpoint requires an HMAC signature and a device id, so it is **not reimplemented** — the plugin always goes through the official `howtocode`.

## Anti-abuse

- One stable agent dir per account -> isolated device id, avoiding "one device claiming for several accounts".
- Check-in is idempotent (checks `--status` first), jitters between accounts, and usage is cached 10 minutes.

## Known limitations

- `auth.usage.windows` is left empty for now; only `balance` / `plan` are filled (field semantics to be confirmed on-device; a progress bar can be added later).
- Resolving `howtocode` inside the plugin host (Bun): on Windows it relies on `howtocode.cmd` being on PATH; a `HOWTOCODE_BIN` override may be added later.
