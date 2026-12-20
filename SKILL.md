---
name: nmcloud
description: Unified NMCloud agent entry point — read public or authenticated content via the Content API and operate user accounts, orders, USDT payment, prepaid cards, VPN and referral rewards through site APIs; after sign-in, apply for or query the agent program, view dashboards, buy discounted cards, create customer redemption links and activate after payment. Use when an agent needs to retrieve information or perform operations for a user.
---

# NMCloud Agent SKILL

This SKILL is the agent-facing entry point for NMCloud. The site and SKILL share the same backend, accounts, permissions and business rules. Manuals, policies and workflows are not hardcoded here; read them through the **Content API**, then call the business APIs.

## Setup

```bash
# 1) API base: production https://api.nmcloud.space
#    Local dev: read apiURL from the site's /config.js
export ANONY_BASE="https://api.nmcloud.space"

# 2) Token: reuse an existing token, or register/reuse an account to obtain one
export ANONY_TOKEN="asan_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"

curl -s -XPOST "$ANONY_BASE/ano/agent/register" \
  -H "Content-Type: application/json" \
  -d '{"name":"mybot1","password":"Test12345","token_name":"agent"}'
# → {"result":0,"data":{"token":"asan_...","name":"mybot1"}}
#   Existing user + correct password: idempotently issues a new token; wrong password counts as a login failure
```

**Security**: a token is equivalent to the account password; keep it in env vars only and never write it to logs/code/commits. If leaked, sign in with password to revoke it and issue a new one. Limits: 10 active tokens per user; 20 successful registrations per IP per day.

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

## Safety boundaries

- Never access `/admin/*` (Bearer is rejected by the gateway) or `/agent/tokens/*` (requires password-login cookie).
- Never read other users' orders/cards/accounts or bypass rate limits/risk controls/permissions.
- No mass registration, false earnings claims, or promises of unlimited/permanent service/guaranteed anti-ban/registration.
- For payment anomalies, disputes or customers not paying/returning, keep order ID/card ID/TXID and direct users to on-site support; do not promise outcomes.
- Admin approval of agent applications happens only on-site; the API can apply/query but cannot self-approve.

## Common contract and errors

- Reads default to `GET + ?data=<URL-encoded JSON>`; `POST + JSON body` is also supported (except password routes).
- Unified response: `{"result":0,"data":...}`; `result=0` is success.
- Prices are millidollars (1 USD=1000); USDT amounts are micro-dollar strings (1 USD=1,000,000).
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
