# Invoice + Order Automation

Interactive demo of the order-to-invoice workflow companies use to stop manual invoicing.

**Live demo:** https://issamzedka.github.io/invoice-order-automation/

## What it does

1. **Order received** — customer, contact, city, items (name / qty / unit price), VAT %, delivery fee, notes.
2. **Invoice generated** — automatic invoice number (`INV-YYYY-NNNN`), subtotal, VAT, delivery and total due, in MAD / AED / USD / EUR.
3. **Email / WhatsApp message** — ready-to-send customer message with the full breakdown.
4. **Sheets row logged** — one CSV row per order for an Orders spreadsheet (date, invoice, customer, items, totals, status).

## Actions

- **Print / PDF** — clean print layout with only the invoice.
- **Download CSV** — invoice line items + totals as a spreadsheet file.
- **Copy invoice / Copy output** — paste into email, WhatsApp or Sheets.

## Why it matters

Manual invoicing is slow and error-prone. This workflow turns every order into a correct VAT invoice, a customer message and a logged spreadsheet row in one click — the same pattern I set up for Shopify stores and small businesses with AI automation tools (n8n / Make / Zapier + Sheets + WhatsApp/email).

## Tech

Single-file HTML/CSS/JavaScript, no dependencies, responsive dark-green design, works offline after load.

Built by **Issam** — Shopify, e-commerce & AI automation specialist.
Portfolio: https://issamzedka.github.io/issam-services/ · Fiverr: https://www.fiverr.com/issam_zedka
