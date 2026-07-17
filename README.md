# ryansagent — Vercel Swag Store back-office agent

A durable AI agent built with [Eve](https://eve.dev), Vercel's filesystem-first agent
framework. It helps a store employee investigate returns, sales, products, and support
tickets for the Vercel Swag Store, and can research the open web to propose new products.

Everything is discovered from the folder layout under `agent/` — no registries to wire up.

## Structure

```
agent/
├── agent.ts                    # model + runtime config (defineAgent)
├── instructions.md             # system prompt / identity
├── channels/eve.ts             # HTTP channel + auth
├── tools/                      # 6 typed tools over the store's back-office APIs
│   ├── list_products.ts
│   ├── get_product_details.ts
│   ├── list_stock_level_for_products.ts
│   ├── sales_totals_by_product.ts
│   ├── list_historical_returns.ts
│   └── list_support_tickets.ts
├── skills/                     # multi-step workflows loaded on demand
│   ├── weekly-briefing/        #   fans out 4 tools → structured weekly report
│   └── product-ideation/       #   researcher + 3 tools → ranked, auditable ideas
└── subagents/
    └── researcher/             # web-research specialist (own prompt + context)
lib/api.ts                      # thin fetch wrapper for the store endpoints
```

**Four composable layers:** tools (typed API access) → skills (on-demand workflows) →
subagent (web-research specialist) → the `product-ideation` skill that combines all three.

## Run it

```bash
pnpm install
cp .env.example .env.local   # then fill in values (see below)
pnpm dev                     # interactive REPL; or `pnpm dev <deployed-url>`
```

### Environment

Copy `.env.example` to `.env.local` (gitignored) and set:

- `API_BASE_URL`, `BYPASS_SECRET` — the Vercel Swag Store API (behind deployment protection)
- a model credential for the AI Gateway: `AI_GATEWAY_API_KEY`, or a `VERCEL_OIDC_TOKEN`
  pulled with `vercel link` + `vercel env pull .env.local`

## Try it

- "What products do you sell?"
- "How did the store do this week?"  → loads the `weekly-briefing` skill
- "What should we make next?"        → loads `product-ideation` (researcher + back-office data)

## Deploy

```bash
vercel --prod
```

On Vercel the built-in `bash`/file tools run in Vercel Sandbox automatically; locally they
use Docker/microsandbox/just-bash depending on what's available.
