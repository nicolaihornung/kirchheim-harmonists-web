# Kirchheim Harmonists — Web Footprint

Monorepo for the Kirchheim Harmonists website and Cloudflare infrastructure.

## Structure

- [`site/`](site/README.md) — static Astro website deployed to Cloudflare Workers
- [`infra/`](infra/README.md) — Terraform-managed DNS, email routing, and infrastructure
- [`workers/email-router/`](workers/email-router/README.md) — Cloudflare Email Worker
- [`docs/requirements.md`](docs/requirements.md) — project scope and architecture decisions

## Deployment

The production website is deployed through the [`Deploy site`](.github/workflows/deploy.yml) GitHub Actions workflow. Pushing to `main` while changing files below `site/` builds the Astro site and runs `wrangler deploy`.

For local/manual deployment and search-indexing verification, follow [`site/README.md`](site/README.md).

Terraform and application deployment have separate ownership: Terraform manages infrastructure, while Wrangler manages the website and Email Worker deployments. Do not apply infrastructure changes in the site workflow.