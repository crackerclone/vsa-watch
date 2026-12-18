# vsa-watch

Automated vulnerability patch monitor powered by [Space Raccoon's Vulnerability Spoiler Alert](https://github.com/spaceraccoon/vulnerability-spoiler-alert-action). Runs on a 2-hour cron schedule, scanning upstream OSS repos for commits that silently fix security bugs, and creates GitHub Issues in this repo when it finds them. No external notifications — downstream ingestion (Discord, etc.) is handled separately.

## Required secrets

Add these in **Settings → Secrets and variables → Actions → Repository secrets**:

| Secret name | Description |
|---|---|
| `ANTHROPIC_API_KEY` | Anthropic API key for VSA's LLM classifier (default provider is `anthropic`, default model is `claude-sonnet-4-6`) |

`GITHUB_TOKEN` is provided automatically by Actions with the permissions declared in the workflow.

## VSA action input format

The `repositories` input takes a **JSON array of objects**, each with `owner` and `repo` fields:

```json
[{"owner":"vercel","repo":"next.js"},{"owner":"facebook","repo":"react"}]
```

The `api-key` input accepts the LLM provider's API key (Anthropic by default). The deprecated `anthropic-api-key` input still works but `api-key` is preferred.

## State / dedup

VSA tracks already-analyzed commits in a **state file** (default: `.vulnerability-spoiler-state.json` in the workspace). On a fresh runner this file starts empty, so the first run analyzes up to `max-commits` (default 50) recent commits per repo. Subsequent runs on the same runner pick up where they left off — but since GitHub Actions uses ephemeral runners, state resets each run unless you add a caching or commit-back step.

## Watchlist (Tier 1)

- [vercel/next.js](https://github.com/vercel/next.js)
- [facebook/react](https://github.com/facebook/react)
- [remix-run/remix](https://github.com/remix-run/remix)
- [withastro/astro](https://github.com/withastro/astro)
- [nuxt/nuxt](https://github.com/nuxt/nuxt)
- [sveltejs/svelte](https://github.com/sveltejs/svelte)
- [expressjs/express](https://github.com/expressjs/express)
- [fastify/fastify](https://github.com/fastify/fastify)
- [directus/directus](https://github.com/directus/directus)
- [strapi/strapi](https://github.com/strapi/strapi)

## Manual run

```bash
gh workflow run vsa-scan.yml
```

## References

- [spaceraccoon/vulnerability-spoiler-alert-action](https://github.com/spaceraccoon/vulnerability-spoiler-alert-action) — the upstream action (pinned to v1.3.0 / `26011c0a9923dbc8b56a2f6761388b536ff9e088`)
- [zabuqasem/daily-security-feed retrospective](https://github.com/zabuqasem/daily-security-feed) — 3-month community study: 73% TP rate, mean 2-day head start on CVE disclosure
