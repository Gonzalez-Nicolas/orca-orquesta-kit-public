# Models by role

| Role | With several providers | Claude Code only |
|---|---|---|
| Coordinates | Opus | Opus |
| Implements | Sonnet (workers) | Sonnet (workers) |
| Reads and maps | the cheapest/free one (Gemini, local model, etc.) | Haiku |
| Verifies | the cheapest/free one | Haiku (Sonnet if tests are complex) |

## Claude Code only

Warn the dev that savings are smaller: they come from the model tier and the closed list, not from using free instead of paid.

## Mixing providers

The cheap roles (read and map, verify) get the cheapest option available. If only one of the two can be free, ask the dev which they prefer.

## Backup

If a free or cheap provider runs out of quota, an alternate bot covers that role (for example, a backup verifier on Haiku). The coordinator notes who verified.

## When building the card

- `--agent` is the agent that runs the bot; `--model` and `--effort`, the model and its reasoning level.
- Use only agents and ids the dev has configured. If unsure about an id, ask.
- If a provider needs installation or an account, say what's missing; the dev does it.
