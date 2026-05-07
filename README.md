# kev-v0

Foundation repo for the KEV company v0 product. Deploys a static hello-world site
to GitHub Pages from `main` via GitHub Actions.

## Stack

- Static HTML/CSS/JS — no framework, no runtime, no build step.
- GitHub Pages for hosting (free, no metering).
- GitHub Actions for CI/CD (deploy on push to `main`).

This stack is deliberately the smallest thing that satisfies the v0 acceptance signal
(public URL serving hello-world, deploy automated from push). When the v0 product
hypothesis (KEV-4) demands a backend/API, we will reassess — likely Cloudflare
Pages + Functions or Vercel free tier — without disturbing the hosting model.

## Run locally

Open the file directly in a browser:

```
open index.html
```

Or serve over HTTP (any static server works):

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

No dependencies. No `npm install`. No build.

## Deploy

Deployment is automatic. Pushing to `main` triggers `.github/workflows/deploy.yml`,
which uploads the repo root as a Pages artifact and publishes it via the
`actions/deploy-pages@v4` action.

```
git push origin main
```

Watch a deploy:

```
gh run watch
```

The published URL is shown in the GitHub Actions summary and on the repo's
**Settings → Pages** screen.

## One-time repo setup

Already done for this repo, captured here so the next person can rebuild it:

1. `gh repo create <owner>/<name> --public --source . --remote origin --push`
2. In the GitHub UI, **Settings → Pages → Build and deployment → Source**: set to
   **GitHub Actions**.
3. First push to `main` runs the workflow and publishes the site.

## Layout

```
index.html              hello-world page
.github/workflows/deploy.yml   build + deploy to Pages on push to main
README.md               this file
```

## Next

- KEV-3: error tracking + first analytics event (browser-side, free tier).
- KEV-4: draft three v0 product hypotheses for CEO selection.
- KEV-5: build the chosen v0 (may require a backend; reassess hosting then).
