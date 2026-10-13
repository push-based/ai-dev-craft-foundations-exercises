# Exercise: Compare the 2 runs

In this exercise we check the plan-first build from exercise 03a, and compare it with the run without a
plan from exercise 02a.

## Goal

At the end of this exercise you have a working personal schedule, built from a plan you reviewed, and
you can name each decision the plan settled that your first run made alone.

## 1. Check the build, and commit it

The plan ends with an acceptance check, so you can prove the build yourself. When the agent is done, run
the acceptance check, and commit:

```bash
git add -A
git commit -m "Add the personal schedule"
```

> [!NOTE]
> Out of time? Your trainer has a branch with the finished feature, `m2-schedule`, and Module 4 can
> start from it.

Checkpoint: the acceptance check prints the output the plan named, `http://localhost:4200` shows your
personal schedule, and `git status` reports a clean working tree.

## 2. Compare the 2 runs

Take the list from exercise 02b: the decisions your first run made alone. Check each one in the new build.
Does the plan-first build settle it the way you answered in plan mode? `git diff no-plan` shows where the 2 runs
differ.

Checkpoint: each decision on your list from exercise 02b is marked: settled the way you answered, or
still open.

Great, you have a working personal schedule built from a reviewed plan, and you can name each decision
the plan settled that the first run made without asking.

## 3. BONUS: Trace the plan-first build

> [!NOTE]
> This is a bonus step. Module 4 doesn't need it.

Run the trace prompt from exercise 02b, step 1, again in a fresh session, on the plan-first build.
Count the `UNSUPPORTED` rows, and compare the count with your first run. A decision you answered in
plan mode can still come back as `UNSUPPORTED`, because your answer lives in the conversation, not in
the repository. What would you write down so the next session finds it?

Checkpoint: you have the `UNSUPPORTED` count for both runs.
