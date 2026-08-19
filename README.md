# Tourinza SEO

> A self-hosted, pay-as-you-go alternative to Semrush and Ahrefs.

Tourinza SEO is an all-in-one SEO platform: keyword research, rank tracking,
competitor insights, backlink analysis, site audits, and AI-visibility
tracking — plus an MCP server so AI agents (Claude Code, etc.) can query your
SEO data directly.

This project is built on top of [OpenSEO](https://github.com/every-app/open-seo)
(MIT licensed, © Ben Senescu), the open-source Semrush/Ahrefs alternative.
Rather than a monthly SaaS subscription, you bring your own
[DataForSEO](https://dataforseo.com/) API key and pay only for the data you
actually pull.

Repo: [github.com/tourinza/tourinza-seo](https://github.com/tourinza/tourinza-seo)

## Main SEO Workflows

- Keyword research
- Rank tracking
- Competitor insights
- Backlink analysis
- Site audits
- AI visibility (AI Overviews / ChatGPT / Perplexity)

## MCP & Agent Skills

Tourinza SEO exposes an MCP server so AI agents can use your SEO data
directly, plus reusable Agent Skills that walk an agent through common SEO
workflows using that MCP server. See [`docs/`](./docs) for setup guides
(`docs/mcp` content lives under `web/content/docs`).

## Getting Started

### Requirements

- A [DataForSEO](https://dataforseo.com/?aff=255379) API key — this is what
  actually supplies the SEO data (keyword volumes, rankings, backlinks,
  etc.). You pay DataForSEO directly for usage.
- Node.js + pnpm, or Docker, depending on the path below.

### Local development

```sh
pnpm install
cp .env.example .env
# fill in DATAFORSEO_API_KEY and the other required values in .env
pnpm dev
```

See [`docs/LOCAL_DEVELOPMENT.md`](./docs/LOCAL_DEVELOPMENT.md) for the full
walkthrough (database setup, auth, etc.).

### Self-hosting

Two supported paths:

- **Docker** (simplest, good for trying it out locally): see
  [`docs/SELF_HOSTING_DOCKER.md`](./docs/SELF_HOSTING_DOCKER.md).
- **Cloudflare** (recommended for a real deployment reachable by your team,
  works on Cloudflare's free plan): see
  [`docs/SELF_HOSTING_CLOUDFLARE.md`](./docs/SELF_HOSTING_CLOUDFLARE.md).

Either way you'll need your own DataForSEO API key — see
[`docs/DATAFORSEO_API_KEY.md`](./docs/DATAFORSEO_API_KEY.md) — plus a
Cloudflare account if you deploy there.

## Project layout

- `src/` — the application server (TanStack Start on Cloudflare Workers):
  auth, database (Drizzle), the MCP server, DataForSEO integration, and the
  "Sam" AI assistant.
- `web/` — the marketing site + product docs (Fumadocs), still largely
  carrying its original OpenSEO copy/branding — review and update this
  before using it as a public-facing site under a different name.
- `badseo/` — standalone site-audit crawler package.
- `plugins/` — Claude Code / Codex CLI plugin manifests for the bundled
  Agent Skills.
- `docs/`, `runbooks/`, `specs/` — operational docs, runbooks, and design
  specs carried over from upstream.

## What's changed from upstream OpenSEO

- Core app chrome (nav title, footer, page `<title>`/OG tags, web app
  manifest) has been rebranded to "Tourinza SEO".
- Everything else — application code, database schema, MCP tools, docs,
  blog content, release notes, and deployment config (Cloudflare/Alchemy,
  Docker, CI workflows) — is unchanged from upstream and still references
  "OpenSEO" / `every-app/open-seo` in places (internal binding names, docs,
  blog posts, plugin manifests). None of that affects functionality, but
  review and update it before treating this as a fully distinct public
  product.

## License

MIT — see [`LICENSE`](./LICENSE). Original work © 2026 Ben Senescu
([every-app/open-seo](https://github.com/every-app/open-seo)); modifications
© Tourinza.

## Costs

DataForSEO bills you directly for API usage based on what you query — there's
no markup here. See DataForSEO's own pricing for current rates.
