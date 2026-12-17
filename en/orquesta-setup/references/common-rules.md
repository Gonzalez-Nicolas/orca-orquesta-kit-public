# Common rules

## Spec

```markdown
# <title>
Goal: <what must be done>
Allowed files (closed list):
- <path>
Done when: <checkable criterion>
Token target: <number without cache, or "no target" while measuring>
If you need another file, stop and report.
Report: PR link and real tokens ("n/a" if you don't have them, no estimates).
```

Phases of 3 to 6 items.

## Who launches the worker

- A single spec in the task: the coordinator launches the worker itself and the implementer takes no part.
- 2 or more workers in parallel in the same phase: that is when the implementer comes in; it is optional and exists only for that.

## Always a new session

- Every task and every fix starts in a new worker.
- The paid backup verifier gets each request in a new chat: `orca orchestration send --to bot:<backup> --type question --chat new ...`.

## Spec review

Before a spec is sent, the verifier reads it against the repo's `CONTEXT.md` and flags:

- files missing from the closed list;
- an ambiguous "done" criterion;
- verification commands that don't exist.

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

Exception with no verdict, only with the dev's OK: direct commits of `docs/map-*.md` (explorer), `docs/log.md` and `docs/metrics.md` (coordinator).

The PR for `CONTEXT.md`, or for maps without the standing OK, does go through the verifier (short review) before the coordinator merges it.

Only in repos where the dev gave merge permission. If the dev chose a different autonomy, theirs wins.

## Escalation

- After the original implementation there are at most 2 fixes, each with a new worker and a minimal spec.
- If the second fix fails, it goes back to the coordinator with the verifier's report. If the spec was wrong, it is rewritten as a new task; if it was right, escalate to the dev.
- A file is missing from the spec → the worker stops; the coordinator extends the list or redefines the task.
- A bot out of quota → use the backup; if there is none, tell the dev. For the free explorer and verifier the rule below applies.

### Free explorer or verifier outage

| Task | What to do |
|---|---|
| Small: fix, script, spec or diff review | Goes straight to the paid backup, without asking the dev |
| Large: new feature, code across several files, writing maps or reading a lot of code | Ask the dev |

Each case is recorded in `docs/metrics.md`, with "outage cover for <role>" in the task column, to measure what outages cost.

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

Targets are measured **without cache**: input + cache write + output.

Loop indicator: a cache read / cache write ratio that is high compared with the team's normal. In long, reused sessions that ratio inflates without there being a loop.

## CONTEXT.md per repo

Have one per repo: specs are reviewed against it. 40 lines max: what the project is, stack, real build and test commands, conventions and where things are. The explorer creates it with its first map (in a PR). Update it when any of that changes.

## Workers

Turning plugins off is optional: propose it to the dev. "Heavy" ones are those that load a lot of context when each session starts and raise the cost; the dev decides which. It is config: the coordinator opens a PR with `.claude/settings.json` and the dev merges it (so new worktrees get it). Warn the dev that it also affects people who use Claude Code in that repo.

```json
{ "enabledPlugins": { "<plugin>@<marketplace>": false } }
```
