# Amazon FBA Reimbursement CSV Auditor

**Live demo: [maplineops-fba-auditor.pages.dev](https://maplineops-fba-auditor.pages.dev)** (proposed Cloudflare Pages project `maplineops-fba-auditor`)

A free, browser-only auditor for Amazon Seller Central report exports. Drop in the Inventory Ledger (detailed view) or Inventory Adjustments report, the FBA Customer Returns report, and the Reimbursements report, plus an inbound shipment report and a SKU sourcing-cost list if you have them. The auditor matches missing units against reimbursements and flags:

- **Warehouse lost & damaged** units (ledger reason codes `M`, `5` misplaced; `6`, `7`, `E`, `H`, `K`, `U` damaged at Amazon) that were not found or reimbursed, with the 60-day claim countdown.
- **Customer returns** refunded more than 45 days ago with no returned inventory and no customer-return reimbursement (configurable wait; 120-day close).
- **Inbound shipment receiving shortages** (shipped minus received, minus inbound reimbursements; about 9 months after delivery).
- **Reimbursement reversals / clawbacks**, listed for review.

It totals an estimated recoverable value at sourcing cost, drafts a Seller Central case for any row, and exports an audit CSV. No sign-up, no SP-API access: the reports are read and audited on your own device and never uploaded.

![FBA Reimbursement Auditor with the sample seller data loaded](docs/desktop.png)

## Features

- **Client-side multi-file upload** with drag and drop. Each file's report type is detected from its header row and can be changed. Handles comma, semicolon, tab, and pipe delimiters, UTF-8 BOM, report preambles above the header row, quoted fields, and CRLF.
- **Flexible column mapper** for every report, matched automatically from common Seller Central header names (including hyphenated `return-date` / `amazon-order-id` style headers).
- **Preloaded sample seller data**: 5 fictional reports for a made-up 8-SKU seller (Northline Goods), also downloadable as CSV. With an audit date of 2026-12-24 the sample shows **$182.50** estimated recoverable (warehouse $92.65, returns $20.40, inbound $69.45).
- **Reconciliation logic**: uses the ledger's Unreconciled Quantity when present (otherwise lost/damaged minus found), subtracts warehouse reimbursements net of reversals, matches customer-return reimbursements by order ID, treats a later reversal as reopening a return, and allocates inbound reimbursements per SKU.
- **Claim windows**: audit date, warehouse window (60), return wait (45), return close (120), and inbound window (270) are editable.
- **Unit costs**: SKU cost file first, then the median per-unit amount from past reimbursements for that SKU, then an optional fallback cost.
- **Seller Central case templates** for warehouse loss/damage, customer return non-receipt, inbound shortage, and reversals, with copy and download.
- **Exports**: audit CSV of open discrepancies, all rows including review-only, and print view. Exports neutralize spreadsheet formula injection.
- **Value and date parsing**: currency symbols, thousands separators, parentheses or trailing minus for negatives, European decimal commas, ISO timestamps, MM/DD/YYYY, and DD/MM/YYYY when unambiguous.

## Screenshots

**Discrepancies table**

![Discrepancies with open units, explanations, estimated values, and claim deadlines](docs/desktop-discrepancies.png)

**Mobile layout (390 px wide)**

<img src="docs/mobile.png" alt="FBA Reimbursement Auditor on a mobile phone" width="320">

## Privacy

Seller Central report files and audit results stay 100% in your browser and are never uploaded. Page views use cookieless Cloudflare Web Analytics and Google Fonts.

## Run locally

```bash
git clone https://github.com/bkeiffer/fba-reimbursement-auditor.git
cd fba-reimbursement-auditor
python3 -m http.server 8000
# open http://localhost:8000 (the sample seller data loads automatically)
```

No dependencies and no build step. The whole app is one `index.html` of plain HTML, CSS, and vanilla JavaScript.

## Project structure

```
.
├── index.html      # The complete app (markup, styles, CSV parser, reconciliation engine, case templates, exports)
├── robots.txt
├── guides/         # Guides hub and 2 SEO guides
├── sitemap.xml
├── docs/           # Screenshots used in this README
├── LICENSE
└── README.md
```

## Deployment

Hosted as a static site. Any static host works the same way.

## More Mapline Ops tools

- [Mapline Ops Hub](https://github.com/bkeiffer/maplineops-hub) ([live](https://maplineops.pages.dev))
- [Parcel Shipping Adjustment & DIM-Weight CSV Auditor](https://github.com/bkeiffer/parcel-dim-auditor) ([live demo](https://maplineops-parcel-auditor.pages.dev))
- [Resale & Exemption Certificate Tracker](https://github.com/bkeiffer/resale-certificate-tracker) ([live demo](https://maplineops-resale-tracker.pages.dev))
- [Packaging EPR & PPWR SKU-Weight Calculator](https://github.com/bkeiffer/packaging-epr-rollup) ([live demo](https://maplineops-epr-rollup.pages.dev))
- [STR Occupancy Tax Reconciler](https://github.com/bkeiffer/str-occupancy-tax-reconciler) ([live demo](https://maplineops-str-tax.pages.dev))

## Disclaimer

Results are estimates to help you review inventory records. This is not legal, tax, accounting, or Amazon policy advice, it does not file claims, and it does not guarantee any reimbursement. Amazon's reimbursement rules, amounts, and claim windows change, so verify every discrepancy in Seller Central before filing.

Mapline Ops is an independent tool and is not affiliated with, endorsed by, or sponsored by Amazon.com, Inc. Amazon, FBA (Fulfillment by Amazon), and Seller Central are trademarks of Amazon.com, Inc. or its affiliates. All trademarks belong to their owners.

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
