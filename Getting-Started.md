# Getting Started

## Prerequisites

- Node.js (the README says 16 or newer; CI uses Node 22)
- npm
- Google Chrome installed locally, or a browser path in `CHROME_PATH`, for `npm run build` (the prerender step drives Chrome through `playwright-core`)

## Clone and install

```bash
git clone https://github.com/dawidolko/WorkStation-Vue-TypeScript.git
cd WorkStation-Vue-TypeScript
npm install
```

## Run

```bash
npm run dev       # Vite dev server on http://localhost:5173
```

Or use the helper scripts, which check for Node.js and npm, install dependencies when needed, and start the dev server:

```bash
./start.sh        # Linux / macOS (installs only if node_modules/ is missing)
start.bat         # Windows (always runs npm install)
```

## Build and preview

```bash
npm run build     # vue-tsc, vite build, then scripts/prerender.mjs; output in dist/
npm run preview   # vite preview of dist/
```

## Deploy manually

```bash
npm run deploy    # runs build (predeploy), then gh-pages -d dist
```

## End-to-end tests

Cypress uses `baseUrl: http://localhost:5173`, so start the dev server first:

```bash
npm run dev            # terminal 1
npx cypress open       # terminal 2, interactive
npx cypress run        # or headless
```

Specs: `cypress/e2e/navbar.cy.ts` and `cypress/e2e/components.cy.ts`.

## Images

```bash
node convert-images.js   # convert images to WebP with sharp
./convert-heic.sh        # convert HEIC photos
```
