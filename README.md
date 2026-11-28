# Daily Invoice Log — Make scenario blueprint

AIDO · Lesson 5 homework. A Make (make.com) automation, designed with Claude, that scans Gmail for invoices every morning and logs each one as a row in a Google Sheet.

## Flow

```
Gmail (Search emails) → Make AI Toolkit (Extract) → [Filter: only real invoices] → Google Sheets (Add a row)
```

| # | Component | What it does |
|---|---|---|
| 1 | **Gmail – Search emails** | Emails from the last 24 hours with invoice keywords in English and Hebrew (`invoice`, `receipt`, `חשבונית`, `קבלה`) |
| 2 | **Make AI Toolkit – Extract information** | Extracts vendor, date, amount and currency, and decides whether it is really an invoice |
| 3 | **Filter – "Only real invoices"** | Drops newsletters, shipping updates and look-alikes |
| 4 | **Google Sheets – Add a row** | One row per invoice in the **Invoices** sheet |

**Schedule:** daily at 08:00, Asia/Jerusalem.
**Cost:** about 210 credits a month (free plan = 1,000).

## Sheet columns (`Invoices`)

`Vendor | Invoice date | Amount | Currency | Email subject | From | Received | Gmail link | Needs review | Message ID`

If the amount appears only inside a PDF, the row is written with **Needs review = TRUE** and a Gmail link for manual checking.

## How to import

1. In Make: **Scenarios → Create a new scenario → ⋯ → Import Blueprint** → choose `daily-invoice-log.blueprint.json`.
2. Open modules 1 and 3 and pick your own **Gmail** (read-only) and **Google Sheets** connections.
3. In module 3, choose your spreadsheet and the `Invoices` sheet.
4. Click **Run once** to test, then set the schedule to daily 08:00 and switch the scenario **ON**.

## Security

The blueprint contains **no passwords, tokens or API keys**. Connections are left empty (`__IMTCONN__: null`) and are authorized inside Make by each user. Keys never go into a repo; they belong in `.env` or GitHub Secrets.
