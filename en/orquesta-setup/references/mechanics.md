# Team mechanics

## Fixed (don't change)

1. **Coordinate, read and map, implement and verify** all have to happen; no step is skipped and one bot may cover several. Workers implement: the implementer bot is optional, only for phases with parallel workers.
2. The expensive model only writes and decides; the cheap one reads and verifies.
3. Whoever implements gets a closed list of files and a token target; if it needs another file, it stops and says so.
4. State lives in Orca items and bots talk through direct messages, no polling.
5. Per-repo permissions are granted at the start.

## Configurable

Number of bots, names, model and effort of each, merging roles into one bot, backup bots, metrics yes or no, coordinator's autonomy to merge and when the dev gets bothered.

## Roles by function and cost

| Role | What it does | Model cost |
|---|---|---|
| Coordinates | Talks to the dev, writes specs, decides and merges | High |
| Reads and maps | Explores the repo and writes short maps | Low |
| Implements | Workers that change code per the spec. The implementer bot (optional) launches them when there are 2+ in parallel | Medium |
| Verifies | Reviews the change and gives a verdict | Low (medium if it fails or wrongly approves twice) |

## Task cycle

1. **Coordinate:** receives the request and records it as an item.
2. **Read and map:** writes `docs/map-<topic>.md`.
3. **Coordinate:** writes the spec from the map.
4. **Verify:** reviews the spec against `CONTEXT.md` before it is sent.
5. **Implement:** if the task is a single spec, the coordinator launches the worker; if there are 2 or more in parallel in the phase, the implementer does. Each worker changes only the allowed files and opens the PR.
6. **Verify:** APPROVED, APPROVED WITH NOTES or REJECTED with file:line. At most 2 fixes, each with a new worker.
7. **Coordinate:** merges or leaves the PR ready per the rules, and closes the item.

Every task and every fix starts in a new worker.

## How they talk

- Through Orca direct messages:

```sh
orca orchestration send --to bot:<name> --type handoff --subject '<subject>' --body '<text>'
orca orchestration send --to bot:<name> --type question --subject '<subject>' --body '<question>'
orca orchestration reply --id <msg> --body '<answer>'
```

- `handoff`: the other bot takes ownership. `question`: it answers you.
- The answer wakes whoever asked. No need to check in a loop.
- Changing an item's state or sending a `status` **wakes nobody**.
- Free text goes in single quotes. For long texts or texts with apostrophes, use `--body-file <path>` instead of `--body`.

## When the dev gets bothered

By default:

- to accept bots and grant permissions;
- on a product decision or a hard-to-undo action;
- if the second fix fails and the spec was right;
- if code must be merged in a repo without tests;
- if something is blocked and the team can't solve it.

Everything else is written in the items.

## Scheduled runs without a model

Instead of the coordinator's look-around (turn it off with `orca bot look-around set --bot <coordinator> --off`), a shell script runs on a schedule and wakes the coordinator only if there is something new. It spends no tokens when there is nothing. The kit describes the script; it doesn't ship it.

**What it checks**

| Source | Command | Counts as news |
|---|---|---|
| The coordinator's open items | `orca bot item list --bot <coordinator> --json` and `orca bot item show <n> --json` per item | Events by others (see each event's actor) after the coordinator's last event |
| Open PRs of the repos configured in the script | `gh pr list --json number,headRefOid,author` | A new PR, or one whose head differs from the last one reported |
| Unread handoffs | `orca orchestration inbox --full --json` | Messages of type handoff with `read` at 0 and the coordinator's `to_handle` |

The verifier's verdict goes by message, not as a GitHub review.

**When it reports**

- If there is news, it sends a single handoff with the list; if not, it exits without waking anyone:

```sh
orca orchestration send --to bot:<coordinator> --type handoff --subject '<subject>' --body-file <list>
```

- It reports only news: it saves in a file what it last reported.
- It doesn't report items in Needs you or Waiting.
- It groups Dependabot PRs into one line per repo.

**How to schedule it and turn it off**

1. Before scheduling it, test that `orca orchestration send` works from a scheduled task.
2. Linux or macOS: a line in `crontab -e`, for example `*/30 * * * * <script path>`. To turn it off, delete or comment the line.
3. Windows: a Task Scheduler task that runs the script with a shell (for example, Git's bash). To turn it off, disable or delete the task.

Scheduling it changes the machine and the coordinator's config: do it with the dev's OK.

## Retro figure

With a closed file list, consumption per phase dropped from about **50k to 10k tokens**. It's an approximate number, reported by the bots, not a guarantee.
