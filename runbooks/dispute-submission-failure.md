> FICTIONAL DEMO CONTENT for a Guru interview demo.

# Runbook: Dispute SFTP batch failed

**Alert:** `dispute-submitter batch failed` or `dispute-submitter batch late` in #card-platform-alerts.

## 1. Check how bad it is

- How many disputes are in the failed batch? Run `cardops disputes pending --status=queued`.
- How many are at day 4 or 5 of the 5 business day deadline? Run `cardops disputes pending --deadline-within=1`.

## 2. Common causes

| Symptom | Likely cause | Fix |
|---|---|---|
| `Permission denied (publickey)` | Bramblewood rotated the SFTP host key or our key expired | Get the new host key from the Partner Bank Ops vault entry, update the secret, rerun |
| Batch ran after cutoff | Cutoff time changed (it moved to 3:00 PM ET on 2026-10-14) | Check `cutoff_et` in config, rerun before the next cutoff |
| File rejected: schema error | Reason code not in the bank's list | Fix the reason code mapping, rerun |

## 3. Rerun

`cardops disputes submit --rerun --batch-id=<id>`

## 4. If you can't fix it before the cutoff

- Disputes at day 5: Disputes Ops submits them one by one in the bank's secure portal.
- Post in #disputes-team so Disputes Ops knows.
- Tell Partner Bank Ops if more than 50 disputes will be late.
