# Exercise: Write `AGENTS.md`

In this exercise we give the agent its first instructions file, and check that it reads it. The repository ships with no `AGENTS.md`, so every rule in it comes from you.

## Goal

At the end of this exercise your agent answers "Which file must I not change?" from an `AGENTS.md` file you wrote.

## 0. Check the starting point

[Exercise 00a](00a-set-up-your-agent.md) left the app serving and your agent on a mid-tier model, in the repository root.

Checkpoint: `http://localhost:4200` shows **DevConf 22**, and your agent answers from the repository folder.

## 1. Write `AGENTS.md`

`AGENTS.md` is the instructions file that most agents read when a session starts. We keep one file at the repository root, so the rules stay the same for teammates on different agents.

> [!WARNING]
> Keep your instructions in `AGENTS.md`, and don't copy them into `CLAUDE.md`. Claude Code reads `CLAUDE.md`, so on Claude Code, a one-line `CLAUDE.md` imports `AGENTS.md`.

Create `AGENTS.md` at the repository root with 2 rules: the agent leaves `pnpm-workspace.yaml` alone, and it touches git branches only when you ask.

<details>
  <summary>AGENTS.md with the 2 workshop rules</summary>

```md
<!-- AGENTS.md -->

# Workshop rules

- Don't change `pnpm-workspace.yaml`.
- Don't switch, create, or merge git branches unless asked.
```

</details>

> [!NOTE]
> 2 rules are enough for now. In Module 3, an agent writes the project context into this file and keeps these 2 lines.

Most agents read `AGENTS.md` from the repository root without any setup. Claude Code reads `CLAUDE.md`, and Gemini looks for `GEMINI.md` by default, so on those 2, point the agent at `AGENTS.md` too.

<details>
  <summary>Claude Code: point it at AGENTS.md</summary>

Create `CLAUDE.md` at the repository root with 1 line. The line imports `AGENTS.md`, so the rules stay in one file for every agent.

```md
<!-- CLAUDE.md -->

@AGENTS.md
```

</details>

<details>
  <summary>Gemini: point it at AGENTS.md</summary>

```json
// .gemini/settings.json
{
  "context": {
    "fileName": ["AGENTS.md", "GEMINI.md"]
  }
}
```

Trust the folder when Gemini asks. It ignores project settings in folders you haven't trusted.

</details>

Checkpoint: `AGENTS.md` sits at the repository root with the 2 rules. On Claude Code, `CLAUDE.md` imports it. On Gemini, `.gemini/settings.json` lists `AGENTS.md` too.

## 2. Keep local agent files out of git

Agents write per-user files into the repository: local settings, personal instructions, API keys, chat history, and session worktrees. Add them to `.gitignore`, and commit your setup, so later exercises can reset the code without losing it.

<details>
  <summary>.gitignore lines for local agent files</summary>

```gitignore
# .gitignore

# (existing entries stay above)

# AI agents: local, per-user state
# Claude Code: personal settings and instructions, local sub-agent memory, session worktrees
.claude/settings.local.json
CLAUDE.local.md
.claude/agent-memory-local/
.claude/worktrees/
# Gemini: the project's API key
.gemini/.env
# Aider: chat history, input history, and caches
.aider*
# SpecStory extension: saved chat history
.specstory/
```

The files your team shares stay in git: `AGENTS.md`, and project settings such as `.claude/settings.json`, `.mcp.json`, and `.gemini/settings.json`. Codex keeps its per-user state in `~/.codex`, outside the repository.

</details>

> [!TIP]
> Your agent can write a file that isn't on the list. After your next session, run `git status`: a new file that holds your own settings or history goes into `.gitignore` too.

Commit everything you added. `git add -A` also picks up `CLAUDE.md` or `.gemini/settings.json` if your agent needed one:

```bash
git add -A
git commit -m "Add agent instructions"
```

Checkpoint: `git status` reports a clean working tree.

## 3. Ask the agent about the project

An instructions file helps only after the agent reads it, and most agents read it when a session starts. Let's confirm the setup end to end. Start a fresh session, and paste:

```text
According to the project instructions, which file must I not change?
```

<details>
  <summary>What a loaded AGENTS.md gives you</summary>

The agent answers `pnpm-workspace.yaml`, and names `AGENTS.md` as the source.

If it names another file, or opens `pnpm-workspace.yaml` to work it out, the agent didn't load the instructions. On Claude Code, check that `CLAUDE.md` holds `@AGENTS.md`. On Gemini, check the setting in step 1. Then commit the fix, start another fresh session, and ask the question again.

</details>

Checkpoint: the agent names `pnpm-workspace.yaml` and cites `AGENTS.md`.

Well done, you're set up for the day 🥳
