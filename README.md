# FarmMargin — Maize Gross Margin Calculator

FarmMargin is a maize enterprise budgeting tool built for farmers and agricultural advisers in Malawi. It helps users organise production costs, estimate revenue, compare yield scenarios, and understand the expected gross margin of a maize enterprise.

**Live application:** https://farmmargin.vercel.app  
**Developed by:** [iNest Agro](https://inestaro.vercel.app) — *Smarter Farming. Better Decisions.*

All monetary values are handled in Malawi Kwacha (MWK).

## What it does

FarmMargin follows a practical budgeting workflow:

1. **Dashboard** — overview of the current budget and its completion status.
2. **Farm Setup** — enter the enterprise, season, farm area, expected yields, selling price, and transport arrangement.
3. **Production Costs** — record variable costs across eleven standard categories.
4. **Results** — review calculated costs and main and alternative yield scenarios.
5. **Reports** — review a detailed budget report and print it or save it as a PDF through the browser.

### Cost categories

- Seed
- Fertiliser and lime
- Herbicides
- Insecticides
- Growth regulators
- Labour
- Tractor hire and land preparation
- Harvesting
- Transport
- Irrigation
- Other variable costs

Users can add multiple cost items within a category. Incomplete items are flagged and excluded from calculated totals rather than being silently treated as complete costs.

## Calculations and planning outputs

The calculation engine converts supported area, yield, rate, and price units to standard units before calculating results.

For each available yield scenario, FarmMargin calculates:

- Expected production per hectare and for the whole farm
- Expected gross income
- Total variable costs
- Gross margin (gross income minus total variable costs)
- Variable cost per kilogram and break-even selling prices
- Return per MWK of variable costs

The alternative-yield scenario can be evaluated independently when its own yield and selling price inputs are available. Where transport is required, the transport cost is linked to the scenario's expected yield.

These are planning estimates based on user-entered assumptions, not yield forecasts or market-price recommendations.

## Important calculation behaviour

The application preserves several deliberate rules from the source budgeting workbook while making data entry clearer:

- Numeric inputs start blank; sample or historical figures are not prefilled.
- The user must explicitly select farm-gate sale or transport-required sale. Farm-gate sale excludes transport costs.
- When transport is required, a valid transport price is needed before the transport cost can be included.
- Older saved budgets without a transport selection remain unresolved until the user makes a selection.
- The alternative scenario is available as soon as its alternative yield and selling price are entered; a main yield is not required to display it.
- User-added cost items are not limited to a fixed number of rows.

## Technology

- React 18
- TypeScript
- Vite
- Vitest
- CSS
- Browser local storage for budget persistence
- Browser print workflow for printing or saving reports as PDF

The calculation engine is separated from the React interface and includes unit conversion, validation, and gross-margin calculation modules.

## Run locally

### Requirements

- Node.js (a current LTS release is recommended)
- npm

### Installation

```bash
git clone https://github.com/wmlauzi/inest-maize-gross-margin-calculator--1-.git
cd inest-maize-gross-margin-calculator--1-
npm install
npm run dev
```

Vite will print the local development URL in the terminal (normally http://localhost:5173).

### Available scripts

```bash
npm run dev        # Start the development server
npm test           # Run the Vitest test suite
npm run typecheck  # Check TypeScript types
npm run build      # Type-check and create a production build
npm run preview    # Preview the production build locally
```

The production build is generated in the `dist/` directory and can be deployed to a static hosting provider such as Vercel.

## Data and privacy

FarmMargin does not require an account or a remote database. Budget data is stored in the browser's local storage on the device being used. It is not automatically synchronised between browsers or devices. Clearing the browser's site data can remove locally saved budgets, so users should keep any separate records they need.

## Project structure

```text
src/
  calculations/  Gross-margin engine, conversions, validation and tests
  components/    Shared interface components
  data/          Cost categories and supported units
  lib/           Formatting and utility functions
  pages/         Dashboard, setup, costs, results and reports
  state/         Application state and persistence
  types/         TypeScript data models
```

## Links

- [Open FarmMargin](https://farmmargin.vercel.app)
- [iNest Agro](https://inestaro.vercel.app)
- [Developer portfolio](https://wanangwamlauzi.vercel.app)
- [GitHub repository](https://github.com/wmlauzi/inest-maize-gross-margin-calculator--1-)

---

FarmMargin is an independent agritech tool developed and operated under **iNest Agro**. It is not a product of iNest Systems.
