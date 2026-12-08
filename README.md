# shipwords

A framework for running several keyword sites from one codebase: accounts, payments, credits and AI generation are written once in `packages/`; pages, look and domain belong to each site under `sites/<site>/`.

One site per keyword. Each site deploys and takes payments on its own, with its own database, storage and payment account.

## Quick start

Requirements: Node 24 (see `.nvmrc`), pnpm 10 (`corepack enable`), Postgres 17 (Docker's `postgres:17-alpine` works), and Git Bash or WSL on Windows. To go live you also need a machine that runs Docker, a Cloudflare account (DNS, R2 storage, email) and a Stripe or PayPal account.

1. Clone this repo, then install:

   ```bash
   pnpm install
   ```

2. Create your first site from the template, then install again so the new site gets its dependencies:

   ```bash
   pnpm new-site my-tool --domain my-tool.com
   pnpm install
   ```

3. Create a Postgres database for the site (for example `my_tool_dev`), then put local settings outside the repo and copy them in:

   ```bash
   mkdir -p ~/.config/shipwords
   cp sites/my-tool/.env.example ~/.config/shipwords/my-tool.env   # set DATABASE_URL and the two secrets
   pnpm setup:worktree
   ```

   Once `DATABASE_URL` is set and `BETTER_AUTH_SECRET` and `GUEST_COOKIE_SECRET` hold 32 random bytes each (`openssl rand -hex 32`; the placeholders are refused), the example file runs as-is: email sign-in works (the code is printed in the dev server's terminal), new accounts get sign-up credits, and generations use the mock upstream (`UPSTREAM_MOCK=1`), so no model key is needed. Fill in more as you need it:
   - **Real generations**: a [Yir API key](https://yir.ai/?utm_source=shipwords&utm_medium=readme), with `UPSTREAM_MOCK` turned off.
   - **Buying credits**: a Stripe test key (`sk_test_…`), then `node ../../tools/stripe-listen.mjs` in the site directory to forward webhooks.
   - **Guest free tries**: reCAPTCHA keys. Without them, visitors sign in before their first generation.
   - **Google sign-in**: a Google OAuth client with `http://localhost:<port>` as an origin. Optional; email sign-in works without it.

4. Run it:

   ```bash
   cd sites/my-tool
   pnpm db:generate && pnpm db:migrate
   pnpm dev
   ```

When you are ready to go live, follow [docs/site-launch.md](docs/site-launch.md): each site ships as a Docker image that you run on your own machine behind Cloudflare.

## Repository layout

| Directory                  | What it holds                                                                                                                                                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `packages/core`            | Postgres + Drizzle, credit ledger with idempotent writes, Stripe and PayPal billing (packs, subscriptions, refunds, disputes), Better Auth, guest quota + reCAPTCHA v3, SEO/GEO helpers, analytics proxy, headless React hooks                          |
| `packages/jobs`            | Generation runtime on Postgres (resumable job runs) with a one-way job state machine and automatic refunds, upstream adapter interface, Yir adapter (`@yir-ai/sdk`), mock upstream for local dev, S3/R2 object storage, optional ffmpeg compose service |
| `templates/ai-site`        | A complete, working AI image site copied by `pnpm new-site`: home, pricing, account, login, policy pages, `sitemap.xml`, `robots.txt`, `llms.txt`, plus its `Dockerfile` and `compose.yaml`                                                             |
| `sites/<site>`             | Your sites, one per keyword, each deployed on its own                                                                                                                                                                                                   |
| `sites/tinydeskai-example` | A complete video-effect site (photo slots, one-pass video edit, output check, repair passes, ffmpeg compose, content pages), with its `Dockerfile`, `compose.yaml` and a generation contract test                                                       |
| `apps/www`                 | A static site served by Workers: plain HTML/CSS/JS in `public/`, one Worker that only proxies `/stats/*`. The example of a site kind that is not generated from the template                                                                            |
| `tools/`                   | `new-site` scaffolder, `check-site` launch checks, `list-sites`, worktree setup, dev-port, Stripe webhook forwarding (Node built-ins only, with tests)                                                                                                  |
| `docs/`                    | Architecture, local development, launch handbook                                                                                                                                                                                                        |

Each site is a TanStack Start + React 19 app served by Node in its own Docker container, with its own Postgres database and an S3-compatible bucket (Cloudflare R2). Cloudflare stays in front as DNS and CDN.

## Common commands

```bash
pnpm new-site <dir> --domain <domain>   # scaffold sites/<dir> from the template
pnpm list-sites                         # site list generated from each site's code and README
pnpm setup:worktree                     # copy local secrets into a new worktree, fix dev ports
pnpm --filter "./sites/<site>" dev
pnpm --filter "./sites/<site>" check    # typecheck + build + launch checks
pnpm check:packages                     # core + jobs: typecheck + tests
pnpm check:template
pnpm lint && pnpm test:tools
```

## Docs

- [Architecture and design choices](docs/architecture.md)
- [Local development](docs/local-development.md)
- [Site launch handbook](docs/site-launch.md)
- [Rules for AI coding agents](AGENTS.md)

## License

[MIT](LICENSE)
