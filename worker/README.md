# VulnX Academy admin backend

The static site cannot keep GitHub credentials safely. This Cloudflare Worker is the publishing backend. It is deliberately fixed to `ezekiel3x/vulnx`, allows only the `ezekiel3x` GitHub account to publish, and asks a GitHub App installed on that one repository for short-lived write tokens.

## One-time setup

1. Create a GitHub App under the `ezekiel3x` account. Set **Contents** repository permission to **Read and write**. Turn off webhooks and any other permissions. Install it on **Only select repositories** and select `vulnx` only. Keep the App ID, installation ID, and private key.
2. Create a separate GitHub OAuth App. Set its callback URL to `https://YOUR-WORKER.workers.dev/auth/callback` after deploying the Worker once. Only the GitHub login `ezekiel3x` is accepted by the backend.
3. Install Wrangler and deploy from this directory with `npx wrangler deploy`. Set `WORKER_URL` in `wrangler.toml` to the deployed Worker URL and deploy again.
4. Add secrets without committing them:

```powershell
npx wrangler secret put SESSION_SECRET
npx wrangler secret put OAUTH_CLIENT_SECRET
npx wrangler secret put GH_APP_PRIVATE_KEY
```

Use a random secret of at least 32 bytes for `SESSION_SECRET`; paste the complete PEM private key for `GH_APP_PRIVATE_KEY`. Do not put these values in GitHub Pages or commit them.
5. Update `OAUTH_CLIENT_ID`, `GH_APP_ID`, `GH_INSTALLATION_ID`, `SITE_ORIGIN`, and `WORKER_URL` in `wrangler.toml`. The site URL is `https://ezekiel3x.github.io/vulnx/`; set `SITE_ORIGIN` to the origin `https://ezekiel3x.github.io` (without the `/vulnx` path).
6. In the OAuth App settings, set the callback URL exactly to `${WORKER_URL}/auth/callback`, then deploy once more.
7. Open `https://ezekiel3x.github.io/vulnx/admin/`, enter the Worker URL and choose **Unganisha GitHub**. GitHub login must be `ezekiel3x`.

The OAuth access token and GitHub App private key stay on the Worker. The dashboard receives a 15-minute signed session and does not save it after refresh. The Worker writes a new HTML article under `academy/posts/`, an optional image under `images/academy/posts/`, and the matching Academy card. GitHub Pages then publishes the commit.

## Repository scope

The publishing endpoint has no owner/repository inputs. Its API paths are fixed in `index.js` to `ezekiel3x/vulnx`. Confirm the App installation is restricted to that repo before adding its private key as a Worker secret.
