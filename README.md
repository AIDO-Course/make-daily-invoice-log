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

---

# Bonus: Kivo shipments → Airtable

File: `kivo-shipments-to-airtable.blueprint.json`

Keeps the [Kivo Inventory & Logistics Dashboard](https://aido-course.github.io/kivo-inventory-dashboard/) up to date. When a carrier or warehouse reports a shipment status change, Make writes it into the Airtable `Shipments` table that the dashboard reads.

```
Custom Webhook → Clean at the door → [Filter: valid update] → Airtable (Upsert by Shipment ID)
```

| # | Component | What it does |
|---|---|---|
| 1 | **Custom Webhook** | Receives `shipment_id`, `status`, `eta`, `delivered_at`, `warehouse` |
| 2 | **Set variables (clean)** | Trims spaces, normalizes case, formats dates as YYYY-MM-DD |
| 3 | **Filter – "Valid update"** | Requires a shipment ID and a status of `in transit`, `delivered` or `late` |
| 4 | **Airtable – Upsert record** | Updates the row with the same Shipment ID, or creates it if new |

**Lesson 5 rules:** instant (no empty polling), idempotent (upsert by key, so the same update twice still leaves one row), cleaned once at the door, Airtable is the single source of truth, safe to retry. The Airtable token stays in Make's connection, scoped to the Kivo base only.

**Import:** Make → Create scenario → ⋯ → Import Blueprint → pick your webhook and Airtable connection → choose the Kivo base.

---

# Bonus 2: Imported automation (built by someone else)

File: `imported/send-gmail-from-new-sheets-row.blueprint.json`

**Source:** Make's official Templates gallery — template **"Send a Gmail email from a new Google Sheets row"**, built by the Make team. Imported with **Use template**, connected to my own accounts, run, then exported.

```
Google Sheets (Watch New Rows) → Gmail (Send an email)
```

| # | Module | What it does |
|---|---|---|
| 1 | **Google Sheets – Watch New Rows** | Reads each new row of the `Data` sheet (columns: Email, Subject, Message) |
| 2 | **Gmail – Send an email** | Sends an email: To = column A, Subject = column B, Content (HTML) = column C |

**What I set up:** my own Google Sheets connection, my own Gmail connection (personal @gmail.com accounts need a custom Google OAuth client for Gmail's restricted scope), my test spreadsheet, and the column mapping.

**Test run:** one row — a Kivo shipment notification ("Your order KV-10482 has shipped") — produced one correctly formatted email in the inbox. The message uses HTML `<br>` tags so line breaks survive. The scenario was switched off after the test.

**Security:** the blueprint holds only Make connection IDs and the spreadsheet ID — no passwords, tokens, client secrets or API keys. The Google OAuth client secret lives only inside Make's connection.
