> FICTIONAL DEMO CONTENT for a Guru interview demo.

# ADR-012: Submit disputes to Bramblewood by nightly SFTP batch

- Status: Accepted
- Date: 2026-02-03

## Context

Until 2026, Support entered disputes by hand in the bank's web portal. This was slow and caused late submissions.

## Decision

`dispute-submitter` sends all complete disputes in one SFTP batch each business day. The bank sets the cutoff time. Files that arrive after the cutoff are processed the next business day. The cutoff lives in `config/dispute_rules.yaml`.

## Consequences

- If the batch fails, disputes can miss the 5 business day deadline. See `runbooks/dispute-submission-failure.md`.
- The bank's web portal stays available for urgent single cases.
