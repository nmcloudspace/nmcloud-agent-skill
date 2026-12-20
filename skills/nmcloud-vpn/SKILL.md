---
name: nmcloud-vpn
description: NMCloud USDT VPN for AI agents — buy, renew or query static residential ISP VPN exits in US/JP/SG/DE (230GB/month) and NMCloud prepaid cards using USDT (ERC20) via site APIs. Use when a user needs a VPN, static residential IP, USDT-only VPN subscription or prepaid card top-up on NMCloud. Read current Content API docs first and confirm all payment/write actions with the user.
---

# NMCloud VPN Agent SKILL

Focused VPN entry point for NMCloud. It shares the same backend, accounts, permissions and business rules as the full `nmcloud` SKILL; read current docs through the Content API before acting.

## Quick setup

```bash
# API base: production https://api.nmcloud.space
export ANONY_BASE="https://api.nmcloud.space"

# Read public docs first (anonymous)
curl -sS "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22en%22%7D"
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22user-guide%22%2C%22lang%22%3A%22en%22%7D"

# Only if authenticated operations are needed: register/reuse an Agent Token
curl -sS -XPOST "$ANONY_BASE/ano/agent/register" \
  -H "Content-Type: application/json" \
  -d '{"name":"mybot1","password":"<strong-password>","token_name":"agent"}'

# Use the returned token as a Bearer credential
export ANONY_TOKEN="asan_..."
```

## VPN workflow

1. **Read the live docs**: public `user-guide`, `help-faq`, `agent-policy` and `api-user` via `/ano/content/doc`; after sign-in read `agent-guide` and `api-agent` via `/content/doc` with `Authorization: Bearer $ANONY_TOKEN`. The catalog and API guides are authoritative.
2. **Check account and offers**: `GET /home/data?data={}` for role/balance/config; `GET /ano/pricing?data={}` for public pricing; `GET /skus/list?data={}` with Bearer for current SKUs.
3. **Order and pay only after explicit user confirmation**: follow `api-user` for exact request fields. The normal flow is `POST /orders/create` (use the current SKU ID and payment source from the doc), `GET /payments/usdt?data={"orderid":...}` for the USDT payment slot, then poll `GET /orders/get?data={"orderid":...}` until paid/delivered.
4. **Get the subscription**: `GET /vpn/list?data={}` returns the subscription link. Treat subscription URLs as secrets.
5. **Prepaid cards / agent program**: sign in and read `api-agent` and `agent-guide` before applying, viewing dashboards, buying discounted cards, creating customer redemption links or activating after payment.

## Safety boundaries

- External payment is **USDT on ERC20 only**. TRC20 and other networks are not credited. Pay the exact slot amount before `user_deadline`; overpay/underpay will not auto-match.
- Obtain explicit user confirmation before orders, USDT transfers, card activation/transfer, redemption claims or any write/payment action.
- Never expose tokens, passwords, subscription URLs or redemption links/QR codes in logs, code or chat.
- Never access `/admin/*` or `/agent/tokens/*` with a Bearer token; never read other users' data or bypass rate limits, risk controls or permissions.
- No promises of unlimited/permanent service, guaranteed anti-ban/registration, or investment returns.
- Preserve order ID, card ID and TXID for support on payment anomalies; do not promise outcomes.

## Common contract and errors

- Reads default to `GET ?data=<URL-encoded JSON>`; `POST + JSON body` is equivalent on business routes (password routes use POST JSON).
- Response: `{"result":0,"data":...}`; `result=0` means success.
- Prices are millidollars (1 USD = 1000); USDT amounts are micro-dollar strings (1 USD = 1,000,000).
- `999` unauthenticated/invalid/revoked token; `9991` bad params/rate limit; `9990` internal error; `404` unknown endpoint.

## Full reference

- Full English SKILL: `https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/SKILL.md`
- Full Chinese SKILL: `https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/SKILL.zh.md`
- Public docs index: `https://nmcloud.space/llms.txt`
- Compliance notes: `https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/COMPLIANCE.md`
