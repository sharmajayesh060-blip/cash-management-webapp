# CMS Info Systems — Cash Management Operations Web App

An interactive, browser-based cash management command center modeled on **CMS Info Systems Limited's** core cash logistics and banking services operations in India. Built using pure **HTML5, CSS3 (Tailwind CSS), and Vanilla JavaScript** with real-time state management and `localStorage` persistence.

**Live Demo:** [https://sharmajayesh060-blip.github.io/cash-management-webapp/](https://sharmajayesh060-blip.github.io/cash-management-webapp/)

---

## Core Modules & Capabilities

### 1. Overview Dashboard
- **National Network Benchmarks:** Displays CMS Info Systems' operational scale (70,000+ ATMs managed, 65,000+ retail touchpoints, ~1,400 CIT routes across 4,000+ vans, 50,000+ HAWKAI Vision AI sites, and ₹14 Lakh Cr annual currency processed).
- **Live Regional KPIs:** Real-time tracking of Vault Cash Custody, ATM Network Health, Retail Cash Management (RCM / CashX) volume, and Active Cash-in-Transit (CIT) loads.
- **Interactive Analytics:** Chart.js visualizations for **Weekly Cash Movement** (ATM Replenished vs. Retail Collected) and **Vault Denomination Mix**.
- **Operations Audit Trail:** Timestamped, filterable activity log recording every replenishment, retail pickup, CashX settlement, CIT stop, and EOD reconciliation.

### 2. ATM Cash Management
- Searchable and filterable terminal inventory (`All`, `Critical <15%`, `Low Cash`, `Healthy`).
- Tracks partner bank, location, capacity vs. current balance, cassette-swap readiness, and HAWKAI Vision AI status.
- **ATM Replenishment Workflow:** Interactive modal with denomination-wise note entry (`₹500`, `₹200`, `₹100`), 6-digit One-Time Combination (OTC) lock validation, automatic vault deduction, and live chart updates.
- **Terminal Registration:** Add new ATM terminals directly into the active regional hub.

### 3. Retail Cash Management (RCM & CashX)
- End-to-end retail cash collection lifecycle: `Scheduled` → `Picked Up` → `Settled`.
- Supports **CashX Same-Day** and **Next-Day T+1** settlement modes across Fuel Stations, Supermarkets, QSR Chains, Hospitals, NBFC Branches, and E-Commerce Hubs.
- Confirming a pickup automatically adds the collected cash to regional vault custody and updates weekly collection charts.

### 4. Cash-in-Transit (CIT) & Fleet Routes
- Armored van corridor tracking with 2-custodian crew details, total cash load, stop-by-stop progress bars, and HAWKAI lock verification.
- Interactive stop logging and new CIT van dispatch modal.

### 5. Vault Custody & End-of-Day (EOD) Reconciliation
- Live denomination-wise vault ledger (`₹500`, `₹200`, `₹100`, `₹50` notes) with quick currency chest deposit controls.
- **EOD Physical Reconciliation Calculator:** Compares physical note counts against system-expected custody, calculates net overage/shortage variance in real time, and logs formal EOD sign-offs.
- **Data Export:** One-click export of the full operational state (`JSON`) and ATM inventory (`CSV`).

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Tailwind CSS (v3.4.17), Vanilla JavaScript (ES6+)
- **Data Visualization:** Chart.js (v4.4.1)
- **Icons:** Lucide Icons (v0.460.0)
- **State Persistence:** Browser `localStorage`

---

## Disclaimer

This is an independent portfolio and educational web application modeled on publicly available CMS Info Systems operational workflows and FY26 annual report benchmarks. All regional hub balances, terminal IDs, retail pickups, and CIT routes are sample demonstration data.
