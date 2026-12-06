> FICTIONAL DEMO CONTENT. Halyard Financial and its partner banks are fictional companies made up for a Guru interview demo. This repository stands in for Halyard's GitHub Enterprise (code and docs) and Jira (Issues).

# halyard-card-ops

Services and jobs that support Halyard card operations: dispute intake, dispute submission to Bramblewood National Bank, and the KYC exceptions tracker.

## What lives here

| Path | What it is |
|---|---|
| `config/dispute_rules.yaml` | Dispute windows and deadlines used by the dispute intake service |
| `docs/adr/` | Architecture decision records |
| `runbooks/` | On-call runbooks |
| `ENGINEERING_STANDARDS.md` | Coding and review standards for this repo |
| GitHub Issues | Work tracking. Label `kyc-exception` is the KYC Exceptions tracker. Label `disputes` is dispute operations work. |

## Key services

- **dispute-intake**: takes dispute reports from the support console and checks them against `dispute_rules.yaml`.
- **dispute-submitter**: nightly SFTP batch that sends complete disputes to Bramblewood National Bank.
- **kyc-exception-bot**: restricts accounts automatically when a KYC exception expires.

## Owners

Card Platform team (#card-platform). On-call rotation is in PagerDuty schedule "card-ops-primary".
