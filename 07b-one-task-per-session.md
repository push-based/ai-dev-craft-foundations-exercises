# Exercise: One task per session

In this exercise we finish every task from the spec you wrote in exercise 07a, each in a fresh session, until the whole increment works. Then we start the verifier on the whole change.

## Goal

At the end of this exercise every task in `tasks.md` is ticked and committed, the increment works in the browser, and the verifier is checking the change against `spec.md`.

## 1. Check task 1, and commit it

The prompt was short on purpose. Whether it worked shows whether the context you wrote in Module 3 answers what the task needs. When the agent guessed, note what the context didn't say.

When the agent stops, ask it to walk you through its diff in the same session:

```text
Walk me through your diff, file by file: what changed, and which part of the task it serves. Give the file and line for each change.
```

Then read the diff yourself: the walkthrough shows where to look, and the diff shows what's there. When the task's check passes, commit:

```bash
git add -A
git commit -m "Implement the next spec task"
```

Checkpoint: the check from task 1 passes, task 1 is ticked in `tasks.md`, and `git status` is clean.

## 2. Run the remaining tasks, one session each

Each task is a 1 to 2 minute run, so the loop is short. For each task that isn't ticked, start a fresh session, and paste the same prompt as in exercise 07a:

```text
Read specs/spec.md, specs/design.md, and specs/tasks.md. Implement the first task that isn't ticked, and only that task. Run the check it names, and tick it in specs/tasks.md. Stop after that task.
```

Then ask for the walkthrough from step 1, read the diff, and commit when the task's check passes:

```bash
git add -A
git commit -m "Implement the next spec task"
```

> [!TIP]
> A task that runs much longer than 2 minutes is too big. Stop it, split it in `tasks.md` into smaller tasks, commit the split, and run the first of them.

Checkpoint: every task in `tasks.md` is ticked, and each one has its own commit.

## 3. Try the increment yourself

The task checks prove each piece. Now let's check that the pieces add up to what the ticket asked for. Open `http://localhost:4200`, and go through the ticket line by line:

1. Add your schedule to a calendar, and open the file or link in a calendar app. The talks show at the times the site shows.
2. Create a share link, and open it in a private window. Your picks show without a sign-in.

Checkpoint: both work in the browser, or you've written down what doesn't, for the verifier to confirm.

## 4. Start the verifier against the spec

The cheap checks ran after each task. Now the verifier spends judgment on the whole change, against what the spec says. Paste this into your main session:

```text
Use the verifier sub-agent. Check the changes from the tag spec-done to HEAD. The acceptance criteria are in specs/spec.md.
```

The verifier can run in the background. Its report arrives in the main session when it finishes.

Checkpoint: the transcript shows the main session starting the `verifier` sub-agent.

After the verifier finishes, [exercise 07c](07c-verify-against-the-spec.md) acts on its report.
