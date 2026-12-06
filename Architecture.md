# Architecture

A data-driven Vue SPA. One typed data file describes every component of the setup; routes are generated from it; a post-build prerender step turns each route into static HTML.

## Folder structure

```text
cypress/
  e2e/                 navbar.cy.ts, components.cy.ts
  support/             commands and component-testing setup
public/                CNAME, robots.txt, llms.txt, fonts/, products/ (photos), a11y/
scripts/
  routes.mjs           route table for the prerender step (reads src/routes-meta.json)
  prerender.mjs        renders each route in headless Chrome into dist/<route>/index.html,
                       writes dist/404.html and dist/sitemap.xml
src/
  main.ts              creates the app with Vue Router and Pinia
  App.vue
  routes-meta.json     title and description per route (shared by app and prerender)
  routes/
    routes.ts          router (createWebHistory, scrollBehavior, afterEach meta update)
    route-utils.ts     categoryRoute(), componentRoute()
  data/
    WorkStation-data.ts  hardware definitions for all six categories
    WorkStation-utils.ts lookup helpers
    component-types.ts   TypeScript interfaces
  pages/               Landing, Setup, Components, Category, Product, Specs, 404
  components/          navigation, footer, buttons, category boxes, image lightbox, info section
convert-images.js, convert-heic.sh   image conversion
start.sh, start.bat                  setup and dev-server helpers
```

## Build flow

```mermaid
flowchart LR
  D[src/data/WorkStation-data.ts] --> R[routes.ts<br>generated routes]
  M[src/routes-meta.json] --> R
  R --> V[vue-tsc + vite build<br>dist/index.html shell]
  V --> P[scripts/prerender.mjs<br>headless Chrome]
  M --> P
  P --> O[dist/route/index.html<br>404.html, sitemap.xml]
  O --> G[GitHub Pages]
```

## Head tags

On client navigation `Router.afterEach` sets `document.title` and the description meta from `src/routes-meta.json`. The prerender step writes the same values, plus canonical tags, into the static HTML for each route.
