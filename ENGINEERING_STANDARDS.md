> FICTIONAL DEMO CONTENT for a Guru interview demo.

# Engineering Standards: halyard-card-ops

1. **Policy values live in config, not code.** Deadlines, windows and limits that come from a policy document go in `config/` with a comment that links the policy and its effective date.
2. **Every policy change needs an ADR.** If a policy change alters system behavior, write an ADR in `docs/adr/` and link the policy version.
3. **Two reviewers** for any change under `config/`, one of them from Disputes Ops or Compliance Ops.
4. **No customer data in logs.** Log account IDs and dispute IDs only. Never log card numbers, SSNs or bank account numbers.
5. **US-only infrastructure.** All services run in US regions. Do not add a dependency that sends data outside the US.
6. **Runbooks for every scheduled job.** A job without a runbook in `runbooks/` cannot go to production.
