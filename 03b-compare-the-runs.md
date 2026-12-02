# Exercise: Compare the 2 runs

In this exercise we compare the plan-first build from exercise 03a with the run without a plan from exercise 02a.

## Goal

At the end of this exercise you can name each decision the plan settled that your first run made alone.

## 0. Check the starting point

Exercise 03a left your plan-first build committed.

Checkpoint: `http://localhost:4200` shows your personal schedule, and `git status` reports a clean working tree.

## 1. Compare the 2 runs

Exercise 02b found the decisions your first run made alone. The agent can find them again from the `no-plan` branch, so you don't need to copy anything from 02b. Start a fresh session, and paste:

```text
Compare this branch with the branch no-plan. Both implement the same ticket, starting from the tag schedule-start. First, list every decision the no-plan branch makes that the ticket leaves open, such as rules, storage, and where the UI shows things. Write each decision as a neutral question, such as "Which key does the storage use?". Then, for each question, show how each branch settles it, with the file and line on both branches. Change no file.
```

The neutral questions make the agent report how each branch settles a decision instead of judging it. The agent reads the other branch with git commands: approve them, they change no file.

> [!TIP]
> Open 2 of the lines the agent cites, one on each branch. `git show no-plan:FILE` prints a file from `no-plan`. A citation can name a real line that says something else.

Does the plan-first build settle each decision the way you answered in plan mode? A decision the plan never asked you about stays open.

Checkpoint: each decision in the agent's list is marked: settled the way you answered, or still open.

Great, you have a working personal schedule built from a reviewed plan, and you can name each decision the plan settled that the first run made without asking.

## 2. BONUS: Trace the plan-first build

> [!NOTE]
> This is a bonus step. Module 4 doesn't need it.

A fresh session didn't make the change, so it reads the decisions from the commits. Start a fresh session, and paste:

```text
List every decision in the changes from the tag schedule-start to HEAD as a table with the columns Claim, Source evidence, and Status. Include every behavior the ticket leaves open, such as rules, storage, and where the UI shows things. For Source evidence, give the file and line in this repository that supports the claim. If nothing in the repository supports it, write "none" and set Status to UNSUPPORTED. Change no file.
```

Count the `UNSUPPORTED` rows, and compare the count with your first run. A decision you answered in plan mode can still come back as `UNSUPPORTED`, because your answer lives in the conversation, not in the repository. What would you write down so the next session finds it?

Checkpoint: you have the `UNSUPPORTED` count for both runs.
