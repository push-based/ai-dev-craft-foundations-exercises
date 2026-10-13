# Exercise: Run the ticket without a plan

In this exercise we hand the agent a ticket for a new feature, a personal schedule, and let it build with no plan. The ticket comes from the product owner, so it says what attendees want and nothing about how to build it. The agent fills every gap on its own.

## Goal

At the end of this exercise your agent is building the personal schedule from the ticket alone, with no plan.

## 0. Start from a clean tree, and mark it

Commit anything still open, and tag the starting point. Module 4 reads the personal schedule's changes from this tag:

```bash
git add -A
git commit -m "Finish Module 1"
git tag schedule-start
```

Checkpoint: `git status` reports a clean working tree, and `git tag` lists `schedule-start`. If there was nothing to commit, `git commit` says so, and that's fine too.

## 1. Send the ticket with no plan

This is the ticket, written the way product owners write them. You send the same ticket plan first in exercise 03a, so the plan is the only difference between the 2 runs:

```text
Title: My schedule

As an attendee I want to pick the talks I'm interested in and see them in one place, my own schedule, so I don't have to scroll the whole program every time.

- some kind of star or bookmark on each talk
- my schedule shows the talks I picked, in time order
- if I pick 2 talks that are at the same time, warn me somehow, people keep double booking themselves
- when I come back to the site later my picks should still be there!!
- sharing with colleagues would be cool but not now, maybe next sprint

Design: nothing yet, keep it simple, like the rest of the site.
```

Your agent works on it on its own, so it must not stop and wait at the first edit. Start a fresh session, and switch it to the mode that edits files without asking for each one. Agents offer it in their mode or permission picker, under a name such as accept edits, auto edit, or auto. Cursor's editor applies edits without asking by default.

> [!CAUTION]
> In some agents, this mode also runs commands without asking. Use it only in the practice repository, and switch it back after the run.

Paste the ticket into the session, as it is.

Checkpoint: the agent starts editing files without asking you for each one.

Let the agent work. It can hand part of the work to a sub-agent that keeps running in the background, so wait until the agent reports that it's done. Your dev server already runs on port 4200: if the agent asks to start another server, decline.

After it finishes, [exercise 02b](02b-trace-the-decisions.md) traces what it decided.
