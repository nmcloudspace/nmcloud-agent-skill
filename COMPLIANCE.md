# NMCloud Agent Compliance & Safety Notes

This file summarizes the guardrails for using the NMCloud Agent SKILL. The live Content API documents (`agent-policy`, `api-user`, and authenticated `api-agent` / `agent-guide`) and the website remain authoritative.

## Credentials and privacy

- An Agent Token is equivalent to an account password. Keep it in environment variables or a secret manager; never commit it, print it in logs, or send it in chat.
- Never access `/admin/*`. Bearer tokens are rejected by the gateway for admin routes.
- Never call `/agent/tokens/*` with a Bearer token; token management requires password-login cookie access.
- Do not read other users' orders, cards, accounts or customer data, and do not bypass rate limits, risk controls or permissions.
- Redemption links and QR codes are one-to-one card claim tokens: treat them like card codes and never publish or forward them.

## Payments and account balances

- External payment is **USDT on ERC20 only**. TRC20 and other networks will not be credited.
- Pay the exact micro-USDT amount shown in the payment slot before the deadline; overpay or underpay will not auto-match.
- Prepaid cards and credits are internal account balances used for on-site deductions; they are not independent external payment channels.
- Agent discounts (where applicable) apply only to prepaid card purchases; VPN plans are purchased at list price. See the current `agent-policy` for tiers, MAP requirements and limits.
- Refund, return, expired-order and payment-anomaly handling follows the site rules and support flow. Preserve order ID, card ID and TXID for support; do not promise outcomes.

## Claims and conduct

- Do not promise unlimited or permanent service, guaranteed anti-ban/registration success, or investment returns.
- Do not fabricate documentation, canonical URLs, prices, policies or account status.
- Do not use this SKILL or repository for bulk registration, unsolicited spam, impersonation, or bypassing platform rules or applicable law.
- AI agents must obtain explicit user confirmation before orders, USDT transfers, card activation, transfers, redemption-link claims or other write/payment actions.
- Agent program applications are submitted and approved on-site; APIs can apply and query, but cannot self-approve.

## Brand and links

- NMCloud name and brand assets belong to NMCloud. Use the assets in `assets/` only to refer to or link to NMCloud.
- Link to the canonical site and the documentation URLs returned by the Content API rather than mirrors that may become stale.
