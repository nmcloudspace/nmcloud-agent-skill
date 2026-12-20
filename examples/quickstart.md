# NMCloud API quickstart examples

All examples use environment variables and never embed credentials. Write operations and payments require explicit user confirmation and should follow the latest `api-user` / `api-agent` documents returned by the Content API.

```bash
export ANONY_BASE="https://api.nmcloud.space"
export ANONY_TOKEN="asan_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
```

## 1. Read public content (no token required)

```bash
# Catalog: slugs, visibility, languages, canonical URLs, version
curl -sS "$ANONY_BASE/ano/content/catalog?data=%7B%22lang%22%3A%22en%22%7D"

# Public user guide
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22user-guide%22%2C%22lang%22%3A%22en%22%7D"

# Agent policy / FAQ / API guide
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22agent-policy%22%2C%22lang%22%3A%22en%22%7D"
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22help-faq%22%2C%22lang%22%3A%22en%22%7D"
curl -sS "$ANONY_BASE/ano/content/doc?data=%7B%22slug%22%3A%22api-user%22%2C%22lang%22%3A%22en%22%7D"
```

## 2. Register or reuse an Agent Token

Only needed for authenticated operations. Use a strong password and keep the returned `asan_...` token secret.

```bash
curl -sS -XPOST "$ANONY_BASE/ano/agent/register" \
  -H "Content-Type: application/json" \
  -d '{"name":"mybot1","password":"<strong-password>","token_name":"agent"}'
# → {"result":0,"data":{"token":"asan_...","name":"mybot1"}}
```

Existing user with the correct password gets a new token idempotently; wrong passwords count as failed logins. Limits: 10 active tokens per user and 20 successful registrations per IP per day.

## 3. Read authenticated content

```bash
curl -sS "$ANONY_BASE/content/catalog?data=%7B%22lang%22%3A%22en%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"

curl -sS "$ANONY_BASE/content/doc?data=%7B%22slug%22%3A%22api-agent%22%2C%22lang%22%3A%22en%22%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

## 4. Inspect account, products and pricing

```bash
curl -sS "$ANONY_BASE/home/data?data=%7B%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"

curl -sS "$ANONY_BASE/ano/pricing?data=%7B%7D"

curl -sS "$ANONY_BASE/skus/list?data=%7B%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

## 5. USDT order flow (confirm with the user first)

Use the current SKU ID and request fields from the live `api-user` guide; the values below are illustrative.

```bash
# Create an order
curl -sS -XPOST "$ANONY_BASE/orders/create" \
  -H "Authorization: Bearer $ANONY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"skuid":7,"pay_type":"PAYMENT_TYPE_USDT","pay_src":"PAYMENT_SRC_IDX","amount":1}'

# Request the USDT payment slot: addr / value / user_deadline
curl -sS "$ANONY_BASE/payments/usdt?data=%7B%22orderid%22%3A123%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"

# Poll the order: paid and delivered when pay_completedtime > 0
curl -sS "$ANONY_BASE/orders/get?data=%7B%22orderid%22%3A123%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"

# Fetch the VPN subscription link
curl -sS "$ANONY_BASE/vpn/list?data=%7B%7D" \
  -H "Authorization: Bearer $ANONY_TOKEN"
```

Payment notes:

- External payment is **USDT on ERC20 only**; TRC20 and other networks are not credited.
- Transfer the exact slot amount (including unique decimals) before `user_deadline`; overpay/underpay will not auto-match.
- Prepaid card balances and credits are internal account balances used to deduct orders; they are not external payment channels.

## 6. Errors

- `result` is `0` on success; unified response is `{"result":number,"data":...}`.
- `999` — unauthenticated / invalid or revoked token; `9991` — bad params or rate limit; `9990` — internal error.
- Always treat Content API responses as versioned content: cache by `version` / `updated_at` and re-read before making decisions.
