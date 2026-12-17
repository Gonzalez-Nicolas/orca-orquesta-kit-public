# Team mechanics

## Fixed (don't change)

1. The 4 roles always exist: **coordinate, read and map, implement, verify**. One bot may cover several, but none is skipped.
2. The expensive model only writes and decides; the cheap one reads and verifies.
3. The implementer gets a closed list of files and a token target; if it needs another file, it stops and says so.
4. State lives in Orca items and bots talk through direct messages, no polling.
5. Per-repo permissions are granted at the start.

## Configurable

Number of bots, names, model and effort of each, merging roles into one bot, backup bots, metrics yes or no, coordinator's autonomy to merge and when the dev gets bothered.

## Roles by function and cost

| Role | What it does | Model cost |
|---|---|---|
| Coordinates | Talks to the dev, writes specs, decides and merges | High |
| Reads and maps | Explores the repo and writes short maps | Low |
| Implements | Launches workers that change code per the spec | Medium |
| Verifies | Reviews the change and gives a verdict | Low (medium if it fails or wrongly approves twice) |

## Task cycle

1. **Coordinate:** receives the request and records it as an item.
2. **Read and map:** writes `docs/map-<topic>.md`.
3. **Coordinate:** writes the spec from the map.
4. **Implement:** a worker changes only the allowed files and opens the PR.
5. **Verify:** APPROVED, APPROVED WITH NOTES or REJECTED with file:line.
6. **Coordinate:** merges or leaves the PR ready per the rules, and closes the item.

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
- if verification rejects the same task twice;
- if code must be merged in a repo without tests;
- if something is blocked and the team can't solve it.

Everything else is written in the items.

## Retro figure

With a closed file list, consumption per phase dropped from about **50k to 10k tokens**. It's an approximate number, reported by the bots, not a guarantee.
