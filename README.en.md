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
| [metrics.md](docs/metrics.md) | Template to measure tokens (in Spanish) |
