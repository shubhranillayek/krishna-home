# Krishna Home — Billing

Billing software made specially for Krishna Home. Single-file web app
(`index.html`), no server needed — open it in any browser.

## Features

- New Bill with plus/minus quantity buttons and auto totals
- GST 5% (CGST 2.5% + SGST 2.5%), discount %
- Printable receipt (80mm thermal-printer friendly), reprint from history
- Inventory: add / edit / delete items yourself (name, price, stock).
  Stock left blank = not tracked; tracked stock decreases on billing,
  with an over-stock warning before exceeding it
- Customers with previous purchase history
- Sales totals (today, overall, last 7 days)
- Bill history with void (cancel) and stock restore
- Backup export / import (JSON) from the Business tab

## Starting inventory (first run only)

| Item | Price |
|---|---|
| Water | ₹20 |
| Room | ₹1600 |
| Cold Drink | ₹20 |
| Extra Cheese | ₹50 (placeholder — change it in the Inventory tab) |

These are added once, on first run. After that, every edit, price change
or deletion you make is kept exactly as you left it.

## Data

All data stays in the browser (localStorage) on the device where it is
used. Export a backup regularly from the Business tab so a cleared
browser cannot wipe the bills.
