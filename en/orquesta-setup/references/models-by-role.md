# Models by role

| Role | With several providers | Claude Code only |
|---|---|---|
| Coordinates | Opus | Opus |
| Implements | Sonnet (bot and workers) | Sonnet (bot and workers) |
| Reads and maps | the cheapest/free one (Gemini, local model, etc.) | Haiku |
| Verifies | the cheapest/free one | Haiku |

The verifier moves to a higher model (Sonnet) if it fails or wrongly approves twice.

## Effort by role

| Role | Effort |
|---|---|
| Coordinates | high |
| Implements (bot and workers) | medium |
| Reads and maps | low |
| Verifies | medium |

On Claude the values are `low`, `medium`, `high`, `xhigh` and `max`. Other agents may use others: confirm on the card.

Not every model supports effort (for example, Haiku before 5.5); if it doesn't, omit it.

## Claude Code only

Warn the dev that savings are smaller: they come from the model tier and the closed list, not from using free instead of paid.

## Mixing providers

The cheap roles (read and map, verify) get the cheapest option available. If only one of the two can be free, ask the dev which they prefer.

## Backup

If a free or cheap provider runs out of quota, an alternate bot covers that role (for example, a backup verifier on Haiku). The coordinator notes who verified.

## When building the card

- `--agent` is the agent that runs the bot; `--model` and `--effort`, the model and its reasoning level.
- `--effort` requires `--model`: with no confirmed id omit both (on the card and in `worker-start`) and effort stays "agent default"; with an id, pass both if the model supports effort.
- Use only agents and ids the dev has configured. Confirm each id with the dev or let them pick it on the card, and note the one chosen.
- If a provider needs installation or an account, say what's missing; the dev does it.
