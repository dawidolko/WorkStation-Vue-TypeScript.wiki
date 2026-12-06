# FAQ

### `npm run build` fails in the prerender step.
`scripts/prerender.mjs` opens the built site in Chrome through `playwright-core`, which does not download a browser. Install Google Chrome or set `CHROME_PATH` to a Chrome or Chromium binary.

### Which port does the dev server use?
Vite's default, `http://localhost:5173`. Cypress expects that address as its `baseUrl`.

### How do I add a new component to the setup?
Add it to `src/data/WorkStation-data.ts` (types in `component-types.ts`). Category and component routes are generated from the data by `route-utils.ts`. Add its title and description to `src/routes-meta.json` if it needs its own route metadata.

### The README mentions Unhead. Where is it?
It is not used. `@unhead/vue` is not in `package.json`; titles and descriptions come from `src/routes-meta.json`, set by `Router.afterEach` on navigation and written into static HTML by the prerender step. The `meta.ts` files listed in the README do not exist in `src/data/` either.

### Is there a lint script?
No. ESLint and Prettier plugins are in `devDependencies`, but there is no `lint` script and no ESLint config file in the repository root.

### Which Node version?
No version is pinned in `package.json`. The README says 16 or newer, while CI builds with Node 22; use a current LTS.

### Why are there two ways to deploy?
The GitHub Actions workflow deploys an artifact on every push to `main`/`master`. The `npm run deploy` script (gh-pages branch) is an older manual path.

### What is the difference between `start.sh` and `start.bat`?
`start.sh` checks for Node.js and npm and installs dependencies only when `node_modules/` is missing. `start.bat` always runs `npm install` before `npm run dev`.
