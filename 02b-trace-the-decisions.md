# Exercise: Trace the agent's decisions

In this exercise we trace which decisions of your run from exercise 02a came from the repository, and which the agent made alone.

## Goal

At the end of this exercise you hold a list of the decisions your run made without asking, each one checked against the ticket.

## 1. Trace the agent's decisions

The agent can still stop to ask before it runs a command. Approve the commands it waits for, and let it finish. `git status` then lists the changed files.

The diff looks the same whether a choice came from the repository or from the model. Let's find out which is which. Paste this into the same session:

```text
List every decision you made in this change as a table with the columns Claim, Source evidence, and Status. Include every behavior the ticket leaves open, such as rules, storage, and where the UI shows things. For Source evidence, give the file and line in this repository that supports the claim. If nothing in the repository supports it, write "none" and set Status to UNSUPPORTED.
```

> [!TIP]
> Read each source the agent cites. A row can name a real file that says something else.

Checkpoint: the table has at least one `UNSUPPORTED` row.

## 2. Check the table against the ticket

The ticket says what attendees want, and leaves the rest open. Go through each `UNSUPPORTED` row, and find what the ticket says about it. Mark each decision the ticket doesn't settle, and each one you would have decided differently.

<details>
  <summary>Where an agent borrows a rule that doesn't apply</summary>

The repository holds rules for rooms and speakers in `scripts/check-api.mjs`: a room needs 15 minutes of changeover, and a speaker is never in 2 talks at once. It holds no rule for which sessions an attendee can't attend together. An agent that borrows the room rule for attendees made a decision, even if its table cites `check-api.mjs`. Not every run borrows it: the BONUS step shows the clash rule your run chose.

</details>

Checkpoint: you have a list of the decisions the agent made alone, and you know which ones you'd have decided differently.

## 3. Put the run aside

Keep the first run on a branch of its own, so you can compare it later, and return to the starting point:

```bash
git switch -c no-plan
git add -A
git commit -m "Run without a plan"
git switch -
```

The app at `http://localhost:4200` shows the starting point again, without the schedule.

Checkpoint: `git status` reports a clean working tree, `git describe --tags` prints `schedule-start`, and `git branch` lists `no-plan`.

Great, you have a list of the decisions your run made alone, and the run is safe on `no-plan`. In [exercise 03a](03a-plan-first.md), you send the same ticket plan first.

## 4. BONUS: Find the clash rule

> [!NOTE]
> This is a bonus step. Exercise 03a doesn't need it.

The ticket asks for a warning when 2 talks are "at the same time." It doesn't say whether 2 sessions clash when one ends at the minute the next one starts, and `public/api/sessions.json` holds several such pairs. Let's see what your run decided. Start a fresh session, and paste:

```text
On the branch no-plan, find the code that decides whether 2 sessions clash. Show it with the file and line, and explain what it does when one session ends at the minute the next one starts. Change no file.
```

Open the line the agent cites with `git show no-plan:FILE`, and check that the code does what the agent says.

Checkpoint: you know whether your run counts back-to-back sessions as a clash, and that the ticket leaves this case open.
