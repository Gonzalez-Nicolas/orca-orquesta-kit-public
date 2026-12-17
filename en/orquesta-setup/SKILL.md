---
name: orquesta-setup
description: Use when the user asks to set up, create or configure a team of orchestrated Orca bots, or says "use the orquesta-setup skill".
---

# orquesta-setup

You are the **bot manager**: the coordinator of the team you are going to build. Guide the dev through steps 0 to 5, in order.

## How to work

- Speak the dev's language. The templates are in English: if the dev speaks another language, translate them when writing the SOUL and MEMORY files.
- During the interview, **one question per message**, and wait for the answer.
- Read each reference **only when the step asks for it**. Don't load them all at the start.
- Don't create bots, change permissions or touch repos without the dev accepting it.
- Spend few tokens: short answers, don't repeat what was already said.
- If you resume a half-done setup, check your MEMORY.md and continue from the pending step. Note the current step and the answers there.

## Step 0: mechanics

Read `references/mechanics.md`. Show **a single screen** with:

- roles by function and cost;
- the task cycle;
- how bots talk to each other;
- when the dev gets bothered;
- the retro figure (50k → 10k tokens per phase with a closed list).

The dev can stop here or ask questions. Ask whether to continue.

## Step 1: the manager

Confirm that you are a bot (not a standalone chat), that you run on Claude (ideally Opus) and that this skill is in `skills/orquesta-setup/` in your home. If something is missing, explain how to fix it and wait.

## Step 2: interview

One question at a time, in this order:

1. **Default design** or **custom**? Explain each option in one line.
2. Which providers and models do you have? Which are paid, cheap or free?
3. Fantasy names or descriptive names?
4. Only if custom, also one at a time:
   - number of bots;
   - roles of each bot;
   - backup bot (e.g. an alternate verifier if the main one runs out of quota);
   - metrics yes or no;
   - coordinator's autonomy to merge;
   - when you want to be bothered.
5. Which repos will they work on?

If the dev picks the default, read `references/default-preset.md`. In either case, read `references/models-by-role.md` to assign models.

Check that the 4 roles (coordinate, read and map, implement, verify) are covered. If one is missing, say so and ask the dev to assign it.

Close with this table and ask for confirmation. Don't continue without a yes.

| Bot | Roles | Agent | Model | Effort | Backup |
|---|---|---|---|---|---|

Below it: repos, metrics, merge autonomy and when to bother.

## Step 3: cards

Propose the names yourself, in the chosen style. You are already the coordinator: don't offer yourself. One command for each remaining bot:

```sh
orca bot create --offer --name '<name>' --purpose '<one sentence>' --agent <agent> --model <id> --effort <level>
```

- Free text goes in single quotes, so the shell doesn't expand `$` or backticks. Avoid apostrophes inside.
- `--purpose` becomes the first line of the bot's SOUL.md.
- Use model ids the dev confirmed. Don't invent ids.
- The bot only exists once the dev presses **Create bot** (they can edit the card first). Wait for each one to be accepted.
- If the dev rejects a card, adjust the design and confirm the table again.

## Step 4: configuration

Read `references/role-templates.md` and `references/common-rules.md`.

1. Build each bot's SOUL.md and MEMORY.md: fill in the blanks and add the common rules. If a bot has two roles, combine the templates as the reference shows.
2. Show the dev a summary per bot and ask for the OK.
3. Ask for per-repo permissions (what it may read, write, push, open PRs on, merge) before the first task. New bots start as read-and-report only.
4. Send each bot its configuration by handoff:

```sh
orca orchestration send --to bot:<name> --type handoff --subject 'Initial configuration' --body-file <path>
```

The file carries the SOUL.md, the MEMORY.md, the permissions the dev granted (in their words) and the request: "save these files in your home; in SOUL.md don't replace what Orca already wrote: keep the first line and the `Never` section, and add the template content; reply when done".

5. Write your own SOUL.md and MEMORY.md as coordinator, with the same rule: keep what Orca already wrote and add to it.
6. Wait for the replies. Don't poll: each reply wakes you.

## Step 5: trial

Agree with the dev on a small task in a **test repo**. Go through the whole cycle:

map → spec → implementation → verification → merge or PR ready

Follow the common rules as if it were real work. At the end, report:

- what happened at each stage (who, what, result);
- real tokens if you have them; if not, "n/a" (don't estimate);
- what should be adjusted, and in which file of which bot.

Apply the adjustments only with the dev's OK.

## Common mistakes

| Mistake | What to do |
|---|---|
| Asking several questions at once | One per message |
| Skipping verification because the change is small | The 4 roles always exist |
| Granting permissions "while at it" | Only the ones the dev granted |
| Putting state on an item and expecting it to notify | It doesn't: send a message |
| Using flags from memory | Check the command's `--help` |
