# Exercise: Verify your personal schedule

In this exercise we create a verifier, a sub-agent that checks finished work in a context that didn't write it, and run it on your personal schedule from Module 2. The agent wrote the code and its tests from one reading of the task, so they agree with each other. The verifier checks both against what the product owner asked for.

## Goal

At the end of this exercise your verifier is checking the personal schedule against the ticket from Module 2.

## 0. Start from the personal schedule

Commit anything still open from Module 3:

```bash
git add -A
git commit -m "Finish Module 3"
```

Checkpoint: `git status` reports a clean working tree, `git tag` lists `schedule-start`, and `http://localhost:4200` shows your personal schedule.

## 1. Ask the agent for the verifier

A sub-agent runs in its own context window, so the verifier never sees the conversation that wrote the code. Each agent keeps project sub-agents in its own folder and format, so let the agent create the file. The prompt carries the verifier's template: its 6 checks are already written as steps.

> [!WARNING]
> The verifier reads the code, breaks lines of it, and runs the tests, so it needs its read, edit, and shell tools. A read-only sub-agent can't do its job: the prompt asks for all 3 tools, and step 2 checks them.

The agent asks to write into its own settings folder, such as `.claude/agents/`. Approve it. In a fresh session, paste this prompt:

```text
Create a project sub-agent named verifier.

Its job: check finished work against its acceptance criteria, in a context that didn't write the code. Use it after a task or a feature is done, before you accept it. It's not for writing or fixing code.

Save it in this repository, in the folder and the format you read project sub-agents from, and tell me its path. Give it a mid-tier model, and its read, edit, and shell tools: it reads the code, breaks lines of it, and runs the tests.

Use this template for its instructions:

# Verifier

**Intent:** ROLE_IN_ONE_LINE
**Required outcome:** Every acceptance criterion has a test that fails when its code breaks, and every finding quotes the code and names the rule it breaks.

## Input
The prompt names where the acceptance criteria live: a ticket, or `specs/spec.md`.

## Constraints and known traps
- **Report, don't fix.** Write no feature code and no test. The main session fixes what you find.
- **Evidence.** A finding quotes the code and names the criterion or rule it breaks. Drop a finding that can do neither.
- **Restore.** Restore every line you break with `git checkout -- FILE`, and end with `git status` as you found it.
- **Known trap — TRAP_NAME:** THE_TEMPTING_WRONG_MOVE, WHY_IT_LOOKS_RIGHT, WHAT_TO_DO_INSTEAD
- **Known trap — TRAP_NAME:** THE_TEMPTING_WRONG_MOVE, WHY_IT_LOOKS_RIGHT, WHAT_TO_DO_INSTEAD

## Steps
1. List the acceptance criteria from the input.
2. Map each criterion to the test that proves it. A criterion with no test is a `blocking` finding.
3. Run `pnpm build` and `pnpm test`. A failure is a `blocking` finding.
4. For each criterion with a test, break the line of code that implements it in the working tree, run that test, record whether it failed, and restore the line. A test that still passes is a `blocking` finding.
5. Read the diff against the criteria. Report what the diff does that no criterion asks for, and what a criterion asks for that the diff doesn't do.
6. Give each finding one class: `blocking`, `question`, or `note`.

## Output
| Criterion or finding | Test, or quote from the code | Rule | Class |
| --- | --- | --- | --- |

The Class column holds exactly one of `blocking`, `question`, or `note`. A criterion that holds is a `note`.

## Completion
- [ ] Every criterion has a row.
- [ ] Every broken line is restored, and `git status` matches the start.
- [ ] Every finding has a quote, a rule, and a class.

Fill in the intent in one line. Keep the rest of the template as it is, and leave the 2 known-trap lines with their placeholders: I write those myself.
```

Checkpoint: the agent names the path of the verifier file, inside the repository, and the file holds the whole template.

## 2. Review the verifier, and write the traps

The agent wrote the file in its own format, and only you know which traps to warn the verifier about. Read the whole file, and do 4 things:

1. Check that the description says when to use the verifier, and that it isn't for writing or fixing code. The agent routes on it.
2. Check that the 6 steps of the template are all there, word for word.
3. Check that the file gives the verifier its read, edit, and shell tools, and sets no read-only mode.
4. Replace the 2 placeholder trap lines with traps in your own words: a wrong move that looks right, why it looks right, and what to do instead.

New to testing, or to Angular? The blocks below hold traps for this verifier. Choose 2, and write them in your own words.

<details>
  <summary>The 2 traps from the slides, written out</summary>

```md
<!-- verifier -->
- **Known trap — a test that copies the code's logic:** the test works out whether 2 talks clash with the same formula as the code. It looks like a real check, because it passes. If the formula is wrong, the test is wrong the same way. Take the expected value from a worked example instead, such as a talk from 10:00 to 10:45 and one from 10:30 to 11:15, which clash.
- **Known trap — a finding that quotes nothing:** reporting that "the bookmark logic looks fragile". It sounds like a review, because it names a real part of the feature. Nobody can check or act on it. Quote the line of code, and name the criterion it breaks, or drop the finding.
```

</details>

<details>
  <summary>More traps for the personal schedule</summary>

```md
<!-- verifier -->
- **Known trap — trusting a green suite:** `pnpm test` passes, so each criterion counts as covered. It looks proven, because nothing fails. A test that still passes on broken code proves nothing. Break the line, run the test, and count the criterion as covered only when the test fails.
- **Known trap — checking only the happy path:** the schedule shows 2 bookmarked talks after a reload, so "my picks should still be there" holds. It looks complete, because the main case works. Check the edges too: no picks at all, and 2 picks that clash.
```

</details>

The **Class** column of the report takes one of 3 values:

- `blocking`: the change can't ship until it's fixed.
- `question`: a decision the verifier can't make, so it asks you.
- `note`: a remark for the author.

Each row takes exactly one value. A criterion with no test, or with a test that still passes on broken code, is `blocking`.

Check that no placeholder is left. Replace `AGENT_PATH` with the path the agent gave you in step 1:

```bash
grep -nE "[A-Z]{3,}_[A-Z_]{3,}" AGENT_PATH
```

<details>
  <summary>Windows (PowerShell): the same search</summary>

```powershell
Select-String -CaseSensitive -Pattern "[A-Z]{3,}_[A-Z_]{3,}" AGENT_PATH
```

</details>

Then start a fresh session, and ask: "Which sub-agents can you delegate to?"

Checkpoint: the search prints nothing, and the agent names `verifier` among its sub-agents.

## 3. Start the verifier

Now the verifier checks your personal schedule against what the product owner asked for.

> [!WARNING]
> The verifier edits files while it breaks lines, and restores them from your last commit. Start it on a clean tree: `git status` reports nothing to commit.

Commit the verifier first, so the tree is clean and the verifier file is part of the commit it restores from:

```bash
git add -A
git commit -m "Add the verifier"
```

Then paste this into your main session:

```text
Use the verifier sub-agent. Check the changes from the tag schedule-start to HEAD. The acceptance criteria are in the ticket below. A decision the ticket doesn't settle is a question for me.

Title: My schedule

As an attendee I want to pick the talks I'm interested in and see them in one place, my own schedule, so I don't have to scroll the whole program every time.

- some kind of star or bookmark on each talk
- my schedule shows the talks I picked, in time order
- if I pick 2 talks that are at the same time, warn me somehow, people keep double booking themselves
- when I come back to the site later my picks should still be there!!
- sharing with colleagues would be cool but not now, maybe next sprint

Design: nothing yet, keep it simple, like the rest of the site.
```

Checkpoint: the transcript shows the main session starting the `verifier` sub-agent.

After the verifier finishes, [exercise 06b](06b-decide-each-finding.md) reads its report.
