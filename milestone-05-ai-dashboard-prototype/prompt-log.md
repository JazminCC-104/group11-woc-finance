# Prompt Log — AI-Assisted Financial Dashboard Prototype (Lab 7)

**Tool:** ChatGPT, one conversation, three drafts
**Output:** `index_v1.html` → `index_v2.html` → `index_v3.html`
**Supports:** the executive decision dashboard in our WOC capital-budgeting recommendation

---

## Prompt 1: Draft 1 (current process)

**Prompt:**
> Create a simple website for Wasatch Outfitters Collective (WOC), a fictional outdoor retail and rental company with 3 stores (Downtown SLC, Sandy, Park City). Draft 1 should explain WOC's CURRENT capital purchase process: store managers request equipment (e-bikes, premium skis, rental upgrades) based on gut feel, numbers live in 3 separate store spreadsheets, Finance merges them by hand, executives approve without a standard ROI, and nobody tracks whether assets paid back. Include who is involved (Finance Director, Store Managers, Executives, Operations Managers). Save it as index_v1.html.

**ChatGPT response:**
> *Worked for 26s*
>
> I created Draft 1 of the Wasatch Outfitters Collective (WOC) website and saved it as index_v1.html.
>
> **Draft 1: Current Capital Purchase Process**
>
> What's included:
> - Company overview: WOC's three locations (Downtown SLC, Sandy, and Park City).
> - Capital purchases: E-bikes, premium skis, and rental equipment upgrades.
> - Current workflow: Gut-based requests, three separate spreadsheets, manual financial consolidation, executive approval without standardized ROI, and no post-purchase tracking.
> - Stakeholders: Finance Director, Store Managers, Executives, and Operations Managers.
> - Process challenges: Information silos, manual errors, inefficiency, and lack of financial accountability.
> - Website design: Outdoor-inspired forest green colors, navigation links, responsive formatting, and organized content sections.
>
> I intentionally kept Draft 1 focused on the current, inefficient business process, without introducing improvements, automation, or ROI calculators.
>
> Download the file and double-click it to open the website in your browser.

**Result:** Baseline page documenting the current workflow, stakeholders, and process challenges. No tools yet.

---

## Prompt 2: Draft 2 (request form + asset comparison)

**Prompt:**
> Draft 2: add two improvements and save as index_v2.html. 1) A capital request form: asset name, store, purchase cost, expected annual revenue, annual maintenance cost. Require valid positive numbers and calculate ROI % = (Revenue - Maintenance - Cost) / Cost x 100 and payback period in months. 2) An asset comparison table with sample data for about 8 assets across the 3 stores, sortable by ROI, with negative-ROI assets highlighted red. New requests should appear in the table.

**ChatGPT response:**
> *Worked for 37s*
>
> I've created Draft 2 of the Wasatch Outfitters Collective website, retaining the original design and content from Draft 1 while adding both requested improvements.
>
> **Draft 2: Capital Request & Asset Comparison**
>
> **Improvement 1: Capital request form.** The interactive form includes: asset name; store selection (Downtown SLC, Sandy, or Park City); purchase cost; expected annual revenue; annual maintenance cost; required fields and positive-number validation; automatic ROI and payback period calculations.
>
> - ROI = (Revenue − Maintenance − Cost) ÷ Cost × 100
> - Payback (months) = Cost ÷ (Revenue − Maintenance) × 12
> - Assets with zero or negative annual net revenue display "No payback."
>
> **Improvement 2: Asset comparison table.** The website includes eight fictional sample assets across all three stores:
>
> | Asset | Store | ROI | Payback |
> |---|---|---|---|
> | Premium ski packages | Park City | 52.78% | 7.9 months |
> | Premium boot inventory | Park City | 43.64% | 8.4 months |
> | Rental tuning station | Sandy | 45.83% | 8.2 months |
> | Snowboard rental upgrade | Park City | 35.71% | 8.8 months |
> | E-bike rental fleet | Downtown SLC | 33.33% | 9.0 months |
> | Mountain bike fleet | Sandy | -6.82% | 12.9 months |
> | E-bike charging station | Downtown SLC | -22.22% | 15.4 months |
> | Kayak rental upgrade | Downtown SLC | -103.13% | No payback |
>
> The website also supports sorting by ROI in either direction, highlights negative-ROI rows in red, and automatically adds newly submitted requests to the comparison table.
>
> **Business process improvements:** These additions help WOC standardize financial analysis, reduce manual consolidation, eliminate information silos within the prototype, and support more informed executive purchasing decisions.
>
> Note: The website uses client-side JavaScript. New requests remain in the table until the page is refreshed. Permanent data storage and actual post-purchase performance tracking are not included in this draft. I have not independently browser-tested the interactive features.
>
> Draft 1 remains unchanged.

**Result:** Validated request form that calculates first-year ROI and payback. Sortable comparison table with money-losing assets flagged red.

---

## Prompt 3: Draft 3 (approval checklist + dashboard)

**Prompt:**
> Draft 3: add two more improvements and save as index_v3.html. 1) An approval checklist: ROI calculated, Finance Director reviewed, and executive sign-off required if cost is over $2,500. The Approve button stays disabled until all required checks are done. 2) A dashboard chart comparing average ROI by store and by asset type. Keep the WOC intro and process description in every version and link all three versions together.

**ChatGPT response:**
> *Worked for 56s*
>
> I've created Draft 3 of the Wasatch Outfitters Collective (WOC) website, incorporating all four process improvements. I've also updated Drafts 1 and 2 so that all three versions link to one another.
>
> **WOC Complete Website: all three interconnected HTML drafts**
> - Draft 1: Current Process (original business process)
> - Draft 2: Process Improvements (capital request form and asset comparison)
> - Draft 3: Final Website (approval checklist and ROI dashboard)
>
> **Improvement 3: Approval checklist.** Each capital purchase request has its own approval checklist.
>
> | Approval requirement | When required |
> |---|---|
> | ROI calculated and confirmed | All purchases |
> | Finance Director reviewed | All purchases |
> | Executive sign-off | Purchases over $2,500 |
>
> The Approve button remains disabled until all applicable requirements are completed. Once approved, the asset's status changes from Pending to Approved in the comparison table.
>
> **Improvement 4: ROI dashboard.** The dashboard includes two dynamic bar charts comparing average ROI by store (Downtown SLC, Sandy, and Park City) and average ROI by asset type (E-bikes, winter sports, rental upgrades, and other equipment). Positive returns appear in green, and negative returns appear in red. Both charts automatically update when new capital requests are submitted.
>
> **How to open the website:** Download the complete ZIP file, unzip the folder, double-click index_v1.html, and use the Draft 1, Draft 2, and Draft 3 navigation links to switch between versions. All three versions retain the WOC introduction, original process description, stakeholders, and business challenges.
>
> Implementation notes: I added an asset-type field to support the dashboard and used arithmetic averages for ROI. Requests and approvals are session-based and reset when the page refreshes. Browser security restrictions prevented me from completing live interactive testing, so the functionality still needs to be verified in your browser.

**Result:** Approval is locked until the required reviews are checked. Charts show average ROI by store and asset type (sample data: Downtown SLC −30.7%, Park City +44.0%).

---

## Version comparison

| Version | Weakness addressed | Feature added |
|---|---|---|
| Draft 1 | Baseline | Documents the gut-feel process, 3 separate spreadsheets, no ROI standard |
| Draft 2 #1 | Inconsistent purchase requests | Validated request form with ROI + payback |
| Draft 2 #2 | No cross-store comparison | Sortable asset table, negative ROI in red |
| Draft 3 #1 | Purchases approved without review | Approval checklist; exec sign-off over $2,500 |
| Draft 3 #2 | No portfolio view | Average-ROI dashboard by store and asset type |

## Testing

ChatGPT noted it could not browser-test the interactive features, so our team tested Draft 3 in Chrome and confirmed the results with automated browser tests in Claude. Results:


- Form rejects blank and non-positive values; valid request adds a row with ROI and payback
- Table sorts by ROI; negative-ROI rows highlighted
- Approve button stays disabled until all required checks are complete; status updates to Approved
- Charts render and update when a request is added
- Layout fits a 390px mobile screen; no console errors

## Limitations

Sample data only. Requests and approvals reset on page refresh. No login, so the approval checklist is simulated. ROI shown is first-year ROI after maintenance, not a full multi-year return.
