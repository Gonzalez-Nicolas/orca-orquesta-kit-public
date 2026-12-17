# Common rules

## Spec

```markdown
# <title>
Goal: <what must be done>
Allowed files (closed list):
- <path>
Done when: <checkable criterion>
Token target: <number>
If you need another file, stop and report.
Report: PR link and real tokens ("n/a" if you don't have them, no estimates).
```

Phases of 3 to 6 items.

## Verdict

One of three phrases on the first line:

- `APPROVED`
- `APPROVED WITH NOTES` (can be merged; the notes are recorded)
- `REJECTED` (each problem as `file:line — problem`)

## Merge

| Case | Condition |
|---|---|
| Docs or config | APPROVED |
| Code | APPROVED + build + tests |
| Repo without tests | ask the dev |

Only in repos where the dev gave merge permission. If the dev chose a different autonomy, theirs wins.

## Escalation

- Two rejections of the same task → escalate to the dev, with both verdicts.
- A file is missing from the spec → the implementer stops; the coordinator extends the list or redefines the task.
- A bot out of quota → use the backup; if there is none, tell the dev.

## Items and messages

State lives in items (`orca bot item add`, `comment`, `done`; see each one's `--help`). For another bot to act, send it a `question` or `handoff`: a state doesn't wake it.

## Per-project log

One `docs/log.md` file per project, one line per closed task: date, task, who implemented, verdict, PR.

## Metrics (if on)

`docs/metrics.md`, one row per task and bot:

| date | project | task | bot | model | input | cache write | cache read | output | target | met |
|---|---|---|---|---|---|---|---|---|---|---|

Real numbers only. Unknown values are "n/a". A script to measure them is optional, for when you have one.

## CONTEXT.md per repo

40 lines max: what the project is, how to run and test it, main structure and conventions. Update it when any of that changes.

## Workers

With heavy plugins off: they load context in every session and raise the cost.
