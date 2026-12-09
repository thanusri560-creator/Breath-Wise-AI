# BreatheWise AI

BreatheWise AI is a web app for checking real-time urban air quality across India and turning AQI readings into practical daily adjustments for commuting, indoor ventilation, and household routines.

I built it around a deterministic air-quality rules engine first so the app works immediately even offline, with optional server-side Gemini AI enhancements when an API key is configured.

**Live Demo:** https://ais-pre-6eou7ndjntal55gq2voeta-554095704087.asia-southeast1.run.app

## What it does

- **All-India live AQI & weather lookup:** Search any Indian city, town, or district using Open-Meteo's geocoding, air-quality, and meteorology APIs (US EPA AQI, PM2.5, PM10, NO2, O3, wind, and hourly trend), with optional WAQI support and a labeled Demo Mode fallback if external feeds are unreachable.
- **Daily & household planning:** Generates morning, afternoon, and evening routine adjustments based on local AQI, commute mode, filtration setup, and family roster.
- **Indoor air guide:** Accounts for cooking fuel, range hoods, window habits, and purifiers, while flagging common misconceptions (such as relying on houseplants for smog or assuming indoor air is always cleaner).
- **What-if impact simulator:** Lets you test AQI spikes, commute swaps, and filtration changes side by side, separating personal exposure impact from community CO2 savings and flagging conflicts before applying changes.

## Tech Stack

- **Frontend:** React 19, TypeScript (`strict: true`), Tailwind CSS, Recharts, Lucide icons, Vite
- **Backend:** Node.js, Express, TypeScript
- **APIs & AI:** Open-Meteo APIs, optional WAQI feed, `@google/genai` (server-side only)
- **Tooling:** ESLint (`typescript-eslint`, `eslint-plugin-react-hooks`), strict `tsc`, custom 44-case test suite

## Project Structure

```text
server.ts          Express entry point (Vite middleware in dev, static dist in production)
server/            API routes, HMAC session auth, rate limiting, Gemini & weather providers
src/
  components/      React views, forms, charts, and accessible UI primitives
  hooks/           Workspace state and on-demand AI enhancement hooks
  services/        EPA AQI math, recommendation engine, impact simulator, input validation
  domain/          Shared TypeScript interfaces and types
  data/            Default presets and demo city fallback datasets
  testing/         Unit, integration, edge-case, and stress tests (44 total)
```

## Running Locally

Requires Node.js 22+.

```bash
git clone <your-repo-url>
cd breathewise-ai
npm install
cp .env.example .env
npm run dev
```

Then open `http://localhost:3000`.

### Environment Variables

See `.env.example` for placeholders. Do not commit `.env`.

- `GEMINI_API_KEY` (optional): Enables live Gemini plan personalization and Q&A chat on the server. Without it, the deterministic engine still handles all views.
- `WAQI_API_TOKEN` (optional): Overrides Open-Meteo with WAQI station readings when provided.
- `APP_URL` (optional): Public URL for deployment (`http://localhost:3000` locally).
- `PORT` (optional): Server port (defaults to `3000`).

## Scripts

```bash
npm run dev     # Run Express + Vite dev server on port 3000
npm run build   # Build production client bundle into dist/
npm start       # Start production server (node server.ts)
npm run lint    # Run TypeScript strict typecheck + ESLint
npm test        # Run all 44 automated tests
```
