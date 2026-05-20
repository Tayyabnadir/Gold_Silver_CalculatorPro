# GoldCalc Pro

A precious metals melt value calculator with live spot prices, portfolio tracking, weight conversion, and price tables — supporting 18+ weight units (with South Asian regional units prioritized) and 60+ currencies.

## Run & Operate

- `pnpm --filter @workspace/goldcalc-pro run dev` — run the frontend (port assigned by workflow)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS v4
- API: Express 5
- State: React hooks + localStorage for portfolio
- DB: PostgreSQL + Drizzle ORM (provisioned separately)
- Build: esbuild (CJS bundle for API)

## Where things live

- `artifacts/goldcalc-pro/src/` — full React frontend
  - `pages/Calculator.tsx` — main melt value calculator
  - `pages/Portfolio.tsx` — portfolio tracker (localStorage)
  - `pages/Converter.tsx` — weight unit converter
  - `pages/PriceTables.tsx` — price tables by karat and weight
  - `pages/HowItWorks.tsx` — educational content
  - `components/LiveTicker.tsx` — scrolling live price ticker
  - `components/Navigation.tsx` — top navigation
  - `hooks/useMetalPrices.ts` — live price fetching (metals.live API + exchange rates)
  - `lib/weightUnits.ts` — 18 weight units with troy oz conversion factors
  - `lib/karats.ts` — karat/purity data for Gold, Silver, Platinum, Palladium
  - `lib/currencies.ts` — 50+ currencies with fallback exchange rates
- `artifacts/api-server/` — Express API server

## Live Data Sources

- Metal spot prices: `https://api.metals.live/v1/spot` (free, no API key, refreshes every 60s)
- Exchange rates: `https://open.er-api.com/v6/latest/USD` (free, no API key)
- Both fall back to hardcoded values if the APIs are unavailable

## Weight Unit Priority

Order in dropdowns: Gram → Tola → Massha → Ratti → Kilogram → Seer → Troy Ounce → Pennyweight → Grain → Ounce → Pound → Tael → Baht → Chi → Don → Mesghal → Misqal

## Architecture decisions

- Frontend-only for all calculations — no server round-trips needed for melt value math
- Portfolio stored in localStorage — no auth/DB needed for the core use case
- Live prices fetched client-side with 60s polling interval
- Fallback prices and exchange rates baked in so the app works even when APIs are down

## Product

GoldCalc Pro lets users calculate the exact intrinsic (melt) value of any gold, silver, platinum, or palladium item using live spot prices. It supports regional weight units common in South Asia and the Middle East (tola, massha, ratti, seer), 60+ currencies, and all common purity grades. Additional tools include a portfolio tracker, weight converter, price tables, and educational content.

## User preferences

- Weight unit priority: gram, tola, massha, ratti, kilogram, seer first (South Asian regional units before Western units)
- Dark theme with gold/amber accent colors matching original GoldCalc Pro design

## Gotchas

- Exchange rate API (open.er-api.com) has a free tier limit — the fallback rates in `currencies.ts` cover all listed currencies
- metals.live API returns prices as an array of single-key objects `[{gold: x}, {silver: x}, ...]`
