# Exercise: One task per session

In this exercise we finish the tasks from the spec you wrote in exercise 07a, each in a fresh session,
and start the verifier on the whole change.

## Goal

At the end of this exercise every task in `tasks.md` is ticked and committed, and the verifier is
checking the change against `spec.md`.

## 1. Check task 1, and commit it

The prompt was short on purpose. Whether it worked shows whether the context you wrote in Module 3
answers what the task needs. When the agent guessed, note what the context didn't say.

When the agent stops, read the diff. When the task's check passes, commit:

```bash
git add -A
git commit -m "Task 1"
```

Checkpoint: the check from task 1 passes, task 1 is ticked in `tasks.md`, and `git status` is clean.

## 2. Implement task 2 the same way

Start another fresh session, and paste the same prompt with task 2:

```text
Read specs/spec.md, specs/design.md, and specs/tasks.md. Implement task 2 only. Run the check that
task 2 names, and mark task 2 done in specs/tasks.md. Stop after task 2.
```

Read the diff, and when the task's check passes, commit:

```bash
git add -A
git commit -m "Task 2"
```

> [!TIP]
> Your `tasks.md` has more than 2 tasks? Run each one the same way, one session per task, before
> step 3.

Checkpoint: every task in `tasks.md` is ticked, and its check passes.

## 3. Start the verifier against the spec

The cheap checks ran after each task. Now the verifier spends judgment on the whole change, against
what the spec says. Paste this into your main session:

```text
Use the verifier sub-agent. Check the changes from the tag spec-done to HEAD. The acceptance criteria
are in specs/spec.md.
```

Checkpoint: the transcript shows the main session starting the `verifier` sub-agent.

While the verifier runs, turn to the slide. After it,
[exercise 07c](07c-verify-against-the-spec.md) acts on its report.
