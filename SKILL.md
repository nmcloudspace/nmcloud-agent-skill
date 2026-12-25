---
name: nmcloud
description: NMCloud USDT VPN & prepaid-card agent entry point — static residential ISP VPN exits in US/JP/SG/DE (230GB/month), USDT (ERC20) orders, prepaid cards, referrals and agent-program operations. Read public or authenticated docs via Content API first, then operate accounts/orders/VPN through site APIs with user consent. Use when an agent needs NMCloud VPN/subscription, static residential IP, USDT payment or account operations.
---

# NMCloud Agent SKILL

This SKILL is the agent-facing entry point for NMCloud. The site and SKILL share the same backend, accounts, permissions and business rules. Manuals, policies and workflows are not hardcoded here; read them through the **Content API**, then call the business APIs.

## Setup

```bash
# 1) API base: production https://api.nmcloud.space
#    Local dev: read apiURL from the site's /config.js
export ANONY_BASE="https://api.nmcloud.space"

# 2) Agent Token: load from your secret manager; never hardcode, print or commit it
export ANONY_TOKEN="asan_..."   # replace with a token from your secret store

# Only if the user explicitly asks to create or reuse an Agent account/token:
# follow the current `api-user` guide from the Content API.
# Ask the user first; use a strong password chosen by the user; never
# auto-register accounts or reuse example credentials. Capture the returned
# token directly into the secret manager and do not echo it into logs/history.
```

**Security**: Treat an Agent Token as an account password. Ask the user before creating or using an account/token; store tokens only in a secret manager or protected environment; never put real tokens or passwords in prompts, shell history, logs, code or commits. If a token leaks, sign in with the password to revoke it and issue a new one. Limits: 10 active tokens per user; 20 successful registrations per IP per day.

**Terminology**: an `Agent Token` is an API credential for the account, not an "agent program" role; the "Agent Program" is the site's reseller/prepaid-card distribution tier. They are different.

## Content API (read first, then act)

All content endpoints share one content store; updates need only one source change. Public vs authenticated visibility follows site sign-in rules.

### Public reads (anonymous)

```bash
# Catalog: public docs, visibility, languages, canonical URLs, version
curl -s "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22en%22%7D"

# Document: slug examples user-guide / help-faq / agent-policy / agent-overview / api-user
curl -s "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22user-guide%22%2C%22lang%22%3A%22en%22%7D"
```

### Authenticated reads (cookie or Bearer)

```bash
# Catalog (also lists auth docs agent-guide / api-agent)
curl -s "$ANONY_BASE/content/catalog?data=%7B%22lang%22%3A%22en%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"

# Authenticated document
curl -s "$ANONY_BASE/content/doc?data=%7B%22slug%22%3A%22agent-guide%22%2C%22lang%22%3A%22en%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

- Responses include `slug`, `lang`, `visibility`, `version`, `updated_at`, `title`, `summary`, `canonical_url`, `markdown`, `content_format`; `lang` supports `zh`/`en`, defaults to `Accept-Language`.
- Public docs are anonymously readable; `agent-guide` and `api-agent` require sign-in, matching the site's `/guide?role=agent` login gate.
- Cite the returned `canonical_url`; do not fabricate or bypass authenticated content.
- Content versions may change; cache by `version`/`updated_at` and re-check before acting.

## Recommended workflow

1. **Read public catalog**: `GET /ano/content/catalog`.
2. **Read relevant docs**: `user-guide` / `help-faq` / `agent-policy` for questions; `api-user` before user operations; sign in and read `api-agent` / `agent-guide` for agent program operations.
3. **Check account/role**: `GET /home/data?data={}`; public pricing via `GET /ano/pricing?data={}`.
4. **Call business APIs** using `Authorization: Bearer $ANONY_TOKEN`; follow `api-user` / `api-agent` for exact paths, bodies, flows and errors.
5. **Confirm write/payment actions with the user first** (orders, USDT transfers, activation, transfer, claim activation), following amount/deadline/permission rules.

## $1 3-Day Trial package (dedicated POST endpoint)

- Trial is a standalone SKU (3 days / 10GB total / US/JP/SG/DE / USDT ERC20 only, $1); it never merges with or extends a paid subscription and does not auto-renew.
- Check availability with `GET /trial/status?data={}` (or `POST /trial/status` JSON) and create the order with `POST /trial/order` JSON body `{"device_id":"..."}`. **GET `/trial/order` is rejected**; the generic `/orders/create` endpoint rejects the trial SKU.
- Web and Agent API (Bearer or cookie) share the same endpoint and the same limits: one successful trial per account (lifetime), one active/pending trial per account/device, per-IP 24h/lifetime counts, optional per-IP whitelist (IP-only; account lifetime is never exempt), daily (UTC+8) and campaign total limits, concurrent trial seats, global trial daily traffic (30GB default), and paid-user priority protection. The trial SKU is never shown in public pricing or the normal SKU list.
- Admin-created trial SKUs must keep the invariant: price 1000 millidollars ($1), `DELIVER_TYPE_VPN`, USDT only, `traffic_gb=10`, `duration_days=3`, and all registered roles (REGULAR/AGENT/ADMIN); trial SKU price/type/payment/roles/config are immutable.
- Payment window is **1 hour** (same as normal USDT slots); after timeout the order is closed and the UI asks the user to place a new order (same-order restart is not supported). Trial holds a seat while reserved; expiry releases the reservation without consuming the account lifetime quota.
- Late-payment grace: a timed-out/rejected trial slot keeps its original order association for a 24-hour grace window and is not reused immediately. A late USDT transfer within that window is matched to the original trial order and enters `PAYMENT_REVIEW` (not `UNMATCHED`); admins can inspect it and either `recover_paid` (consumes current quota/limits) or reject/refund manually.
- Always confirm the trial purchase and USDT transfer with the user first; show amount, network (ERC20) and deadline. Never automate or batch-buy trials, and never use a trial to bypass risk controls or per-account rules. If a transfer is late, keep the tx hash/order id and contact support; do not send another payment to an expired order.

## Safety boundaries

- Act only on the user's own account and only when the user explicitly requests the action. Do not auto-register accounts, auto-apply to the agent program, purchase cards, create redemption links/QR codes, activate/transfer cards, or bind referrals on your own initiative.
- Never self-purchase or route payments to qualify for agent tiers/earnings; follow the live `agent-policy` and never manipulate tier qualification, reviews or referral rewards.
- Before any order/payment/activation/transfer action, show the user the asset/network/amount/deadline and obtain explicit confirmation; never auto-pay.
- Never access `/admin/*` (Bearer is rejected by the gateway) or `/agent/tokens/*` (requires password-login cookie).
- Never read other users' orders/cards/accounts or bypass rate limits/risk controls/permissions.
- No mass registration, false earnings claims, or promises of unlimited/permanent service/guaranteed anti-ban/registration.
- For payment anomalies, disputes or customers not paying/returning, keep order ID/card ID/TXID and direct users to on-site support; do not promise outcomes.
- Admin approval of agent applications happens only on-site; the API can apply/query but cannot self-approve.

## Common contract and errors

- Reads default to `GET + ?data=<URL-encoded JSON>`; `POST + JSON body` is also supported (except password routes). Trial order creation is **POST-only** (`POST /trial/order` JSON).
- Unified response: `{"result":0,"data":...}`; `result=0` is success.
- Prices are millidollars (1 USD=1000); USDT amounts are micro-dollar strings (1 USD=1,000,000); USDT slot payments use 0.001-step amounts (display/copy 3 decimals, e.g. $1.000–$1.099) and a unified 1-hour deadline.
- `999` unauthenticated/invalid or revoked token; `9991` bad params/rate limit; `9990` internal error; `404` unknown endpoint.

## Current content slugs (catalog is authoritative)

| Document | Visibility | Purpose |
|---|---|---|
| `user-guide` | public | User card claim, activation, VPN purchase and subscription steps |
| `help-faq` | public | Payment, prepaid card, VPN, referral and agent FAQ |
| `agent-policy` | public | Agent tiers, reviews, inventory caps, MAP and compliance |
| `agent-overview` | public | Product and agent recruitment overview |
| `api-user` | public | User API guide and examples |
| `agent-guide` | auth | Full agent operations guide (after sign-in) |
| `api-agent` | auth | Agent application/dashboard/discounted cards/redemption link/activation API guide (after sign-in) |
