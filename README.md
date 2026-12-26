# Home-Energy-Analyzer

A single-file web app that estimates home appliance energy consumption and cost, with what-if savings and solar simulators, an actual-vs-estimated meter comparison, and PDF/CSV reports. Built in English, Arabic (RTL) and Russian as a student electrical-engineering portfolio project.

## Live Demo / رابط المشاركة المباشر

**[Open Home Energy & Cost Analyzer](https://ahmedkawara207-hue.github.io/Home-Energy-Analyzer/)**

```
https://ahmedkawara207-hue.github.io/Home-Energy-Analyzer/
```

## Features

- **Dashboard & KPIs:** Daily, monthly (30 days), and annual energy consumption, cost estimates, top consumer share, and theoretical CO₂ carbon footprint.
- **One-Click Home Presets:** Student Dorm, Small Apartment, and Family Home.
- **Appliance Analyzer:** Add, edit, and delete appliances with power rating (W), daily hours, quantity, estimated duty cycle (%), and active months/year.
- **Interactive Simulators:**
  - *What-If Savings Simulator:* Test changing daily hours for any appliance without modifying saved data.
  - *Solar PV Simulator:* Estimate theoretical daily/monthly generation, coverage %, remaining grid reliance, and offset.
- **Analysis & History:** Compare estimated vs. actual meter readings, compare two appliances side by side, log monthly history trends, and record daily cumulative meter readings.
- **Multilingual UI:** English (`EN`), Arabic RTL (`AR`), and Russian (`RU`).
- **Currencies & VAT:** USD, SAR, CNY, RUB, EUR, with optional 15% VAT toggle.
- **Reports & Local Persistence:** Data saved automatically in `localStorage`; export UTF-8 CSV spreadsheets or print-ready PDF reports.

## Local Usage

Simply open `index.html` in any modern web browser. An internet connection is required to load styling (Tailwind CSS), charts (Chart.js), icons (Lucide), and Google Fonts.

## Scientific Note

Calculations are theoretical estimates based on nameplate rated power, user-entered operating hours, and estimated duty cycles — not direct physical measurements.

## License

See [LICENSE](LICENSE).
