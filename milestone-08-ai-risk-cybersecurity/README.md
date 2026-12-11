# Milestone 08 — AI Risk, Return, Cybersecurity, and Privacy

## Purpose
This milestone documents the risks, controls, and human-review requirements for using AI and CRM tools to support ROI tracking and asset-purchase decisions at Wasatch Outfitters Collective (WOC).

## AI Use Case and Business Value
The AI solution generates monthly ROI summaries for each WOC location and flags underperforming equipment.

This saves reporting time and helps identify unprofitable equipment before WOC makes additional investments.

## Testing Results
The AI prototype classified:

- Credit notes with 87% confidence
- Supplier invoices with 88% confidence

These results show that AI can support financial operations, but human verification is still required before managers act on the results.

## Risk and Human Oversight
Potential AI failures include:

- Misinterpreting financial data
- Overlooking maintenance expenses
- Making recommendations using incomplete information

Finance staff must verify the underlying data and ROI calculations before acting on AI-generated recommendations. AI cannot independently approve purchases.

Flagged assets and purchases over $2,500 require Finance Director review and executive approval.

## Cybersecurity and Privacy Risks

| Risk | Likelihood | Impact | Recommended Control |
| --- | --- | --- | --- |
| Unauthorized financial access could expose sensitive WOC information across locations. | Medium | High | Multi-factor authentication (MFA), encryption, and role-based access |
| Inaccurate financial data could create incorrect ROI calculations. | High | Medium | Input validation and monthly reviews |
| Cloud outages or data loss could prevent managers from accessing important information. | Low | High | Automated backups and recovery testing |

## Screenshot Artifacts
This folder includes screenshots showing:

1. AI/CRM risk and return controls
2. Cybersecurity and privacy risk controls
