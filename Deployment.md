# Deployment

The site is deployed to GitHub Pages at **https://workstation.dawidolko.pl** (custom domain from the root [`CNAME`](https://github.com/dawidolko/WorkStation-Vue-TypeScript/blob/main/CNAME) and [`public/CNAME`](https://github.com/dawidolko/WorkStation-Vue-TypeScript/blob/main/public/CNAME), which Vite copies into `dist/`).

## Workflow: `deploy.yml` (Deploy to GitHub Pages)

- **Triggers:** push to `main` or `master`, `workflow_dispatch`
- **Node:** 22
- **Job `build`:** `npm ci`, `npm run build` (type check, Vite build, prerender with the Chrome installed on the runner), upload `./dist` as the Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v5`

## Manual deploy

`npm run deploy` builds and publishes `dist/` to the `gh-pages` branch with the `gh-pages` package. This only takes effect if the repository's Pages source is set to that branch; the workflow above uses the Actions source.

## Environment variables

| Name | Purpose |
| --- | --- |
| `CHROME_PATH` | Optional path to the Chrome binary used by `scripts/prerender.mjs`; without it the installed Chrome (`channel: "chrome"`) is used |

No secrets are used.
