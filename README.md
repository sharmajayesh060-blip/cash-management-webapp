# CMS Info Systems — Cash Management Operations App (CashOps)

An interactive, browser-based cash management command center modeled on **CMS Info Systems Limited's** core cash logistics and banking services workflows in India.

## Features

- **Overview Dashboard**: Live KPI tracking for regional vault custody, ATM network health, Retail Cash Management (RCM / CashX) volume, and active Cash-in-Transit (CIT) van loads, paired with Chart.js visualizations and a live timestamped audit trail.
- **ATM Cash Management**: Searchable terminal inventory with Critical / Low Cash / Healthy thresholds, cassette-swap & HAWKAI Vision AI status, new terminal registration, and dual-custodian One-Time Combination (OTC) lock replenishment.
- **Retail Cash Management (RCM & CashX)**: End-to-end pickup workflow (`Scheduled` → `Picked Up` → `Settled`) supporting CashX Same-Day and T+1 settlements across fuel stations, supermarkets, QSRs, hospitals, NBFCs, and e-commerce hubs.
- **Cash-in-Transit (CIT) Fleet Routes**: Armored van route progress tracking, 2-man custodian logs, stop check-ins, and new route dispatch.
- **Vault & EOD Reconciliation**: Denomination-wise vault inventory (`₹500`, `₹200`, `₹100`, `₹50`), End-of-Day physical-vs-system variance calculator, and JSON/CSV export.

## Quick Start (Run Locally)

No build tools or backend required — open `index.html` directly in any modern browser, or serve it locally:

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```

## Push to GitHub

1. Create a new empty repository on [GitHub](https://github.com/new) named `cms-cash-management-app`.
2. Unzip this project folder, open a terminal inside it, and run:

```bash
git init
git add .
git commit -m "Initial commit: CMS Info Systems Cash Management App"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/cms-cash-management-app.git
git push -u origin main
```

3. *(Optional)* Enable **GitHub Pages** under **Settings → Pages → Branch: `main` / `/ (root)`** to host the live app directly from your repository.

## Tech Stack

- HTML5 + Tailwind CSS (v3.4.17)
- Vanilla JavaScript (ES6+, `localStorage` persistence)
- Chart.js (v4.4.1) & Lucide Icons (v0.460.0)

## Disclaimer

This is an independent educational/portfolio project modeled on publicly available CMS Info Systems operational workflows and FY26 annual report scale benchmarks. Regional hub records are sample demo data.
