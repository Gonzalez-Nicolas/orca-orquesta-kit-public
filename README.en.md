# orca-orquesta-kit

A kit to build, in Orca, a team of bots that works orchestrated. You give the kit to a Claude bot, and that bot interviews you, proposes the other bots, configures them and runs a trial task. It adapts to your models, your quotas and your preferences.

It also helps to understand the system even if you don't install it.

_Versión en español: [README.md](README.md)_

## The mechanics in brief

- **Coordinate**, **read and map**, **implement** (workers) and **verify**. One bot may cover more than one; the implementer is optional, only for phases with parallel workers.
- The expensive model only writes and decides; the cheap one reads and verifies.
- Each worker gets a closed list of files and a token target.
- State lives in Orca items and bots talk through direct messages.
- Per-repo permissions are granted at the start.

More detail in [mechanics.md](en/orquesta-setup/references/mechanics.md).

## Orchestrator or one agent with subagents?

The alternative to this team is a single session of an agent that launches its own subagents (for example, Claude Code). For most one-off tasks, start there: orchestrating adds a fixed cost, because each bot and each worker starts its own session, reads its context and exchanges messages.

| Situation | One agent with subagents | Orchestrator |
|---|---|---|
| Size | Small or one-off task: a fix, a text, a script | Multi-phase project with many similar tasks |
| Duration | Everything fits in one session | Takes days and the state has to live outside the chat |
| Models | A single provider or a single quota | Free or cheap models are available to read and verify |
| Clarity | You're still exploring what you want | Tasks can be written as closed specs |
| Review | You can review every change yourself | You want a different bot from the one that wrote it to verify |

- If writing and checking the spec costs more than making the change, don't orchestrate.
- If the explorer and the verifier are paid models too, much of the saving disappears. The same happens if the free ones run out of quota.
- You can combine them: orchestrate the project and make minimal changes in a single session.
- These are usage recommendations, not the result of a measured comparison. To decide with data, do the same task both ways and add up the tokens of every session, including coordinator and verifier. You can record them in [metrics.md](docs/metrics.md).

In one test with the same task, a team with one coordinator and a free verifier spent 182,573 paid tokens and took 23 minutes. Another, with two coordinators and a paid verifier, spent 437,104 and took 43. Writing the code cost almost the same in both: the difference was in coordinating and verifying. The more expensive team delivered a slightly better final version, after one round of fixes. It is a single task and both sides were teams, so it doesn't tell whether to orchestrate or use a single model. It does suggest using few coordinators and a free verifier when possible.

## Install in 2 steps

Requirements: Orca installed, Claude Code available and knowing how to create a bot. The kit doesn't install Orca or providers, and doesn't connect GitHub or Slack for you.

1. Create a manager bot by hand with the Claude agent (ideally Opus). It will be your coordinator.
2. Copy the `en/orquesta-setup/` folder to `<bot home>/skills/orquesta-setup/` and ask it: **"use the orquesta-setup skill"**.

Nothing is created and no permissions change without your acceptance.

## Contents

| File | What it's for |
|---|---|
| [SKILL.md](en/orquesta-setup/SKILL.md) | Guided walkthrough and interview |
| [mechanics.md](en/orquesta-setup/references/mechanics.md) | How the team works |
| [role-templates.md](en/orquesta-setup/references/role-templates.md) | SOUL.md and MEMORY.md per role |
| [default-preset.md](en/orquesta-setup/references/default-preset.md) | Ready-to-try design |
| [models-by-role.md](en/orquesta-setup/references/models-by-role.md) | Which model to put in each role |
| [common-rules.md](en/orquesta-setup/references/common-rules.md) | Spec, verdict, merge, escalation, logs |
| [equipo-referencia.md](ejemplos/equipo-referencia.md) | Example of a built team (in Spanish) |
| [metrics.md](docs/metrics.md) | Tokens measured while building the kit (in Spanish) |

## Terms of use

- The kit is offered under the [MIT License](LICENSE), "as is", with no warranty and no committed support.
- Bots run commands and, if you allow it, write, push and merge in your repos. You are responsible for the permissions you grant, for reviewing the changes and for keeping backups of your work.
- Your providers' costs, quotas and token usage are on you. The savings figures in this repo are approximate and not guaranteed.
- What the bots read is sent to the model providers you configure. Don't use the kit with personal data, secrets or third-party code without authorization, and check each provider's terms (free plans may use your data for training).
- Independent project, not affiliated with or endorsed by Orca, Anthropic, Google or other providers. Their names and trademarks belong to their owners.

To report security problems: [SECURITY.md](SECURITY.md).
