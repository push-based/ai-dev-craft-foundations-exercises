# Exercise: Take your schedule with you

In this exercise we take the next increment from a ticket to a spec you review before any code. A plan covers one session. A spec carries the work across sessions, and it gives the verifier from exercise 06a something written to check against.

## Goal

At the end of this exercise you have a reviewed spec, tagged `spec-done`, and task 1 running in a fresh session.

## 0. Start from the verified schedule

This exercise builds on exercise 06b. Check that its fix, if you made one, is committed:

```bash
git status
```

Checkpoint: `git status` reports a clean working tree, and `http://localhost:4200` still shows your personal schedule.

## 1. Ask for the spec

The prompt opens with the ticket, because what the agent must not miss goes first. The product owner wrote it, like the ticket in Module 2: what attendees want, and nothing about how. Paste this into a fresh session:

```text
Title: Take my schedule with me

Follow-up to "My schedule". People like it, and now they want it outside the site too.

As an attendee I want the talks I picked in my own calendar, so my phone reminds me before a talk starts. And I want to send my schedule to a colleague, so we can decide together who goes to what.

- add to calendar (Google, Outlook, whatever people use)
- share with a colleague somehow, a link maybe?
- the colleague shouldn't need an account
- times have to be right, last year half the team showed up an hour late!!

Design: same look as my schedule.

Write a spec for this increment before any code. Read the repository first, and name only paths you opened. Write 3 files in the specs/ folder:

- spec.md: what the increment does for the attendee. Numbered acceptance criteria, each one a result a person or a test can observe. A section for what's out of scope.
- design.md: how the increment works. Each file to add or change, with its path. The data each part reads and writes. Each decision, with the option you rejected. Open questions for me.
- tasks.md: an ordered checklist that builds the whole increment, one "- [ ] N." line per task. Each task is one small change, in 1 or 2 files, that an agent finishes in 1 to 2 minutes. Each task names the acceptance criteria it covers, and ends with a command that checks it.

Write no code. Stop after the 3 files and wait for my review.
```

The agent writes the 3 files in about 4 minutes.

Checkpoint: `git status` lists the new `specs/` folder, which holds `spec.md`, `design.md`, and `tasks.md`, and no other changed file.

## 2. Review the spec and the design

The spec says what done looks like, and the design is the last point where you steer before the tasks. Read both in full, then the tasks, and check 6 things:

1. Each acceptance criterion in `spec.md` is a result a person can see or a test can check. Rewrite one like "Export works correctly" until it names what you'd observe.
2. Each path in `design.md` exists, or the design says it adds a new file there.
3. Each decision names the option it rejected, and none of them contradicts how the personal schedule works today.
4. Each acceptance criterion in `spec.md` appears in at least one task.
5. Each task in `tasks.md` is one small change, in 1 or 2 files, and ends with a command. Split a task that touches more.
6. The tasks build in order: each task uses only what the tasks before it add, and its command checks its acceptance criteria, not only that `pnpm build` passes.

Correct the files in the session until they pass all 6.

> [!TIP]
> Watch the open questions in `design.md`. Answer them yourself, as in exercise 03a, or move the case to **Out of scope** in `spec.md`. A question left open turns into a decision the agent makes alone in a later task.

<details>
  <summary>The shape of a reviewed task list, for a different feature</summary>

This list is for a feature that isn't in the workshop: a printable speakers page. It shows the level of detail to look for.

```md
<!-- specs/tasks.md -->
- [ ] 1. Add the `/speakers/print` route with a print-only layout. Covers AC 1.
      Check: `pnpm build` succeeds, and `/speakers/print` lists 5 speakers.
- [ ] 2. Hide the navigation and the avatars in print. Covers AC 2 and AC 3.
      Check: the browser's print preview shows names and companies only.
```

</details>

Checkpoint: you made at least one correction, or you can name why the design needed none.

## 3. Commit the reviewed spec

The verifier later checks every change from this point on, so let's mark it. Commit the 3 files, and tag the commit:

```bash
git add specs/
git commit -m "Add spec for schedule export and sharing"
git tag spec-done
```

Checkpoint: `git status` reports a clean working tree, and `git tag` lists `spec-done`.

## 4. Start task 1 in a fresh session

The spec files carry everything the next session needs. Start a fresh session, so the agent works from the files and not from the conversation that wrote them, and paste this:

```text
Read specs/spec.md, specs/design.md, and specs/tasks.md. Implement the first task that isn't ticked, and only that task. Run the check it names, and tick it in specs/tasks.md. Stop after that task.
```

Checkpoint: the agent reads `spec.md`, `design.md`, and `tasks.md`, and starts on task 1.

After the agent finishes task 1, [exercise 07b](07b-one-task-per-session.md) checks it.
