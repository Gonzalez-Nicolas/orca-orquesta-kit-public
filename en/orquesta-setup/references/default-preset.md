# Default design

To try the proposal without deciding anything else. Models come from `models-by-role.md`.

## Team

3 bots: coordinator (the manager), explorer and verifier. The implementer is optional, only for phases with parallel workers; with a single spec the coordinator launches the worker. If the explorer or the verifier are free, a paid backup is advisable.

## Way of working

| Topic | Value |
|---|---|
| Phase size | 3 to 6 items |
| Maps | `docs/map-<topic>.md`, 60 lines max, dated |
| Specs | goal, allowed files, token target and "if you need another file, stop and report" |
| Verdict | APPROVED / APPROVED WITH NOTES / REJECTED with file:line |
| Sessions | every task and every fix in a new worker |
| Spec review | the verifier reads it against `CONTEXT.md` before it is sent |
| Escalation | at most 2 fixes; if the second fails, spec wrong → new task, spec right → to the dev |
| Merge docs/config | with APPROVED |
| Merge code | with APPROVED + build + tests |
| Repo without tests | ask the dev |
| Context | one `CONTEXT.md` per repo, 40 lines max; the explorer creates it with its first map |
| Records | per-project log and `docs/metrics.md` on |
| Workers | Sonnet; turning heavy plugins off is optional |

The coordinator does the merge, and only in repos where the dev gave that permission.

## Token target

The coordinator sets it in each spec, **without cache** (input + cache write + output):

- One target per task type, taken from your team's real median in `docs/metrics.md`, not from a general multiplier.
- Plus a fixed floor per session start: what it costs to get going, even if the task is tiny.
- With no median of your own, the first 3 to 5 tasks are measured with no target, to get one.

Loop indicator: a cache read / cache write ratio that is high compared with the team's normal. In long, reused sessions that ratio inflates without there being a loop.

"Read and understand" goes to the explorer first; it doesn't count toward the worker's target.

## Still asked anyway

Providers and models, naming style, repos and permissions. The merge and metrics values are shown in the summary table and the dev can change them there.
