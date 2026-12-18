# EAT · Restaurant Reviews (Progressive Web App)

**An offline-first Progressive Web App for discovering and reviewing New York restaurants, built for the Udacity Mobile Web Specialist Nanodegree and redesigned with Bootstrap 5 and Leaflet.**

> **[→ Open the Live Demo](#[https(https://github.com/tatiana-passarella/my-progressive-web-app)])** *(add GitHub Pages URL)*
> Runs out of the box as a static web app (no backend required) and automatically connects to the local Sails API if available on `localhost:1337`.
---

## Why I built this
I refreshed the UI of of the app I had built as the capstone project for my Udacity Mobile Web Specialist Nanodegree
> **[→ Capstone project](# https://github.com/tatiana-passarella/my-progressive-web-app)**
focused on building a responsive, accessible, offline-capable web application from scratch using Service Workers, IndexedDB, and Background Sync.

This version doesn't require that visitor spin up a Node/Sails server or provide a Google Maps API key and I decoupled the data layer:
- **Zero-setup demo mode:** Ships with static JSON data exported from the original database, while keeping `IndexedDB`, `localStorage`, and the optional `localhost:1337` API integration intact.
- **Open map stack:** Replaced the key-gated Google Maps embed with **Leaflet + OpenStreetMap** and custom markers.
- **Editorial Bootstrap 5 UI:** Rebuilt the interface with a warm paper-and-crimson palette, responsive grid, accessible star-rating form, and live online/offline status feedback.

---

## Explore it in 30 seconds

1. **Filter & locate:** Narrow down the 10 New York restaurants by *Neighborhood*, *Cuisine*, or *Favorites only*, and hover any card to highlight its pin on the sticky map (or tap the map toggle on mobile).
2. **Inspect a restaurant:** Open a card to see its hero photo, opening hours (with today's row highlighted), location map, directions link, and average rating breakdown.
3. **Save favorites & write a review:** Toggle the heart button or submit a new star-rated review—changes persist locally in demo mode, or queue in IndexedDB for Background Sync when paired with the local server offline.

---

## What's inside

- **Offline-First Service Worker (`sw.js`):** Precaches the app shell, Bootstrap/Leaflet vendor assets, data files, and thumbnail images (`CACHE_NAME = EAT_restaurant-review-v4`), with network-first navigation and cache-first static assets.
- **IndexedDB & Outbox Sync (`dbhelper.js`):** Stores restaurants and per-restaurant reviews in `EAT_restaurant-review` (`idb.min.js`) and queues offline review submissions in an `outbox` object store for `sync` events when running against the Sails API.
- **Interactive Leaflet Map:** Fits bounds to the currently filtered restaurants, binds popups with quick links, and keeps card hover/focus synchronized with map markers.
- **Responsive & Installable PWA (`manifest.json`):** Includes web app manifest metadata, standalone display mode, and home-screen icons (`256×256` and `512×512`).

---

## How this project evolved

1. **My Original Udacity Nanodegree Build (2018)**
   Implemented responsive images (`_s`, `_m`, full-size `srcset`), Service Worker caching, IndexedDB persistence, Background Sync for offline reviews, and accessibility/Lighthouse audits against Udacity's local Sails backend.
2. **2026 UI Redesign & Standalone Edition**
   Migrated the layout and components to **Bootstrap 5.3 + Bootstrap Icons**, swapped Google Maps for **Leaflet + OpenStreetMap**, added static JSON fallback (`data/restaurants.json`, `data/reviews.json`) with `localStorage` persistence for favorites/reviews, and bundled vendor assets locally so the entire app works offline.

---

## Accessibility

- Skip-to-content links on both the listing and detail pages, plus semantic landmarks (`nav`, `header`, `main`, `aside`, `footer`).
- Live status announcements (`aria-live="polite"`) for network state, filtered result counts, reviews list, and submission toasts.
- Keyboard-accessible favorite toggles (`aria-pressed`), custom radio star-rating controls with screen-reader labels, and `:focus-visible` outlines.
- Reduced-motion support via `@media (prefers-reduced-motion: reduce)`.

---

## Technical overview

Built with **HTML5, Bootstrap 5.3, Bootstrap Icons, Leaflet 1.9, Vanilla ES6+ JavaScript, IndexedDB (`idb`), and a custom Service Worker**—all vendor libraries are bundled locally under `frontend/vendor/` with no build step required.

```text
my-progressive-web-app-2026/
├── README.md
├── frontend/
│   ├── index.html               # Home: hero, filters, restaurant grid & sticky map
│   ├── restaurant.html          # Detail: hero, hours, location map, reviews & form
│   ├── manifest.json            # PWA manifest
│   ├── sw.js                    # Service Worker (precache, offline fallback, sync)
│   ├── css/app.css              # Brand tokens & visual layer on top of Bootstrap 5
│   ├── data/                    # Static demo datasets (restaurants.json, reviews.json)
│   ├── img/                     # Responsive restaurant photos, logo SVG & app icons
│   ├── js/
│   │   ├── dbhelper.js          # API/static loader, IndexedDB cache, Leaflet & EatUI
│   │   ├── index.js             # Home filters, cards, favorites & map sync
│   │   ├── restaurant.js        # Detail view, hours, score & review form
│   │   └── idb.min.js           # IndexedDB promise wrapper
│   └── vendor/                  # Local Bootstrap 5, Bootstrap Icons & Leaflet assets
└── server/                      # Optional Udacity Sails API server (port 1337)
```

### Run locally

Serve the `frontend/` directory over HTTP (required for Service Workers and `fetch`):

```bash
npx serve frontend -p 8000
```

Then open `http://localhost:8000` in your browser.

> **Optional API mode:** To test live `POST /reviews`, `PUT` favorites, and Background Sync against the original backend, run `npm install` and `node server` inside `server/` (listens on `http://localhost:1337`) before opening the frontend.
