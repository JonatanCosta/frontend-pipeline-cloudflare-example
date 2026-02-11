# Cloudflare Pages Deploy Example

Example pipelines for deploying a frontend app to [Cloudflare Pages](https://pages.cloudflare.com/).

## Supported Platforms

- **GitHub Actions** — `.github/workflows/deploy.yml`
- **Bitbucket Pipelines** — `bitbucket-pipelines.yml`

Triggers on push to `main`. Builds and deploys to the configured Cloudflare Pages project.

---

## Required Variables

### GitHub (Settings → Secrets and variables → Actions)

| Type  | Name                   | Description                         |
|-------|------------------------|-------------------------------------|
| Secret | `CLOUDFLARE_API_TOKEN` | API token with Pages edit access    |
| Secret | `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Account ID              |
| Variable | `CF_PAGES_PROJECT`   | Cloudflare Pages project name       |
| Secret | `VITE_API_URL`        | (Optional) API URL for Vite build   |

### Bitbucket (Repository settings → Pipelines → Repository variables)

| Secured | Name                   | Description                         |
|---------|------------------------|-------------------------------------|
| Yes     | `CLOUDFLARE_API_TOKEN` | API token with Pages edit access    |
| No      | `CLOUDFLARE_ACCOUNT_ID` | Cloudflare Account ID              |
| No      | `CF_PAGES_PROJECT`    | Cloudflare Pages project name       |
| No      | `VITE_API_URL`        | (Optional) API URL for Vite build   |

---

## Getting Cloudflare Credentials

1. **Account ID** — [Cloudflare Dashboard](https://dash.cloudflare.com) → Overview (right sidebar).
2. **API Token** — My Profile → API Tokens → Create Token → Use **Edit Cloudflare Workers** template, add **Account → Cloudflare Pages** permissions.
