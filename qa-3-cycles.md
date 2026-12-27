# QA Log: Amazon FBA Reimbursement CSV Auditor (opp-021)

Mapline Ops · 3 continuous-improvement cycles · Dec 24, 2026 (MST)
Tool: `tech/web-tools/fba-reimbursement-auditor/index.html` · Pro Pack: `products/fba-reimbursement-pro-pack/mapline-ops-fba-reimbursement-pro-pack-v1.0.zip`
Test harness: headless Chrome via Playwright (`tech/web-tools/fba-reimbursement-auditor-qa/`), axe-core for accessibility, openpyxl + LibreOffice for workbook formulas.

Sample seller baseline (fictional "Northline Goods", 8 SKUs, 5 reports), audit date 2026-12-24, default windows (warehouse 60, return wait 45, return close 120, inbound 270):
**estimated recoverable $182.50**, 24 open units across 12 open rows. Warehouse 10 units / $92.65 (5 rows); customer returns 4 units / $20.40 (3 rows); inbound 10 units / $69.45 (4 rows). Review-only: 1 waiting return, 3 window-closed, 4 reconciled, 2 reversals ($11.35, excluded from the total).
The Python batch CLI gives $182.50, and the open-row export from the web tool is identical to the CLI output. The workbook Summary (LibreOffice recalculation, cached D9) also shows $182.50. 0 formula errors.

## Cycle 1: Auditor / math, parsing, and accessibility perspective

| # | Finding | Fix | Verified |
|---|---|---|---|
| 1.1 | Build assembly left a literal `<\/script>` closing tag, so the app script never ran and the sample did not load. | Corrected the closing tag in `index.html` and `script.html`. | `window.__fbaAudit` defined; sample loads on page load. |
| 1.2 | Damaged-only ledger rows explained themselves as "0 units misplaced/lost and 2 units damaged". | Build the explanation from the non-zero parts only ("2 units damaged"). | Sample damaged rows read naturally. |
| 1.3 | At 320 px the page was 59 px wider than the viewport because of the report-slot Remove buttons. | `flex-wrap` on `.slot-actions`, `max-width:100%` on selects. | No horizontal overflow at 320, 390, 820, 1180, 1366 px. |
| 1.4 | Reference IDs (order, shipment, transaction) broke mid-string and the "Open units" header wrapped awkwardly. | `nobr` spans for references; header set to "Open<br>units"; headers allowed to wrap between words. | `c1-desktop-table.png`. |
| 1.5 | Discrepancy math: warehouse = unreconciled (or lost/damaged minus found) minus warehouse reimbursements net of reversals; without unreconciled, $174.10. Without a Reimbursements report, $193.30 with a mapper note. Without a cost file, past reimbursement per-unit medians are used ($137.50). Returns only: $0.00 with "4 units missing a cost". | No change needed. | `edges.py`. |
| 1.6 | 45-day window boundary: return age 44 and 45 days → waiting (review-only); 46 → open. 120-day close: 0 days left → open; −1 → closed. Return wait set to 60 gives $176.30. | No change needed. UI notes that some current guidance uses a 60-day wait. | Boundary test in the harness. |
| 1.7 | XSS / formula injection: sample contains `<img src=x onerror=alert(1)>` and a `=HYPERLINK(...)` reference. | Rendering uses textContent / DOM APIs only; CSV exports prefix `= + - @` cells with an apostrophe and add a UTF-8 BOM. | No dialogs, no injected elements; `=cmd|calc` exports as `'=cmd|calc`. |
| 1.8 | axe-core WCAG 2.0/2.1 A + AA and best practices at 1366 px and 390 px; keyboard tab order. | No violations. Focus rings visible, including the file-input label; Enter and Space activate buttons. | `axe_run.py`, `kbd.py`. |

## Cycle 2: Buyer / UX and consistency perspective

| # | Finding | Fix | Verified |
|---|---|---|---|
| 2.1 | Seller Central case text for warehouse and inbound rows had no blank line before the closing "Could you…" request, which read as one block when pasted. | Added paragraph breaks. | Case preview screenshots. |
| 2.2 | Choosing the Reversals filter with "Show review-only" off showed "No discrepancies match", which looked like there were no reversals. | Show a hint to turn on "Show review-only"; later limited to review rows that also match the current search. | Filter/search combinations. |
| 2.3 | File names in the report slots broke mid-token on narrow screens ("detail.c / sv"). | `<wbr>` after `_`, `-`, and `.`; `overflow-wrap: break-word`. | `c2-slots-320.png`. |
| 2.4 | CSV edge cases: semicolon delimiter with BOM and a preamble above the header, tab-delimited, all give $182.50. Empty, header-only, unrecognized, and .xlsx files give clear messages. | No change needed. | `edges.py`. |
| 2.5 | Invalid window value (blank, negative, non-numeric). | Sets `aria-invalid` and falls back to the default with a note. | Control test. |
| 2.6 | Pro card copy vs pack contents. | Copy describes the workbook + CSV tabs, 6 Seller Central templates (5 case-opening + escalation follow-up) plus the Claim Window Tracker CSV, Python batch matcher with sample CSVs, and Quick-Start Guide, matching the zip. | Compared with the zip listing (33 files). |
| 2.7 | Accessibility re-run: axe-core at 1366 px and 390 px. | 0 violations. | `axe_run.py`. |

## Cycle 3: Regression, parity, and release perspective

| # | Finding | Fix | Verified |
|---|---|---|---|
| 3.1 | Final regression of the sample baseline after all fixes. | No change needed. | $182.50, 12 open rows, same breakdown as Cycles 1 and 2. |
| 3.2 | Parity: web open-row export vs Python CLI output vs workbook Summary. | No change needed. | All three give $182.50; web export identical to CLI. |
| 3.3 | Layout at 1366, 1180, 820, 390, 320 px. | No change needed. | 0 horizontal overflow; `c3-*.png`. |
| 3.4 | axe-core WCAG 2.1 AA at 1366 px and 390 px. | No change needed. | 0 violations. |
| 3.5 | Footer: cookieless Cloudflare Web Analytics + Google Fonts disclosure, Amazon / Seller Central non-affiliation notice, informational-tool disclaimer, Mapline Ops hub link. | No change needed. | Text present. |
| 3.6 | Network on load. | No change needed. | Only `fonts.googleapis.com` and `fonts.gstatic.com`; no report data leaves the browser. |
| 3.7 | Pro checkout link. | Wired to the live Whop checkout `https://whop.com/checkout/ch_e1zl0FwAMfbG7y0/` ($29). | HTTP 200; rendered checkout shows "FBA Reimbursement Recovery Pro Pack" and "$29.00 / One-time payment" (`whop-checkout.png`). |
| 3.8 | Pro Pack zip (33 files, 193,965 bytes). | No change needed. | Extracted and verified: xlsx opens with formulas, CSVs parse, HTML complete, text reads, CLI prints $182.50. |

## Release

- 3 cycles complete. Open issues: none known.
- Proposed Cloudflare Pages project: `maplineops-fba-auditor` (`https://maplineops-fba-auditor.pages.dev/`). Deploy bundle: `tech/web-tools/fba-reimbursement-auditor-deploy.zip`.
- Public repo: `https://github.com/bkeiffer/fba-reimbursement-auditor` (MIT).
