# Fintrust Power Backup Sizer

An offline progressive web app that sizes diesel–battery hybrid backup systems and simulates the savings against a site's current diesel-only practice.

**Live:** https://ekusesolar-cyber.github.io/fintrust-sizer/

## What it does

1. **Load audit** — critical vs non-critical loads, daily kWh and coincident peak.
2. **Grid & outages** — published shedding windows plus measured unexpected hours.
3. **Sizing** — usable and nameplate battery, inverter, charger, genset rating, recharge time, with design warnings (genset under-loading, autonomy shortfall, lead-acid cycling).
4. **Simulation** — 8,760 hourly steps across five scenarios: grid-only, diesel-only, battery-only, hybrid, hybrid + PV.
5. **Financials** — CAPEX, OPEX with battery replacement reserve, payback, NPV, cost of backup energy, CO₂, and sensitivity analysis.
6. **Client proposal** — A4 print/PDF one-pager.

Available in **English and French**. Project data stays on the device; projects save as JSON and can be shared.

## Install

Open the live link in Chrome on Android and choose **Install app** (or **Add to Home screen**). It then runs full-screen and offline. On iPhone use Safari → Share → Add to Home Screen.

## Notes

- The app opens with a 60-room hotel demo case. Replace it with real site-survey data before quoting a client.
- Equipment prices are 2026 Douala placeholders; refresh them from supplier quotes.
- This is a pre-feasibility tool, not a substitute for a measured site survey.

## Source

Single-file application; no build step, no dependencies, no external requests.

```
index.html            the app
manifest.webmanifest  PWA metadata
sw.js                 offline cache
icons/                app icons
```
