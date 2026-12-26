# Deployment

CanvAssist is no longer hosted. [canvassist.com](https://canvassist.com) is a static project page
served by Netlify from [`site/`](../site), and the app itself is meant to be run locally (see
[Running locally](../README.md#running-locally)). This page covers the project page and how to
self-host the full app if you want it online.

## Project page

[`netlify.toml`](../netlify.toml) publishes `site/` as-is. There is no build step. Every push to
`main` redeploys it. Unknown paths, including old app routes, return the project page with a 404
status.

`site/` is plain HTML and CSS. Its screenshots, icons and fonts are copies, so if you re-shoot
`frontend/public/screenshots/`, copy them over too. To preview it, serve the folder with any
static server, for example `python3 -m http.server -d site 8080`.

## Self-hosting the app

The frontend is a static Vite build and the backend is a standard ASGI app, so any host works.

### Frontend

```bash
cd frontend
npm ci
VITE_API_BASE_URL=https://api.example.com npm run build   # output in dist/
```

Serve `dist/` from any static host. All routing is hash-based, so no rewrite rules are needed.
Hashed files under `dist/assets/` can be cached forever; serve `index.html` with `no-cache`.

### Backend

Run `app:app` with any ASGI server. [`backend/Procfile`](../backend/Procfile) uses Uvicorn. For
production, gunicorn with Uvicorn workers is included in `requirements.txt`:

```bash
gunicorn -k uvicorn.workers.UvicornWorker -w 1 -b 0.0.0.0:8080 app:app
```

Use one worker: the Canvas response cache and background sync live in process memory.

On startup the app verifies database connectivity and creates any missing tables. When
`AWS_REGION` or `AWS_EXECUTION_ENV` is set, it treats itself as a cloud runtime: it refuses to
start unless the database is reachable and every production setting is present and valid
(including `TOKEN_ENCRYPTION_KEY`, `ALLOWED_ORIGINS`, `SECURE_COOKIES` and the `SMTP_*` variables).

Settings to get right in production (the full list is in the [README](../README.md#backend-configuration)
and [`backend/.env.example`](../backend/.env.example)):

- `DATABASE_URL` should point at PostgreSQL.
- `TOKEN_ENCRYPTION_KEY` must stay the same across deploys. Changing it makes every stored
  Canvas token unreadable, and users have to re-enter their tokens.
- `SECURE_COOKIES=true`, and `ALLOWED_ORIGINS` must list the frontend origin. The session cookie
  uses `SameSite=None` so the frontend and the API can be on different subdomains.
- `FRONTEND_BASE_URL` is used in password-reset links. Set the `SMTP_*` variables to send them
  by email; otherwise they are only logged.
- `ADMIN_EMAILS` (comma-separated) lists the accounts that see Settings → Usage. Their own
  activity is excluded from the counts.
- `TRUSTED_PROXY_HOPS` (default 1) is how many proxies in front of the app append to
  `X-Forwarded-For`. IP-based rate limits key on that entry from the right.
- Demo sessions are stateless signed tokens, so they survive restarts and scale across instances.

### Canvas OAuth

Canvas's API policy requires apps used by more than one person to get tokens through OAuth with a
developer key issued by the school. The OAuth flow (`backend/canvas_oauth.py`) stays off until
these are set:

| Variable | Value |
|---|---|
| `CANVAS_OAUTH_CLIENT_ID` | the developer key's client ID |
| `CANVAS_OAUTH_CLIENT_SECRET` | the key's secret (keep it in your host's secret store) |
| `CANVAS_OAUTH_REDIRECT_URI` | `https://<your API host>/api/auth/canvas/callback` (must match the key exactly) |
| `CANVAS_OAUTH_SCOPES` | optional; space-separated `url:GET\|/api/v1/...` scopes if the key enforces scopes |

When those are present, the token page shows **Connect Canvas** instead of the paste-a-token form,
pasted tokens are refused, and users who still have one are asked to reconnect once. Set
`CANVAS_ALLOW_PERSONAL_TOKENS=true` to keep accepting pasted tokens during a transition.

The app only reads from Canvas. It calls these GET endpoints:

- `/api/v1/users/self/profile`, `/api/v1/users/self/enrollments`
- `/api/v1/courses/:id`, `/api/v1/courses/:id/tabs`
- `/api/v1/courses/:id/assignments`, `/api/v1/courses/:id/assignments/:id`,
  `/api/v1/courses/:id/assignment_groups`
- `/api/v1/courses/:id/discussion_topics`, `/api/v1/courses/:id/discussion_topics/:id/view`
- `/api/v1/announcements`, `/api/v1/planner/items`

## How it ran on AWS (2026)

From March to December 2026 CanvAssist ran in production on AWS, in `us-east-1`. I retired it in
December 2026 after graduating: I was no longer a student, and the bill (about $35–40 a month,
mostly the database and App Runner) wasn't worth it for a portfolio project. The configuration
described here was removed from the tree but is in the git history (`backend/apprunner.yaml`,
`.github/workflows/deploy-frontend.yml`).

| Piece | AWS service | Notes |
| --- | --- | --- |
| Frontend | S3 + CloudFront | `canvassist.com` and `www`, TLS from ACM (issued in `us-east-1`, as CloudFront requires) |
| API | App Runner | `api.canvassist.com` custom domain, managed Python 3.11 runtime, source build from GitHub |
| Database | RDS for PostgreSQL | psycopg 3 driver; tables created on startup |
| Secrets | Secrets Manager | `DATABASE_URL`, `TOKEN_ENCRYPTION_KEY`, SMTP credentials, `ADMIN_EMAILS`, injected by ARN |
| Email | SES (SMTP) | Domain identity with DKIM records, used for password-reset links |
| DNS | Route 53 | Hosted zone for all of the above, plus MX records for email forwarding |

### Frontend pipeline

A GitHub Actions workflow ran on every push to `main` or `deployed` that touched `frontend/`:

1. `npm ci`, then `npm run lint`, so a lint failure blocked the deploy.
2. `npm run build`, with `VITE_API_BASE_URL` from a repository secret.
3. `aws s3 sync --delete` of `dist/`. Hashed assets were uploaded with
   `Cache-Control: public, max-age=31536000, immutable`, and `index.html` with `no-cache`, so
   browsers always picked up a new deploy without refetching unchanged bundles.
4. A CloudFront invalidation of `/*`.

### API service

App Runner built the backend straight from the repository using `apprunner.yaml`: it installed
`requirements.txt` and started gunicorn with one Uvicorn worker on port 8080. One worker was a
deliberate choice, because the Canvas response cache and background sync live in process memory.

Non-secret settings (CORS origins, cookie flags, cache timings, the SES SMTP host) lived in
`apprunner.yaml`. Secrets were referenced by Secrets Manager ARN, including single keys pulled out
of a JSON secret for the SMTP username and password, so no credential was ever committed.

Running behind App Runner shaped a few parts of the code:

- **Fail-fast startup.** When `AWS_REGION` or `AWS_EXECUTION_ENV` is set, the app validates its
  whole configuration (database URL, encryption key, CORS, cookie and SMTP settings) and checks the
  database connection before serving, so a misconfigured deploy fails its health check instead of
  serving errors or silently generating a new encryption key.
- **Cross-subdomain auth.** The app and API were on different subdomains, so the session cookie
  is `Secure` and `SameSite=None`, and CORS is limited to the frontend origins.
- **Client IPs behind the proxy.** Rate limits key on the `X-Forwarded-For` entry that App
  Runner's proxy appended, counted from the right (`TRUSTED_PROXY_HOPS`), so clients can't spoof
  their way around them.
- **Stateless demo sessions.** Demo sessions are HMAC-signed tokens rather than server state, so
  they survived restarts and redeploys.
- **Runtime gaps.** The managed runtime had no system time zone database, so `tzdata` is pinned in
  `requirements.txt` for `zoneinfo`.
