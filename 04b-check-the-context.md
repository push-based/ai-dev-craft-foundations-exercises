# Exercise: Check the context

In this exercise we read the context files that the `context-gatherer` wrote in exercise 04a, and test whether a fresh session uses them.

## Goal

At the end of this exercise a fresh session answers a question about the submit form from the context files written from your answers.

## 1. Check what it wrote

You work with these files for the rest of the day, so let's read them first. List what the skill wrote:

```bash
git status --short
```

It lists the root `AGENTS.md`, `docs/architecture.md`, and a nested `AGENTS.md` in each area where the skill found that the rules differ from the rest. It also lists the MCP configuration from exercise 04a, such as `.mcp.json`. Open each context file and read it. Check 5 things:

1. The 2 rules from Module 1 are still in `AGENTS.md`, word for word.
2. For each nested `AGENTS.md`, the root `AGENTS.md` has one line that gives its path and says when to read it.
3. `git status --short` shows no changed source file: only `AGENTS.md` files, `docs/architecture.md`, and the MCP configuration.
4. Each rule traces to one of your answers, and a nested file holds only the rules for its area. A rule the skill read off the code, such as a naming convention, an injection style, or a selector prefix, goes: ask the agent to delete it, or to list the pattern under **Not decided**.
5. The agent ended with up to 3 skill candidates, each with a reason. Write them down for [exercise 05](05-build-a-skill.md).

> [!TIP]
> The skill leaves source code alone. If `git status --short` lists a source file, run `git restore FILE`, replacing `FILE` with its path, and tell your trainer.

<details>
  <summary>The sections of a good root AGENTS.md</summary>

Your agent can name or order the sections differently:

```md
<!-- AGENTS.md -->
- Don't change `pnpm-workspace.yaml`.
- Don't switch, create, or merge git branches unless asked.

## Project
<!-- what the app is, in 2 lines -->

## Commands
<!-- the commands from package.json, and what each one is for -->

## Standard patterns
<!-- one short, checkable sentence per pattern your answers call standard -->

## Legacy patterns
<!-- each legacy pattern, and what new code does instead -->

## Product rules
<!-- the rules you gave the agent about the data -->

## Not decided
- Page titles: the target state doesn't say whether every route sets a `title`.

## Where to read more
- Before you touch the design system, read `libs/design-system/AGENTS.md`.
```

A rule is a short sentence that a reviewer can check against the code. The **Not decided** line is an example of a pattern your answers left open: it names the pattern, and holds no rule.

The pointer in **Where to read more** matters, because some tools load only the `AGENTS.md` files on the path from the project root down to the folder you work in. The pointer sends them to the nested file.

</details>

Checkpoint: the context files exist, the 2 original rules sit at the top of `AGENTS.md`, each nested file has its pointer line, every rule traces to your answers, and no source file changed.

## 2. Test the context

A file helps only if the next session uses it. Start a **fresh** session in the repository root, and paste:

```text
I'm adding a field to the submit form. Which design-system component renders it, and which rules apply?
```

<details>
  <summary>What an answer from the context files looks like</summary>

The answer rests on the context file that holds the design-system rules: a nested `AGENTS.md` that the root file points to, or the root file itself. In the transcript, the agent reads that file, or quotes a rule that you can find in it.

If the agent answers from the component code alone, and the rules sit in a nested file, the pointer in the root `AGENTS.md` didn't send it there. Check that the line gives the path and says when to read the file, then start another fresh session.

</details>

Checkpoint: the agent's answer cites the context file that holds the design-system rules, and the rules it names are in that file.

## 3. Commit the context

Commit the context files and the MCP configuration, so the diff in exercise 05 shows only your skill's change:

```bash
git add -A
git commit -m "Add the project context"
```

Checkpoint: `git status` reports a clean working tree.

Well done, the next session starts from the standard you wrote. :)
