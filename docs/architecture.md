# PoliAule - Architecture

PoliAule is a static site with no server of its own. All of its data (classrooms, occupancy, opening hours, graduation days, photos) comes from the PoliAule API at `api.poliaule.com`. The scrapers behind it, their schedules, the R2 storage and the API Worker live in their own repository, [PoliAule-Backend](https://github.com/SummaCristian/PoliAule-Backend), with their own [architecture](https://github.com/SummaCristian/PoliAule-Backend/blob/main/docs/architecture.md) and [API reference](https://github.com/SummaCristian/PoliAule-Backend/blob/main/docs/api.md). This document covers the frontend.

---

## System Overview

```mermaid
graph LR
    classDef cf fill:#ffedd5,stroke:#f97316,color:#7c2d12
    classDef browser fill:#ede9fe,stroke:#8b5cf6,color:#2e1065

    BACKEND["PoliAule-Backend<br/>(scrapers → R2 → API Worker)"]:::cf
    PAGES["Cloudflare Pages<br/>(this repository)"]:::cf
    BROWSER["Browser"]:::browser

    BACKEND -->|"/v1/* (JSON, photos)"| BROWSER
    PAGES -->|static HTML/JS/CSS| BROWSER
```

A few things the frontend relies on from the data:

- **Building hours** are resolved the same way on both sides: an explicit match in `buildings`, else the building's campus in `campus_defaults`, else `default_hours` (all from `/v1/opening-hours`). The backend's `fetch.py` (`resolve_building_hours()`) and `available-rooms-script.js` (`resolveBuildingHours()`) implement this lookup independently, keyed off the same file.
- **`"occupancy": null`** on a classroom means no source had its schedule that day (`noSchedule` rooms, or a failed fetch with nothing cached). The frontend shows it as unknown, never as free.
- **`generated_at`** in each day file only moves when the file's contents change, so it says when the data last changed, not when it was last fetched.

## Frontend Architecture

> For more detail on routing, navigation, the View Transition API, and PWA support, see [frontend.md](./frontend.md).

The frontend is vanilla ES modules with no framework, bundled and minified by Vite at deploy time (see Deployment below).

```mermaid
graph TD
    classDef entry fill:#f8fafc,stroke:#64748b,color:#1e293b
    classDef shell fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef data fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef i18n fill:#fde68a,stroke:#f59e0b,color:#713f12
    classDef component fill:#ede9fe,stroke:#8b5cf6,color:#2e1065
    classDef store fill:#f1f5f9,stroke:#475569,color:#0f172a
    classDef cf fill:#ffedd5,stroke:#f97316,color:#7c2d12

    IH["index.html"]:::entry
    SC["script.js"]:::shell
    ARS["available-rooms-script.js"]:::data
    SCS["classroom-search-data.js"]:::data
    I18N["i18n.js"]:::i18n

    SO["search-overlay.js"]:::component
    CP["campus-picker.js"]:::component
    CD["classroom-detail.js"]:::component
    CL["classroom-list.js"]:::component
    TP["time-picker.js"]:::component
    HL["hour-lens.js"]:::component
    SET["settings.js"]:::component
    TT["tooltip.js"]:::component

    IH -->|loads| SC
    SC -->|imports| ARS
    SC -->|imports| SCS
    SC -->|imports| SO
    SC -->|imports| I18N
    SC -->|imports| CP
    SC -->|imports| CD
    SC -->|imports| CL
    SC -->|imports| TP
    SC -->|imports| HL
    SC -->|imports| SET
    SC -->|registers| TT
    ARS -->|fetches via config.js API_BASE| API["api.poliaule.com"]:::cf
    SCS -->|fetches via config.js API_BASE| API
```

### Key modules

| File | Responsibility |
|---|---|
| `script.js` | App shell: splash screen, tab routing, form wiring, campus picker init |
| `available-rooms-script.js` | Fetches occupancy JSON and opening hours, exposes `findAvailableClassrooms()` |
| `classroom-search-data.js` | Loads and caches the classroom directory (`/v1/classrooms`) the search and map read |
| `components/search-overlay.js` | The Search overlay (morphs out of the tab bar's Search button): full-text search, hierarchy navigation, classroom status |
| `i18n.js` | Locale detection (browser / localStorage), `t()` translation helper |
| `components/campus-picker.js` | Campus selector (Vitrium list picker) |
| `components/bottom-nav.js` | Main navigation (Vitrium tab bar) |
| `components/campus-sheet.js` | Campus map sheet (Vitrium sheet) |
| `components/classroom-detail.js` | Classroom detail page with timeline and photo |
| `components/time-picker.js` | Morphing time input |
| `components/hour-lens.js` | Time range picker: a glass lens over the hourly slots, with a duration stepper |
| `components/settings.js` | User preferences (remembered campus, partial availability, etc.) |
| `components/tooltip.js` | Side-effect module: registers a global `data-tooltip` attribute handler |

### Classroom photos

Classroom photos come from PoliMi once a month through the backend, which serves each one at `GET /v1/photos/:id` (keyed by the classroom's own `id`, not PoliMi's internal `idfoto`) and a 640px thumbnail at `GET /v1/photos/:id/thumb`.

The frontend still loads photos on-demand when a classroom card scrolls into view or a detail page opens (`ClassroomDetail._loadPhoto()`, `utils/photo.js`'s `fetchPhotoUrl()` / `fetchThumbUrl()`), but now that's just building a URL against our own API instead of calling PoliMi directly — the response is edge- and browser-cacheable for 30 days (`Cache-Control: public, max-age=2592000, immutable`), matching the fetch cadence. Cards and search rows only ever load the thumbnail: a list of full 1500x1125 photos (~6.7 MB each, decoded) is what made older phones stutter. The detail page's hero opens on the thumbnail too (already decoded by the card, and cheap to draw through the zoom) and swaps to the full photo once the transition has landed (`ClassroomDetail._upgradePhoto()`); its blurred backdrop and extracted tint always come from the thumbnail.

### Caching and offline use

Two layers, independent of each other:

- **Data** (`available-rooms-script.js`, `classroom-search-data.js`): every API JSON response is kept in Cache Storage (`poliaule-data-v1`) with its ETag. On start-up the UI is drawn from those copies, then each file is revalidated with `If-None-Match`; the API answers `304` when it's unchanged, and the UI is redrawn (`refreshOccupancyUi()` in `script.js`) only if something came back new. A failed request falls back to the cached copy. `/v1/classrooms` is the exception, because the splash waits for it: when a cached copy exists the app starts from it and only refreshes the copy in the background, so a change to the directory shows up on the next visit. The API sends `Cache-Control: no-store`, so the browser's own HTTP cache isn't involved.
- **App shell** (`utils/pwa.js`, `VitePWA` in `vite.config.js`): a Workbox service worker generated at build time precaches `index.html`, the bundles, fonts, locales and icons (~2 MB), and caches Google Fonts at runtime, so the app opens with no connection at all. It never touches API requests. A new deploy installs in the background and waits; `utils/pwa.js` asks "Update available, Reload?" (Vitrium alert) and otherwise it takes over the next time the app is opened from scratch. It also checks for updates hourly, for home-screen apps left open for days. Not active under `npm run dev`; test it with `npm run build && npm run preview`.

### Resuming the home-screen app

iOS kills a suspended home-screen web app soon after it goes to the background, and relaunching it loads the page from scratch. `utils/resume.js` saves a snapshot (tab, campus, date, time range, scroll position, an open classroom page's hash) to `localStorage` under `poliAule_resume` on every `visibilitychange` to hidden and on `pagehide`. An inline script in `index.html` decides before first paint whether a launch resumes: running standalone and a snapshot younger than 30 minutes. It then adds `.resuming` to `<html>`, which hides the splash logo. `script.js` restores each piece through the same start-up hooks as the saved settings, and `dismissSplashOnResume()` scrolls back and fades the bare splash out with no minimum time. Browser tabs never resume. Search, the building overview, settings and the info page aren't restored.

### Localization

`i18n.js` detects locale from `localStorage` → `navigator.language` → `'en'` fallback. Supported: `en`, `it`. Translation files live in `public/locales/en.json` and `public/locales/it.json`. The `t(key)` helper is called by virtually every component.

---

## Deployment

PoliAule is hosted on **Cloudflare Pages** across two branches, each mapped to its own custom domain:

| Branch | Domain | Purpose |
|---|---|---|
| `main` | `poliaule.com` | Production |
| `beta` | `beta.poliaule.com` | Staging / preview |

Development happens on `dev`, which gets merged into `beta` for testing and then into `main` for release.

```mermaid
graph LR
    classDef branch fill:#f1f5f9,stroke:#94a3b8,color:#1e293b
    classDef staging fill:#ffedd5,stroke:#f97316,color:#7c2d12
    classDef prod fill:#dcfce7,stroke:#22c55e,color:#14532d
    classDef site fill:#ede9fe,stroke:#8b5cf6,color:#2e1065

    DEV["dev"]:::branch
    BETA["beta"]:::staging
    MAIN["main"]:::prod
    BETA_SITE["beta.poliaule.com"]:::site
    PROD["poliaule.com"]:::site

    DEV -->|merge into| BETA
    BETA -->|merge into| MAIN
    MAIN -->|Cloudflare Pages| PROD
    BETA -->|Cloudflare Pages| BETA_SITE
```

### Builds and the API


`config.js` picks the API base at runtime from `location.hostname` (`getApiBase()`): `api.poliaule.com` on poliaule.com, and on every other origin (beta, localhost) `api-beta.poliaule.com` unless the "Use Beta Backend" setting (`poliAule_useBetaBackend`) is turned off. It also fetches the Mapbox token from `GET /v1/config`. `scripts/build-beta.sh` doesn't touch it: for the beta Pages build it only swaps in the beta favicons and points the `index.html` API preconnect at `api-beta.poliaule.com`.

Each Pages build runs Vite (`npm run build` for main/dev, `npm run build:beta` for beta, output directory `dist`), which bundles and minifies `index.html`'s JS/CSS into hashed files and copies `public/` (favicons, fonts, locales, the About-page profile photo) through untouched, since those are referenced by absolute runtime path rather than imported. Source maps ship only when `CF_PAGES_BRANCH` is unset or `dev`.

Beta's data comes from its own bucket and API (`poliaule-data-beta`, `api-beta.poliaule.com`); how it's kept in sync with production is described in PoliAule-Backend's [architecture](https://github.com/SummaCristian/PoliAule-Backend/blob/main/docs/architecture.md).

The app detects its environment from `location.hostname` at startup and shows a badge for `beta.poliaule.com` and local dev.

---

## External Dependencies (CDN)

| Library | Used for |
|---|---|
| Google Fonts (Nunito) | Typography |
| Google Material Symbols | Icons |
