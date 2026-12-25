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

## $1 3-Day Trial package

- Trial is a standalone SKU (3 days / 10GB total / US, JP, SG, DE / USDT ERC20 only / $1); it never merges with or extends a paid subscription and does not auto-renew.
- Check eligibility with `GET /trial/status?data={}` and create the order only with `POST /trial/order` JSON. `GET /trial/order` is rejected and the generic `/orders/create` endpoint rejects the trial SKU.
- One successful trial per account lifetime; per-device, per-IP, optional IP-whitelist, daily (UTC+8), campaign, seat and global-traffic limits apply to web and Agent API equally. An IP whitelist does not exempt account lifetime or other limits; the trial SKU is never shown in public pricing or the normal SKU list.
- Payment window is 1 hour; after timeout the order closes and a new order is required. A late USDT transfer within the 24-hour grace window is matched to the original expired trial order and enters `PAYMENT_REVIEW` (not `UNMATCHED`), for admin recovery or rejection/refund. Do not send another payment to an expired order.
- Never automate or batch-buy trials, or use them to bypass risk controls, per-account limits or agent-program rules. Show the user the $1 amount, ERC20 network and deadline and obtain explicit confirmation before purchase and transfer.

## Claims and conduct

- Do not promise unlimited or permanent service, guaranteed anti-ban/registration success, or investment returns.
- Do not fabricate documentation, canonical URLs, prices, policies or account status.
- Do not use this SKILL or repository for bulk registration, unsolicited spam, impersonation, or bypassing platform rules or applicable law.
- AI agents must obtain explicit user confirmation before orders, USDT transfers, card activation, transfers, redemption-link claims or other write/payment actions.
- Agent program applications are submitted and approved on-site; APIs can apply and query, but cannot self-approve.

## Brand and links

- NMCloud name and brand assets belong to NMCloud. Use the assets in `assets/` only to refer to or link to NMCloud.
- Link to the canonical site and the documentation URLs returned by the Content API rather than mirrors that may become stale.
