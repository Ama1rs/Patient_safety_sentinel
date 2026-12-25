# Patient Safety Sentinel

A Blueprint-inspired Tauri desktop workbench for public health surveillance — triaging suicide-risk signals, adverse drug events (ADRs), and emerging community health trends.

![Signal Intelligence Portal](Design/1/screen.png)

## Features

- **Global View** — executive pulse: active signals, escalations, feed count, and latency
- **Recent Alerts** — filterable signal queue with confidence scores, sentiment, trends, and triage status (`Investigating` / `Reported` / `Redacted`)
- **Audit Logs** — compliance trail of ingest, redaction, and source actions
- **Sources** — feed inventory with channel, coverage, freshness, and health; pause/resume individual sources
- **Extraction** — live page capture via the Rust `fetch_page_snapshot` command, returning the URL, title, description, headings, and links
  - **Static HTML** mode uses `reqwest` + `scraper`
  - **Headless render** mode uses installed Chrome or Edge to capture JavaScript-rendered pages
- **Intelligence** — signal cluster graph and regional activity map
- **Config** — project settings, render mode, dark/light theme, compact/cozy density, and persisted UI preferences

## Tech Stack

| Frontend | Backend |
| :--- | :--- |
| React 19, TypeScript, Vite, Blueprint-inspired CSS design system | Tauri 2 (Rust), `reqwest` (rustls), `scraper`, `serde` |

## Getting Started

**Prerequisites:** Node.js 18+, Rust and Cargo, and the [Tauri CLI](https://v2.tauri.app/start/) (`npm install -g @tauri-apps/cli`). For JavaScript-rendered page captures, install Google Chrome or Microsoft Edge.

```bash
git clone https://github.com/Ama1rs/Patient_safety_sentinel.git
cd Patient_safety_sentinel
npm install

npm run tauri:dev    # Start the desktop app
npm run tauri:build  # Build for production
```

For web-only UI development: `npm run dev`, `npm run build`, `npm run preview`.

## Project Structure

- `src/` — React UI (`PSSPortal.tsx` is the active portal, with `portal.css` and design tokens)
- `src-tauri/` — Rust backend (`src/main.rs` implements `fetch_page_snapshot`) and Tauri config
- `Design/1`–`Design/4` — design system specs, HTML prototypes, and mockup screenshots

## Status

This is an early-stage research prototype. Live page extraction and metadata parsing are implemented in Rust; dashboard signals, source feeds, and map/graph data are illustrative fixtures for the UI rather than live streaming ingestion or clinical-grade risk scoring.

## Contributing

Issues and pull requests are welcome at [github.com/Ama1rs/Patient_safety_sentinel](https://github.com/Ama1rs/Patient_safety_sentinel).
