# Exercise: Build a skill from your candidate list

In this exercise the agent drafts a skill from a candidate that the `context-gatherer` listed in exercise 04a, and you turn the draft into a skill worth loading. You cut what the agent would do anyway, and you add the traps that only you know.

## Goal

At the end of this exercise you have a skill of your own that loads for a matching request, stays out of "Add a field to the submit form," and holds up against its own **Verification** table on one run.

## 1. Pick a candidate

In [exercise 04b](04b-check-the-context.md), you wrote down up to 3 skill candidates from the `context-gatherer`. Pick one, and cut it down to one change in one file, such as one method of one service. A skill that small runs in about 5 minutes, and its **Verification** table checks the same way as a big one's.

No pick? Take the default skill: a skill that migrates one `BehaviorSubject` service to signals.

<details>
  <summary>Default skill: the start</summary>

```markdown
<!-- bs-to-signals/SKILL.md -->
---
name: bs-to-signals
description: >-
  Migrates one BehaviorSubject service in libs/core/src/lib/api/ to signals, one method at a time. Use when someone asks to migrate, convert or modernize a BehaviorSubject service to signals. NOT for writing a new service (new services start on signals), and NOT for components or forms.
---

# Migrate a BehaviorSubject service to signals

## Steps
1. Find the target. List the services in `libs/core/src/lib/api/` that hold a `BehaviorSubject`. Pick one subject in one service, then list every file that reads its observable. Ask the person to confirm the subject before you change anything.
```

Keep the run to one method of the service.

</details>

Then write the skill description that you give the agent in step 2. The agent knows the code, but not what you want from the skill, so the description says 3 things:

1. What the skill changes, and where in the code.
2. When it's done, in a way you can check.
3. What it isn't for.

<details>
  <summary>A skill description, for the default skill</summary>

```text
Migrate one method of one BehaviorSubject service in libs/core/src/lib/api/ to signals. Ask me which subject first. Done when the method reads from a signal, every file that used its observable still works, and pnpm build and pnpm test pass. Not for writing a new service, and not for components or forms.
```

</details>

Checkpoint: you have a skill description that names the change and where it happens, when it's done, and what it isn't for.

## 2. Ask the agent for a draft

Writing 7 parts by hand would take most of the exercise. Let the agent create the file and draft it, and spend your time on what it can't know.

> [!WARNING]
> A draft can name a path or a command that looks right and doesn't exist, and it can fill the traps with general advice. The prompt asks the agent to check each path and leave the traps to you, and step 3 checks the result.

In a fresh session, paste this prompt, and replace `SKILL_DESCRIPTION` with your description from step 1. The prompt carries the template, so every attendee's draft has the same 7 parts:

```text
Create a project skill for this task.

SKILL_DESCRIPTION

Save it in this repository, in the folder where you read project skills, and tell me its path.

Follow the structure of this template:

---
name: SKILL_NAME
description: >-
  WHAT_IT_DOES. Use when TRIGGER_PHRASES. NOT for ANTI_TRIGGER.
---

# SKILL_TITLE

**Intent:** WHY_THIS_SKILL_EXISTS
**Required outcome:** THE_OBSERVABLE_STATE_WHEN_IT_FINISHES

## Constraints and known traps
- **CONSTRAINT.** THE_RULE
- **Known trap — TRAP_NAME:** THE_TEMPTING_WRONG_MOVE, WHY_IT_LOOKS_RIGHT, WHAT_TO_DO_INSTEAD

## Steps
EXACT_COMMANDS_PATHS_AND_OUTPUT_FORMAT, AND WHERE_TO_ASK_THE_PERSON

## Verification
| Claim | Proved by | Limits |
| --- | --- | --- |

## Completion
- [ ] OBSERVABLE_CONDITION

Read the repository first, and name only paths and commands you checked. Fill in the description, the intent, the required outcome, the constraints, the steps, the Verification table, and the Completion checklist. Leave 2 known-trap lines with the placeholders TRAP_NAME, THE_TEMPTING_WRONG_MOVE, WHY_IT_LOOKS_RIGHT, and WHAT_TO_DO_INSTEAD: I write those myself. Where the repository doesn't answer a question, ask me instead of guessing.
```

Answer the agent's questions, if it asks any. It can ask which part of the code to target, such as which subject to migrate. Answer it: the skill can ask again at run time.

<details>
  <summary>What each part of the template is for</summary>

- **description:** what the skill does, the words people use to ask for it, and what it isn't for. The agent routes on this.
- **Intent and Required outcome:** the why, and a state you can observe when the skill is done.
- **Constraints and known traps:** rules the skill never breaks, and the wrong moves that look right.
- **Steps:** exact commands and paths, and the points where the skill asks the person.
- **Verification:** one row per claim the skill makes at the end: how you prove it, and where that proof stops being good enough.
- **Completion:** a checklist an observer can tick.

The `context-gatherer` in `.agents/skills/context-gatherer/SKILL.md` is a filled example of the same template.

</details>

The agent can save the skill next to `context-gatherer` in `.agents/skills/`, with a link in `.claude/skills/` for Claude Code. Either layout works, as long as Claude Code finds the skill under `.claude/skills/`.

Checkpoint: the agent names the path of the new `SKILL.md`, inside the repository. The file holds every section of the template, and 2 known-trap lines still carry their placeholders.

## 3. Review the draft, and write the traps

The draft holds what the agent could find in the repository. Your review keeps the lines that change what the agent does, cuts the rest, and adds what only you know. Read the whole file, and do 4 things:

1. Check that the description says what the skill does, uses the words a colleague would ask with, and ends with a `NOT for` clause.
2. Check that each path and command in **Steps** exists. `git ls-files | grep NAME` finds a path, and a command runs.
3. For each line in **Constraints** and **Steps**, ask: would the agent do this without the file? If yes, delete the line.
4. Replace the 2 placeholder trap lines with traps in your own words: a wrong move that looks right in this project, why it looks right, and what to do instead. The agent can't read your traps from the code.

<details>
  <summary>A line to cut and a line to keep, for the default skill</summary>

```md
<!-- bs-to-signals/SKILL.md -->
2. Read the service file before you change it.
```

Cut it: the agent reads a file before it edits it anyway.

```md
<!-- bs-to-signals/SKILL.md -->
1. Find the target. List the services in `libs/core/src/lib/api/` that hold a `BehaviorSubject`. Pick one subject in one service, then list every file that reads its observable. Ask the person to confirm the subject before you change anything.
```

Keep it: without the line, the agent picks a subject and starts.

</details>

New to Angular? You don't have to find the traps yourself. The blocks below hold traps for 3 likely candidates. Pick the block for yours, choose 2 traps that fit your skill, and write them in your own words. Each trap names the wrong move, why it looks right, and what to do instead.

<details>
  <summary>Traps for the default skill: a BehaviorSubject service to signals</summary>

```md
<!-- bs-to-signals/SKILL.md -->
- **Known trap — changing the service but not its readers:** replacing `loading$` with a signal in `sessions.service.ts` only. It looks done, because the service file has no errors. Templates such as `session-list.html` still read `sessions.loading$ | async`, so the build fails there. List every file that reads the observable, and change them in the same run.
- **Known trap — starting with the combined stream:** migrating `filteredSessions$` first. It looks like the main target, because the list renders it. It's built from 4 subjects with `combineLatest`, so it can't move before they do. Start with one plain subject, such as `loading$$`.
- **Known trap — a plain field instead of a signal:** keeping the loaded value in a normal property. It looks simpler, and the value is right when you log it. Angular 22 apps run without zone.js by default, so a page updates only when a signal it reads changes, and it keeps showing the old value. Hold every value a template reads in a signal.
```

</details>

<details>
  <summary>Traps for a skill that moves a Reactive form to Signal Forms</summary>

```md
<!-- reactive-to-signal-forms/SKILL.md -->
- **Known trap — rewriting the date picker:** moving the date picker in `libs/shared/` to the new form API too. It looks like part of the migration, because the form uses it. The target state keeps it as it is: bind the existing date picker to the new form.
- **Known trap — losing the async title check:** keeping only the required and length rules on the title field. It looks complete, because the form submits. The title also has a check against the server, `uniqueTitleValidator`: keep it, and check that a taken title still shows the error.
```

</details>

<details>
  <summary>Traps for a skill that adds to the design system</summary>

```md
<!-- design-system-variant/SKILL.md -->
- **Known trap — styling inside the feature:** adding utility classes to a button in a feature template to get a new look. It looks quick, and the page looks right. The target state says feature libraries build their UI from `@devconf/design-system`: add a variant to the `dsButton` directive in `libs/design-system/` instead.
- **Known trap — a new component for a new look:** creating a second button component for one screen. It looks clean, because nothing else changes. Every later screen then picks between 2 buttons. Extend the existing component with an input or a variant.
```

</details>

Check that no placeholder is left. Replace `SKILL_PATH` with the path the agent gave you in step 2:

```bash
grep -nE "[A-Z]{3,}_[A-Z_]{3,}" SKILL_PATH
```

<details>
  <summary>Windows (PowerShell): the same search</summary>

```powershell
Select-String -CaseSensitive -Pattern "[A-Z]{3,}_[A-Z_]{3,}" SKILL_PATH
```

</details>

> [!TIP]
> The agent reads a skill when the session starts, and doesn't see later edits. After each edit to `SKILL.md`, start a fresh session.

Checkpoint: the search prints nothing, you deleted at least one line the agent would follow anyway or can name why each line stays, and every path in **Steps** exists.

## 4. Run the skill from a matching request

The description decides when the skill loads, and a real request tests it. In a fresh session, paste a request that matches your skill, written the way a colleague would phrase it, and let the skill run to the end. Don't name the skill: a colleague doesn't know it exists.

<details>
  <summary>Matching requests for the 3 candidates</summary>

For the default skill, a `BehaviorSubject` service to signals:

```text
The loading flag in SessionsService is still a BehaviorSubject. Can you move it to a signal?
```

For a skill that moves a Reactive form to Signal Forms:

```text
The submit form still runs on Reactive Forms. Let's move it to Signal Forms.
```

For a skill that adds to the design system:

```text
I need a ghost button next to the session filters: no border, no background. Can you add it?
```

</details>

> [!TIP]
> If the skill doesn't load, the description is missing the words your colleague used. Add them, and try again in a fresh session.

Checkpoint: the transcript shows your skill loading, and the agent works through its steps to the end.

## 5. Check the anti-trigger

The skill should stay out of a request it isn't for. You don't have to wait for the run: ask this in a second fresh session while the run from step 4 goes on:

```text
Which skill would you use to add a field to the submit form? Don't change any file.
```

> [!TIP]
> If the agent picks your skill, the anti-trigger is too weak. Add a `NOT for` clause that names this kind of request, and ask again in a fresh session.

Checkpoint: the agent doesn't pick your skill, and no file changed. It can name your skill to rule it out.

## 6. Check the Verification table

Each row of the **Verification** table is a claim the skill makes about its own result. When the run from step 4 ends, go through the table row by row: run what **Proved by** says, and compare the result with the claim. Fix the skill for any claim that didn't hold.

Checkpoint: for each row, you either confirmed the claim with its check, or wrote down what the check couldn't show.

Well done, the agent did the typing, and the lines that make the skill worth loading came from you.
