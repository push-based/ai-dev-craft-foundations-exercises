# Exercise: Plan first

In this exercise we send the same ticket again, plan first. A reviewed plan puts the agent's decisions in
front of you before any code exists.

## Goal

At the end of this exercise your agent is building the personal schedule from a plan you reviewed.

## 0. Check the starting point

Exercise 02b left the run without a plan on `no-plan` and took you back to the tagged start.

Checkpoint: `git status` reports a clean working tree, `git describe --tags` prints `schedule-start`,
and `git branch` lists `no-plan`.

## 1. Switch to plan mode

In plan mode, the agent reads and plans before it edits anything. That gives you a gate between the
plan and the code.

> [!WARNING]
> Switch off the edit-without-asking mode from exercise 02a first, if a fresh session doesn't do it for
> you.

Start a fresh session, and switch it to your agent's plan mode in its mode picker. Claude Code, Codex,
Gemini, GitHub Copilot, and Cursor each have one. In any other agent, the prompt in step 2 asks the
agent to stop before code, and you hold the gate yourself.

<details>
  <summary>How plan mode holds the gate in each agent</summary>

Claude Code and Gemini block edits while you plan. In Codex, GitHub Copilot, and Cursor, plan mode is
mostly an instruction, so you hold the gate. Codex keeps the plan in the conversation, and the other
agents save it outside the repository. The plan is for this session, so leave it where your agent
keeps it.

</details>

Checkpoint: your agent shows that plan mode is on.

## 2. Ask for a plan

A plan helps only when its paths come from the repository and its guesses are out in the open. Paste
this prompt into the plan-mode session:

```text
Title: My schedule

As an attendee I want to pick the talks I'm interested in and see them in one place, my own
schedule, so I don't have to scroll the whole program every time.

- some kind of star or bookmark on each talk
- my schedule shows the talks I picked, in time order
- if I pick 2 talks that are at the same time, warn me somehow, people keep double booking themselves
- when I come back to the site later my picks should still be there!!
- sharing with colleagues would be cool but not now, maybe next sprint

Design: nothing yet, keep it simple, like the rest of the site.

Plan this change before you write any code. Find the files involved by reading the repository, and
name only paths you opened. Ask me about every decision the repository doesn't answer. End the plan
with an acceptance check, one command and the output that proves the feature works, and with every
assumption you made.

Show me the plan. Write no code. Stop after the plan and wait for my review.
```

Checkpoint: the agent asks you its first question, or shows you a plan.

## 3. Answer the agent's questions

Plan mode asks its questions before it writes the plan. The ticket doesn't answer most of them, so you
answer as the developer on the team, in the same session: decide, and give your reason in one sentence.
If the agent shows a plan with open questions in it, answer those, and ask the agent to update the plan.

> [!TIP]
> Some questions are the product owner's call, such as which sessions appear in the schedule. Write
> those down for the debrief, and tell the agent to keep the case out of scope.

Checkpoint: you have a plan that ends with an acceptance check and a list of assumptions.

## 4. Review the plan

The agent asked about what it noticed, and it decided the rest on its own. Those decisions sit in the
plan as ordinary steps. The plan is the last point where a wrong decision costs you a paragraph instead
of a diff. Check 3 things:

1. Each path in the plan exists. `git ls-files | grep NAME` finds it.
2. The acceptance check runs. Run the command now: it fails or reports a missing feature, because the
   code doesn't exist yet.
3. Every decision in the plan comes from the ticket or from one of your answers. Read every step, not
   only the assumptions.

Correct the plan in the session until it passes all 3.

<details>
  <summary>The shape of a reviewed plan, for a different feature</summary>

This plan is for a feature that isn't in the workshop: sorting the speakers list by name. It shows the
level of detail to look for.

```md
## Goal
The speakers list sorts by last name, A to Z, with a toggle for Z to A.

## Files
- `libs/features/speakers/src/lib/speaker-list.ts`: add the sort state, and a toggle button in the
  inline template.

## Steps
1. Add a sort direction state, A to Z by default.
2. Sort by last name, then by first name for speakers with the same last name.

## Acceptance check
`pnpm build` succeeds, and on `/speakers` the first card reads "Ada Kowalski".

## Assumptions
- The last name is the last word of `name`. The data has no separate last-name field.
```

</details>

Checkpoint: each path exists, the acceptance check runs, and every decision traces to the ticket, your
answers, or the repository.

## 5. Start the build from the plan

The plan passed your review, so the agent can build it. Approve the plan if your agent asks, or leave
plan mode and ask the agent to execute the whole plan. Module 4 checks the finished feature, so let it run to the end.

Checkpoint: the agent starts editing the files the plan names.

While the agent works, the trainer runs the debrief of exercise 02b. After it,
[exercise 03b](03b-compare-the-runs.md) checks the build.
