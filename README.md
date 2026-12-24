# ShopPilot - shop management system with data analytics

Point of sale, inventory, purchasing, customers & loyalty, expenses, a tamper-evident audit trail, ML insights and a
profit-and-loss dashboard. Django + PostgreSQL (SQLite fallback). Runs in VS Code on Windows, macOS and Linux.

> **Honest status:** 19 automated tests pass on SQLite and PostgreSQL 16, the demo data loads (≈1,300 sales over 90 days),
> and the POS, insights and analytics pages were checked in a browser. Not verified: Windows specifically, barcode-scanner
> hardware (scanners that type + Enter into the box work in principle), receipt printers (it uses the browser's Print), and
> any real card/mobile-money integration - payments are only *recorded* by method.

## Run it in VS Code
1. Install Python 3.10+ and PostgreSQL (or `docker compose up -d db`). Open this folder in VS Code.
2. `python -m venv .venv`, activate it (`.venv\Scripts\activate` on Windows), `pip install -r requirements.txt`.
3. `python scripts/setup_local.py --seed` - creates `.env` (fresh secret key), the database, migrations and demo data.
   Edit `.env` first if your PostgreSQL password is not `postgres`; leave `POSTGRES_DB=` blank to use SQLite.
4. Press **F5** (Django: run server) or `python manage.py runserver` → http://127.0.0.1:8000

Demo logins (password `Demo@12345`): **owner**, **manager**, and cashiers **tendai**, **rudo**, **farai**.
Tests: `pytest` · Verify the audit trail: `python manage.py verify_ledger`.

## Roles
| Role | Can do |
|---|---|
| Cashier | POS, own sales/receipts, open/close own shift, look up products (no cost or margin shown), customers. Discounts capped at 10% |
| Manager | Everything a cashier can, plus voids, any discount, products & prices, stock-takes, write-offs, suppliers, purchase orders, expenses, insights, analytics, audit trail |
| Owner | Same as manager, plus user accounts in Django admin. Staff cannot sign themselves up |

## What is in it
- **Point of sale:** scan/type SKU or barcode, basket, discount %, customer lookup by phone, loyalty redemption, cash change, card/mobile recorded, printable receipt, void with reason. "Often bought together" suggestions come from market-basket analysis of past sales.
- **Inventory:** products with SKU/barcode, cost, price, tax rate, reorder level; a stock card for every movement; stock can never go negative (checked under a row lock); stock-takes and write-offs; suppliers.
- **Purchasing:** purchase orders (pre-filled from the demand forecast), receive into stock with automatic weighted-average cost.
- **Customers & loyalty:** 1 point per unit spent, 100 points = 1.00 off; voids reverse points.
- **Finance:** expenses by type; shift cash-up with variance.
- **Audit trail (blockchain-style):** sales, voids, price changes, stock adjustments, write-offs, purchase receipts, expenses and cash-ups are sealed in an append-only SHA-256 hash chain with Merkle roots. Editing history is detected by `verify_ledger` (a test edits a row to prove it). It is a *permissioned ledger kept by the shop*: it gives tamper-**evidence**, not prevention - someone with database admin rights could rebuild the whole chain unless you also keep the head hash elsewhere (the page suggests noting it weekly). Customer names and phone numbers are never written to it.
- **Machine learning / analytics:** weekday-adjusted exponential-smoothing demand forecast with reorder quantities and one-click purchase orders; dead-stock and shrinkage reports; sale alerts (below-cost, big discount, unusually large total); cashier comparison on void rate and discounts against peers (advice, not proof); RFM customer segments (Champions, Loyal, At risk, Lost…); profit & loss with period comparison, ABC/Pareto, margins by product and category, busiest hours, payment mix, stock valuation and turnover; sales CSV export (spreadsheet-formula safe).

## Limits (be aware)
- Prices are **tax-exclusive**; tax is added per product rate. Check this suits your local tax rules (and ask an accountant) before relying on the figures. One currency per install (`SHOP_CURRENCY*` in `.env`).
- Single branch, single till per cashier. No multi-location stock, no returns of individual lines (void the whole sale and re-ring), no supplier payments/ledgers.
- ML needs history: with under ~2 weeks of sales, forecasts fall back to simple averages. "Big data" here means analytics are SQL aggregations over indexed tables; it is not load-tested beyond the demo data.
- For production: set `DJANGO_DEBUG=False`, a real secret key, HTTPS, backups, and run behind a proper web server.

## Layout
`inventory` products/stock · `purchasing` · `sales` POS, shifts · `customers` · `finance` · `ledger` audit chain · `intelligence` forecasting, alerts, RFM · `analytics` dashboard & CSV · `accounts` roles · `scripts/setup_local.py`.
