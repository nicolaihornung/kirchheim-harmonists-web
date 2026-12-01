# Kirchheim Harmonists — Website

Static Astro site for the choir, deployed to **Cloudflare Workers (Static Assets)**.
Phase 1: fully static (no SSR, no adapter).

## Commands

Run all commands from the `site/` directory.

| Command                         | Action                                          |
| :------------------------------ | :---------------------------------------------- |
| `npm install`                   | Installs dependencies                          |
| `npm run dev`                   | Starts local dev server at `localhost:4321`     |
| `npm run build`                 | Builds the production site to `dist/`           |
| `npm run check`                 | Runs Astro, content, and TypeScript checks      |
| `npx wrangler deploy --dry-run` | Validates the deploy config without deploying   |

## Automated deployment

Pushing a commit to `main` (or running the workflow manually) triggers
[`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml): it installs dependencies,
runs the production build, and deploys the `dist/` directory with `wrangler deploy`.

The workflow runs for changes below `site/` and for manual `workflow_dispatch` runs.
The custom domains in `wrangler.jsonc` (`kirchheim-harmonists.de` and `www.kirchheim-harmonists.de`)
belong to Wrangler; Terraform must not manage the site Worker or its routes.

### Required GitHub Actions secrets

Set these under **Repository → Settings → Secrets and variables → Actions**:

- `CLOUDFLARE_API_TOKEN` — deploy token scoped to this Worker and zone
- `CLOUDFLARE_ACCOUNT_ID` — Cloudflare account ID

### Least-privilege token scopes

- **Account · Workers Scripts: Edit** — deploy the Worker and upload assets
- **Zone · Workers Routes: Edit** — attach custom domains
- **Zone · DNS: Edit** — custom-domain DNS setup

This is separate from the Terraform API token.

## Manual deployment

Manual deployment is useful for recovery or explicit production publishes:

```bash
cd site
npm ci
npm run build
npm run check
npx wrangler deploy --dry-run
npx wrangler deploy
```

Before deploying, confirm that you are logged in to the intended Cloudflare account:

```bash
npx wrangler whoami
```

A manual deploy uses `wrangler.jsonc` and requires the same account token permissions.
Use `npx wrangler deploy --env production` only if an environment is explicitly added to
configuration; the current production-only setup uses the top-level config directly.

## Search engine indexing

The production site is publicly indexable. `public/_headers` must not contain
`X-Robots-Tag: noindex`, `public/robots.txt` must allow crawling, and the shared layout
adds a canonical URL on every page.

After deployment, verify the public origin:

```bash
curl -I https://kirchheim-harmonists.de/
curl https://kirchheim-harmonists.de/robots.txt
curl https://kirchheim-harmonists.de/sitemap.xml
```

The root response should use HTTPS and must not contain `X-Robots-Tag: noindex`. Submit
`sitemap.xml` to Google Search Console and the equivalent Bing Webmaster Tools property;
there is no need to submit individual pages after the sitemap is discoverable.

Enabling crawling does not guarantee immediate search inclusion. Cloudflare Zone settings,
DNS, and robots/canonical directives should all remain consistent with public indexing.
