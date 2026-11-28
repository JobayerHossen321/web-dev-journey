# Mini Post Feed (Week 8 Capstone)

A React + Vite post feed application supporting creating, viewing, searching, deleting, and resetting posts with explicit `loading`, `error`, and `success` states, error recovery, and `AbortController` handling.

## Requirements

- Developed with Node `v24.14.0` (Vite minimum `engines`: `^20.19.0 || >=22.12.0`). Knowing Vite's actual minimum matters for someone on Node 18 because an older or unsupported Node version may fail or hit runtime/tooling incompatibilities even if `npm install` appears to start.

## Getting Started

```bash
npm install
npm run dev
```

Available scripts from `package.json`:

```bash
npm run build
npm run lint
npm run preview
```

## Persistence

Posts are stored in `localStorage` under the `week8_post_feed_v1` key.

## Week 9 Transition

In Week 9, client-side/`localStorage` persistence will be replaced by an Express REST API backed by PostgreSQL.

> **Simulated error note:** Because the mock fetch layer fails roughly 30% of the time, clicking **Reset Feed** (which triggers a fresh fetch) can show `"Network error: Failed to load posts from server."`—retrying/resetting is what re-runs the fetch, not a plain page reload when posts are already cached in `localStorage`. To start with a clean feed without hitting the simulated fetch, clear `week8_post_feed_v1` in browser storage (`localStorage.removeItem('week8_post_feed_v1')`) and reload.
