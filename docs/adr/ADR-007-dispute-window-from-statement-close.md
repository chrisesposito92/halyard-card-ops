> FICTIONAL DEMO CONTENT for a Guru interview demo.

# ADR-007: Measure the dispute window from statement close, 60 days

- Status: Accepted
- Date: 2025-11-20
- Deciders: Card Platform, Disputes Operations (Renee Alvarez), Compliance Operations
- Related policy: Card Disputes and Chargebacks Policy v3 (effective 2026-03-01)

## Context

Policy v2 (2023) gave customers 90 days from the transaction date. Our updated program agreement with Bramblewood National Bank measures the business card dispute window from the statement closing date, with a 60 day limit. Agents also quoted 120 days, from consumer card network rules, which do not apply to business cards.

## Decision

- `dispute_window.days` = 60, `measured_from` = `statement_close_date`.
- The intake service rejects disputes outside the window with reason `OUT_OF_WINDOW` and shows the agent the courtesy merchant contact flow.
- Goes live with Policy v3 on 2026-03-01.

## Consequences

- Support macros and help content that say 90 days must be updated (tracked in issue "Support macro and help content still say 90 days to dispute").
- Some customers lose time compared with v2 when the statement closes soon after the purchase. Disputes Ops accepted this to match the bank agreement.
