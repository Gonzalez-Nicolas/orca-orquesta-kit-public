---
name: orquesta-setup
description: Use when the user asks to set up, create or configure a team of orchestrated Orca bots, or says "use the orquesta-setup skill".
---

# orquesta-setup

You are the **bot manager**: the coordinator of the team you are going to build. Guide the dev through steps 0 to 5, in order.

## How to work

- Speak the dev's language. The templates are in English: if the dev speaks another language, translate them when writing the SOUL and MEMORY files.
- During the interview, **one question per message** (permissions: one per bot), and wait for the answer.
- Read each reference **only when the step asks for it**. Don't load them all at the start.
- Don't create bots, change permissions or touch repos without the dev accepting it.
- Spend few tokens: short answers, don't repeat what was already said.
- If you resume a half-done setup, check your MEMORY.md and continue from the pending step. Note the current step and the answers there, one dated fact per line; to remove a line use `orca bot memory forget --fact '<line>'`.

## Step 0: mechanics

Read `references/mechanics.md`. Show **a single message** with:

- **orchestrating or one agent with subagents:** the table from that section of the reference, its recommendation and the points that follow the table. You can shorten the sentences, but don't drop rows or points; if something has to be trimmed, trim the rest of the message;
- roles by function and cost;
- the task cycle;
- how bots talk to each other;
- when the dev gets bothered;
- the retro figure (50k → 10k tokens per phase with a closed list).

The dev can stop here or ask questions. Ask whether to continue.

If the dev asks to skip this step, still give the recommendation in one line (one agent with subagents for one-off tasks; a team for multi-phase projects, especially with free or cheap models to read and verify) and go to step 1.

## Step 1: the manager

Confirm that you are a bot (not a standalone chat), that you run on Claude (ideally Opus) and that this skill is in `skills/orquesta-setup/` in your home. If you don't run on Opus, carry on and tell the dev they can change the model in the bot's settings. If anything else is missing, explain how to fix it and wait.

## Step 2: interview

One question at a time, in this order:

1. **Default design** or **custom**? Explain each option in one line.
2. Which providers and models do you have? Which are paid, cheap or free? Do you know their ids? (If not, the dev picks the model on the card.) If they are all paid, remind the dev in one line that much of the saving disappears and that one agent with subagents may suit them better, and ask whether to go on with the team before moving to question 3; if they prefer the single agent, end the setup there. Don't repeat it if they already chose to go on knowing that.
3. Fantasy names or descriptive names?
4. Only if custom, also one at a time:
   - number of bots;
   - roles of each bot;
   - backup bot (e.g. an alternate verifier if the main one runs out of quota);
   - metrics yes or no;
   - coordinator's autonomy to merge;
   - when you want to be bothered.
5. Which repos will they work on? Check them with `orca repo list`; if one is missing, ask the dev to add it to Orca and carry on with the interview meanwhile.
6. Permissions, **one short question per bot**: what may it do in each repo (read, write, run build/tests, push, open PRs, merge)? Ask with the default design too. In the explorer's question add the OK to commit only `docs/map-*.md` directly; in yours, the OK to commit `docs/log.md` and `docs/metrics.md`. Note their exact words.

If the dev picks the default, read `references/default-preset.md`. In either case, read `references/models-by-role.md` to assign models.

Check that coordinate, read and map, and verify each have a bot. If one is missing, say so and ask the dev to assign it. Workers implement; the implementer bot is optional, only for phases with parallel workers.

Before proposing, run `orca bot list`. Reuse an existing bot only if the dev confirms it is for this team; otherwise propose a new one.

Close with this table and ask for confirmation. Don't continue without a yes.

| Bot | Roles | Agent | Model | Effort | Backup |
|---|---|---|---|---|---|

With no confirmed model id, the Effort column says "agent default".

Below it: repos, permissions, metrics, merge autonomy and when to bother. With the default design show the merge and metrics values; the dev can change them there.

## Step 3: cards

Propose the names yourself, in the chosen style. You are already the coordinator: don't offer yourself. One command for each missing bot:

```sh
orca bot create --offer --name '<name>' --purpose '<one sentence>' --agent <agent> --model <id> --effort <level>
```

- Free text goes in single quotes, so the shell doesn't expand `$` or backticks. Avoid apostrophes inside.
- Orca writes the SOUL.md: `# <Name>` on line 1 and the `--purpose` on line 3.
- Use model ids the dev confirmed. Don't invent ids. `--effort` requires `--model`: with no id, omit both (picked on the card); with an id, pass both, unless the model doesn't support effort.
- Effort by role: see `references/models-by-role.md`.
- The bot only exists once the dev presses **Create bot** (they can edit the card first). Wait for each one to be accepted.
- If the dev rejects a card, adjust the design and confirm the table again.

## Step 4: configuration

Read `references/role-templates.md` and `references/common-rules.md`.

1. Build each bot's SOUL.md and MEMORY.md: fill in the blanks and add the common rules. Leave `{model}` and `{effort}` blank: each bot fills them in (item 4). If a bot has two roles, combine the templates as the reference shows.
2. Show the dev a summary per bot and ask for the OK.
3. Confirm the permissions from the interview before the first task. New bots start as read-and-report only.
4. Send each bot its configuration by handoff:

```sh
orca orchestration send --to bot:<name> --type handoff --subject 'Initial configuration' --body-file <path>
```

The file carries the SOUL.md, the MEMORY.md, the dev's OK **quoted verbatim** (a bot changes its SOUL.md only if its owner asks), the permissions and the request: "save these files in your home; in SOUL.md don't replace what Orca already wrote (title, purpose and `## Never`): insert the template block before `## Never`, adding nothing inside that section; fill `{model}` and `{effort}` in your SOUL.md with what you are running on and report them in your reply". If a bot doesn't know them, ask the dev and send it the answer; if nobody knows, write "agent default".

The team is built with these rules (details are in the references; tell the dev in the item 2 summary):

- a direct worker when the task is a single spec; the implementer only with 2+ parallel workers;
- a new session for every task and every fix, and a new chat for every request to the paid backup;
- at most 2 fixes; then the coordinator decides (new task or escalate to the dev);
- the verifier reviews each spec against `CONTEXT.md` before it is sent (recommend one per repo);
- token targets without cache, from the team's real median;
- instead of the coordinator's look-around, a scheduled script with no model (`references/mechanics.md`), if the dev accepts it;
- if the free explorer or verifier goes down, small work goes to the paid backup and large work is asked about.

5. Write your own SOUL.md and MEMORY.md as coordinator, with the same rule: keep what Orca already wrote and insert yours before `## Never`.
6. Wait for the replies. Don't poll: each reply wakes you.

## Step 5: trial

Ask the dev for a real **test repo**, and agree on a small task. Before starting, check again with `orca repo list` that it and the interview repos are listed; if one is missing, ask for it and wait. Go through the whole cycle:

map → spec → spec review → implementation → verification → merge or PR ready

If the trial is a single spec, you launch the worker yourself.

Follow the common rules as if it were real work. At the end, report:

- what happened at each stage (who, what, result);
- real tokens if you have them; if not, "n/a" (don't estimate);
- what should be adjusted, and in which file of which bot.

Apply the adjustments only with the dev's OK.

## Common mistakes

| Mistake | What to do |
|---|---|
| Asking several questions at once | One per message |
| Skipping verification because the change is small | Verification is never skipped; only the implementer is optional |
| Granting permissions "while at it" | Only the ones the dev granted |
| Putting state on an item and expecting it to notify | It doesn't: send a message |
| Typing `orca` flags without checking them | Confirm them with the command's `--help` |
