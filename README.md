# Invoice + Order Automation

![Cover](cover.jpg)

**Live demo:** https://issamzedka.github.io/invoice-order-automation/
**Portfolio:** https://issamzedka.github.io/issam-services/

## Problem

Manual invoicing wastes time and introduces total/tax calculation errors.

## Solution

Generates invoices from order details with automatic totals, ready to send to the customer.

## Features

- Invoice generation from order data
- Automatic subtotal/tax/total calculation
- Customer and item management
- Print/share-ready invoice layout

## How it works

1. Order details entered
2. Invoice calculated and generated
3. Invoice sent to customer

## Tech stack

HTML, CSS, JavaScript (static demo); production: Shopify/WooCommerce + accounting sync

## Repository structure

```text
.
├── index.html          # Live demo (GitHub Pages entry point)
├── docs/
│   ├── architecture.md # System design and data flow
│   └── setup.md        # Local run + production setup
├── .gitignore
└── README.md
```

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Production version

This repository is the interactive demo. The production build connects the
same flow to real systems (store platform, WhatsApp Business API, CRM/Sheets,
n8n workflows) with the client's own credentials — see
[docs/setup.md](docs/setup.md). No real customer data or credentials are
stored in this repository.

## Author

**Issam ZedKa — ZedKa Automation**
AI automation for e-commerce: WhatsApp orders, COD confirmation, automatic
invoices and fast customer replies for Shopify and WordPress/WooCommerce.
