# NMCloud Agent SKILL

Official agent-facing SKILL and public reference for integrating AI agents with NMCloud.

NMCloud provides static residential ISP VPN exits in the US, Japan, Singapore and Germany, with 230 GB monthly traffic and USDT (ERC20) as the only external payment method. It also offers a standalone `$1 3-Day Trial` package (3 days / 10GB total / US, JP, SG, DE / USDT ERC20 only), ordered only through `POST /trial/order`. This repository gives agents one entry point to read site documentation through the Content API and, when authenticated, operate user accounts, orders, USDT payments, prepaid cards, VPN subscriptions and referral rewards through the site APIs.

> Canonical site: <https://nmcloud.space/>  
> API base: <https://api.nmcloud.space>  
> Authoritative product rules and policies: the Content API catalog and the site. Read them before acting; this repository is a convenience mirror.

## Repository contents

| File | Purpose |
|---|---|
| [`SKILL.md`](./SKILL.md) | Agent SKILL (English, YAML frontmatter + instructions) |
| [`SKILL.zh.md`](./SKILL.zh.md) | Agent SKILL (Chinese) |
| [`llms.txt`](./llms.txt) | Public documentation index for LLMs and agents |
| [`llms-full.txt`](./llms-full.txt) | Combined public documentation (guides, FAQ, policies, user API) |
| [`examples/quickstart.md`](./examples/quickstart.md) | Curl examples for Content API, registration, orders and payment |
| [`COMPLIANCE.md`](./COMPLIANCE.md) | Safety boundaries, payment rules and compliance notes |
| [`assets/`](./assets/) | NMCloud v4 brand mark and horizontal logo |
| [`README.zh.md`](./README.zh.md) | Chinese overview |

## Quick start

```bash
export ANONY_BASE="https://api.nmcloud.space"

# 1. Read the public content catalog (anonymous)
curl -sS "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22en%22%7D"

# 2. Read a public document (anonymous)
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22user-guide%22%2C%22lang%22%3A%22en%22%7D"

# 3. Only if you need authenticated operations: register a token (anonymous)
curl -sS -XPOST "$ANONY_BASE/ano/agent/register" \
  -H "Content-Type: application/json" \
  -d '{"name":"mybot1","password":"<strong-password>","token_name":"agent"}'

# 4. Use the returned token as a Bearer credential
export ANONY_TOKEN="asan_..."
curl -sS "$ANONY_BASE/skus/list?data=%7B%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

Responses use `{"result":0,"data":...}` (`result=0` means success). Reads support `GET ?data=<URL-encoded JSON>` and `POST` with a JSON body; password routes use `POST` JSON, and trial orders use `POST /trial/order` JSON only (check eligibility with `GET /trial/status`). Prices are millidollars (1 USD = 1000); USDT payment amounts are micro-dollar strings (1 USD = 1,000,000); slot payments use 0.001-step amounts and a unified 1-hour deadline.

## Using with an agent

Keep `SKILL.md` in a folder named `nmcloud` inside your agent's skills directory (for example `.claude/skills/nmcloud/SKILL.md` or `~/.claude/skills/nmcloud/SKILL.md`), or give the raw URL directly to an agent that can fetch remote instructions:

- <https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/SKILL.md>
- <https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/SKILL.zh.md>
- <https://raw.githubusercontent.com/nmcloudspace/nmcloud-agent-skill/main/llms.txt>

Install with the skills CLI:

```bash
npx skills add nmcloudspace/nmcloud-agent-skill --skill nmcloud
```

The SKILL deliberately keeps changing manuals, policies and workflows in the Content API instead of hardcoding them. Agents should:

1. Read the public catalog and relevant documents first.
2. Check account/role and current pricing.
3. Use `Authorization: Bearer $ANONY_TOKEN` for business APIs.
4. Obtain explicit user confirmation before orders, USDT transfers, activation, transfer or claim/redemption actions.
5. Follow the latest API guide returned by the Content API (`api-user`, and after sign-in `api-agent` / `agent-guide`).

## Safety and compliance

See [`COMPLIANCE.md`](./COMPLIANCE.md). Key rules:

- Never expose tokens, passwords or redemption links in logs, code or commits.
- Never access `/admin/*` or attempt to read other users' data or bypass permissions/rate limits.
- External payment is USDT on **ERC20 only**; other networks are not credited. Always pay the exact slot amount before the deadline.
- Do not promise unlimited/permanent service, guaranteed anti-ban/registration, or investment returns.
- Do not use this repository for bulk registration, spam or platform-rule evasion.

## Brand assets

The `assets/` directory contains the confirmed NMCloud v4 mark (`nmcloud-mark-v4.svg`, `nmcloud-mark-v4-1024.png`) and horizontal logo (`nmcloud-logo-v4.svg`). NMCloud name and brand assets are the property of NMCloud; use them when linking to or describing NMCloud.

## Links

- Website: <https://nmcloud.space/>
- VPN-focused alias Skill: <https://github.com/nmcloudspace/nmcloud-vpn-skill>
- Read-only MCP server: <https://github.com/nmcloudspace/nmcloud-mcp>
- Public agent overview: <https://nmcloud.space/agent-overview/>
- Agent policy: <https://nmcloud.space/help#agent-policy>
- Public docs for LLMs: <https://nmcloud.space/llms.txt>
- Full public docs: <https://nmcloud.space/llms-full.txt>

## License

MIT for the SKILL and documentation; NMCloud name and brand assets in `assets/` are trademarks of NMCloud and excluded from the MIT grant. See [`LICENSE`](./LICENSE).
