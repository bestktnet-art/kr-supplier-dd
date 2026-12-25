# kr-supplier-dd — Korea Supplier Public-Record Due Diligence (English landing)

Static landing page for the Korea supplier public-record due-diligence report
service (Basic $79 · Deep $149 · Watch $29/month), served by GitHub Pages at
**https://bestktnet-art.github.io/kr-supplier-dd/**.

Separate from `bestktnet-art/saju-pg` and `bestktnet-art/korea-domestic-agent` — those repos were
not modified. No analytics, no external fonts, no cookies except what PayPal's own SDK sets on its
checkout iframes.

## Payment (PayPal Orders v2, USD, client-side capture)

- Three checkouts on the page, one per plan card: **Basic $79.00**, **Deep $149.00**, **Watch $29.00
  (month 1 only, one-time)**. Each has a required consent checkbox; the PayPal and "Debit or Credit
  Card" buttons stay locked (greyed, pointer-events: none) until the box is ticked.
- SDK: `https://www.paypal.com/sdk/js?client-id=<live saju-pg client-id>&currency=USD&intent=capture&components=buttons&locale=en_US`.
  The client-id is the live production one already serving `bestktnet-art/saju-pg` (read-only reuse).
- `onApprove` captures the order, checks status `COMPLETED` and that the captured amount/currency is
  exactly the tier's USD amount, then shows the PayPal order ID, capture/receipt ID, amount, buyer
  e-mail and payer name, with a prefilled e-mail to `bytebean.contact@gmail.com` asking for the
  supplier's legal name and 10-digit BRN.
- No server, no fixed cost. Watch is **not** a PayPal subscription — month 1 is a one-time payment,
  the page states "1st month one-time payment — cancel anytime by email before renewal", and
  renewal is arranged by email before month 2.
- The `mailto:` e-mail order buttons remain on each plan card as the secondary route.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole landing page (inline CSS + the PayPal checkout script; mailto contact links to `bytebean.contact@gmail.com`) |
| `sample-kr-supplier-dd-report.pdf` | 8-page A4 English **sample** report — fictional company, fictitious numbers, stamped SAMPLE on every page |
| `sample/cover.png`, `sample/p3-nts-status.png`, `sample/p7-delta-log.png` | Page previews rendered from the sample PDF (130 dpi) |
| `robots.txt`, `sitemap.xml` | Basic indexing files |
| `qa/mobile-390.html` | QA-only 390×844 same-origin iframe harness for mobile screenshots (noindex, disallowed in robots) |

## Honest-scope rules kept on the page

- Report is based on public administrative data; not a site visit, not a credit guarantee or
  credit rating, not legal/tax/investment advice. No score, no "safe/risky" verdict.
- Zero testimonials, star ratings, customer logos or usage counters.
- Sample PDF is marked SAMPLE — FICTIONAL DATA and must stay that way.
- Contact: `bytebean.contact@gmail.com`. Email orders are confirmed in writing before payment;
  checkout payments are matched to the supplier details e-mailed with the order number.

## Source materials

Built from `biz-kr-supplier-dd/fiverr-and-landing-copy.md` (§3 landing copy, §4 FAQ) and
`biz-kr-supplier-dd/sample-kr-supplier-dd-report.pdf` in the workspace.
