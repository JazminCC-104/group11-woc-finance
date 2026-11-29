# Prompt Log — AI-Assisted Financial Dashboard Prototype (Lab 7)

**Tool:** ChatGPT, one conversation, three drafts
**Output:** `index_v1.html` → `index_v2.html` → `index_v3.html`
**Supports:** the executive decision dashboard in our WOC capital-budgeting recommendation

> TODO before submitting: paste the exact prompts and ChatGPT's replies from the original chat below.
> Replace any prompt text that differs from what was actually sent. Delete this note when done.

---

## Prompt 1: Draft 1 (current process)

**Prompt:**
> Create a simple website for Wasatch Outfitters Collective (WOC), a fictional outdoor retail and rental company with 3 stores (Downtown SLC, Sandy, Park City). Draft 1 should explain WOC's CURRENT capital purchase process: store managers request equipment (e-bikes, premium skis, rental upgrades) based on gut feel, numbers live in 3 separate store spreadsheets, Finance merges them by hand, executives approve without a standard ROI, and nobody tracks whether assets paid back. Include who is involved (Finance Director, Store Managers, Executives, Operations Managers). Save it as index_v1.html.

**ChatGPT response:**
> [paste response]

**Result:** Baseline page documenting the current workflow, stakeholders, and process challenges. No tools yet.

---

## Prompt 2: Draft 2 (request form + asset comparison)

**Prompt:**
> Draft 2: add two improvements and save as index_v2.html. 1) A capital request form: asset name, store, purchase cost, expected annual revenue, annual maintenance cost. Require valid positive numbers and calculate ROI % = (Revenue - Maintenance - Cost) / Cost x 100 and payback period in months. 2) An asset comparison table with sample data for about 8 assets across the 3 stores, sortable by ROI, with negative-ROI assets highlighted red. New requests should appear in the table.

**ChatGPT response:**
> [paste response]

**Result:** Validated request form that calculates first-year ROI and payback. Sortable comparison table with money-losing assets flagged red.

---

## Prompt 3: Draft 3 (approval checklist + dashboard)

**Prompt:**
> Draft 3: add two more improvements and save as index_v3.html. 1) An approval checklist: ROI calculated, Finance Director reviewed, and executive sign-off required if cost is over $2,500. The Approve button stays disabled until all required checks are done. 2) A dashboard chart comparing average ROI by store and by asset type. Keep the WOC intro and process description in every version and link all three versions together.

**ChatGPT response:**
> [paste response]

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

- Form rejects blank and non-positive values; valid request adds a row with ROI and payback
- Table sorts by ROI; negative-ROI rows highlighted
- Approve button stays disabled until all required checks are complete; status updates to Approved
- Charts render and update when a request is added
- Layout fits a 390px mobile screen; no console errors

## Limitations

Sample data only. Requests and approvals reset on page refresh. No login, so the approval checklist is simulated. ROI shown is first-year ROI after maintenance, not a full multi-year return.
