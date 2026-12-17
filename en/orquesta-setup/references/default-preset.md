# Default design

To try the proposal without deciding anything else. Models come from `models-by-role.md`.

## Team

4 bots, one per role: coordinator (the manager), explorer, implementer and verifier. The implementer launches workers.

## Way of working

| Topic | Value |
|---|---|
| Phase size | 3 to 6 items |
| Maps | `docs/map-<topic>.md`, 60 lines max, dated |
| Specs | goal, allowed files, token target and "if you need another file, stop and report" |
| Verdict | APPROVED / APPROVED WITH NOTES / REJECTED with file:line |
| Escalation | two rejections of the same task → to the dev |
| Merge docs/config | with APPROVED |
| Merge code | with APPROVED + build + tests |
| Repo without tests | ask the dev |
| Context | one `CONTEXT.md` per repo, 40 lines max; the reader creates it with its first map |
| Records | per-project log and `docs/metrics.md` on |
| Workers | Sonnet; turning heavy plugins off is optional |

The coordinator does the merge, and only in repos where the dev gave that permission.

## Token target

The coordinator sets it in each spec, based on task size:

| Task | Target |
|---|---|
| Small and bounded | up to 15k |
| Medium | over 15k, up to 40k |

"Read and understand" goes to the reader first; it doesn't count toward the implementer's target. If a task needs more than 40k, split it.

## Still asked anyway

Providers and models, naming style, repos and permissions. The merge and metrics values are shown in the summary table and the dev can change them there.
