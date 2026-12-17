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

Exception with no verdict, only with the dev's OK: direct commits of `docs/map-*.md` (reader), `docs/log.md` and `docs/metrics.md` (coordinator).

The PR for `CONTEXT.md`, or for maps without the standing OK, does go through the verifier (short review) before the coordinator merges it.

Only in repos where the dev gave merge permission. If the dev chose a different autonomy, theirs wins.

## Escalation

- Two rejections of the same task → escalate to the dev, with both verdicts.
- A file is missing from the spec → the implementer stops; the coordinator extends the list or redefines the task.
- A bot out of quota → use the backup; if there is none, tell the dev.

## Items and messages

State lives in items (`orca bot item add`, `comment`, `done`; see each one's `--help`). For another bot to act, send it a `question` or `handoff`: a state doesn't wake it.

## Per-project log

One `docs/log.md` file per project, one line per closed task: date, task, who implemented, verdict, PR. The coordinator writes it in a docs commit when each phase or standalone task closes, the setup trial (step 5) included.

## Metrics (if on)

`docs/metrics.md`, one row per task and bot:

| date | project | task | bot | model | input | cache write | cache read | output | target | met |
|---|---|---|---|---|---|---|---|---|---|---|

Every bot reports its tokens in every reply, coordinator included; the coordinator writes the rows (one per task and bot) in the same docs commit as the log.

How to get them: Claude Code stores the `usage` field in `~/.claude/projects/<folder>/*.jsonl`: `input_tokens` (input), `cache_creation_input_tokens` (cache write), `cache_read_input_tokens` (cache read) and `output_tokens` (output). Add up those of the task, counting each message id only once (it can repeat across lines). Other agents use their own statistics, and if they have none, "n/a".

Real numbers only, no estimates. Unknown values are "n/a". A script to measure them is optional, for when you have one.

## CONTEXT.md per repo

40 lines max: what the project is, how to run and test it, main structure and conventions. The reader creates it with its first map (in a PR). Update it when any of that changes.

## Workers

Turning plugins off is optional: propose it to the dev. "Heavy" ones are those that load a lot of context when each session starts and raise the cost; the dev decides which. It is config: the coordinator opens a PR with `.claude/settings.json` and the dev merges it (so new worktrees get it). Warn the dev that it also affects people who use Claude Code in that repo.

```json
{ "enabledPlugins": { "<plugin>@<marketplace>": false } }
```
