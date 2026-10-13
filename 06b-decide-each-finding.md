# Exercise: Decide each finding

In this exercise we read the report of the verifier you started in exercise 06a, and act on each finding by its class.

## Goal

At the end of this exercise your verifier has checked the personal schedule, and no `blocking` finding from its report is open.

## 1. Check the report

A report helps only when each finding carries a class, and the tree is back the way you left it. When the verifier finishes, run `git status`. If a broken line stayed, `git checkout -- FILE` restores it from your commit. Replace `FILE` with the path `git status` lists.

<details>
  <summary>The shape of a verifier report, for a different feature</summary>

These findings are for a feature that isn't in the workshop: a printable speakers page.

```md
| Criterion or finding | Test, or quote from the code | Rule | Class |
| --- | --- | --- | --- |
| The printed page shows no navigation | No test. `print-layout.spec.ts` checks the avatars only. | AC 2 | blocking |
| Line 22 broken, no test failed | `@media print { .avatar { display: none } }` | AC 3: names and companies only | blocking |
| The page title reads "Speakers" in print | `<h1>Speakers</h1>` | No criterion covers the title | question |
| The print button sits below the list | `print-page.html:8` | No rule | note |
```

A line that no test notices is a finding, even when the feature works in the browser.

</details>

Checkpoint: the verifier returns a report with a class on every finding, and `git status` reports a clean working tree.

## 2. Decide each finding

The verifier classifies, and you decide. Read the diff from `schedule-start` first. Let the agent walk you through it, so you know where to look:

```text
Walk me through the changes from the tag schedule-start to HEAD, file by file: what changed, and why. Give the file and line for each change. Change no file.
```

The range also holds your Module 3 commits, such as the context files and your skill's run. Skip those files: the verifier checked the schedule.

The walkthrough is the agent's account of the change. Read the diff itself before you decide, then go through the report:

1. Fix every `blocking` finding in the main session, in one batch. Then run `pnpm build` and `pnpm test`.
2. Decide each `question` yourself, or move the case out of scope.
3. Leave each `note` as a note.

> [!TIP]
> Read the test diff of your fix. A fix that loosens an assertion or skips a test turns the suite green by asking less of it. That's not a fix.

> [!TIP]
> Check each quote against the code before you act on it. Drop a finding that quotes nothing and names no rule.

When the gates pass, commit the fix. If no finding is `blocking`, there's nothing to commit:

```bash
git add -A
git commit -m "Fix the verifier's blocking findings"
```

Checkpoint: `pnpm build` and `pnpm test` pass, no `blocking` finding is open, and `git log -1` shows your fix, if you made one.

Great, a context that didn't write the code checked your personal schedule, and you closed what it found.

## 3. BONUS: Verify the run without a plan

> [!NOTE]
> This is a bonus step. Exercise 07a doesn't need it.

In exercise 02b, you kept the run without a plan on the branch `no-plan`. That branch is older than your verifier, so bring the agent file along. Replace `AGENT_FILE` with its path:

```bash
git switch no-plan
git checkout @{-1} -- AGENT_FILE
```

The agent file stays staged on `no-plan`. Leave it there: the verifier runs with it, and `git switch -` brings you back to a clean tree.

Run the verifier there with the same prompt, and compare the report with the one for your plan-first build.

Count the findings per class in both reports. Which `blocking` findings come from missing tests, and which `question` findings did the plan settle before any code existed? Switch back when you're done:

```bash
git switch -
```

Checkpoint: you have the count of findings per class for both reports, and you're back on your own branch with a clean working tree.
