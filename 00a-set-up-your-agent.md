# Exercise: Set up your agent

In this exercise we start the practice app, open it in the AI agent you already use, and pick the model we use all day. The repository ships with no instructions file and no agent settings on purpose, so you know what your agent reads and why.

## Goal

At the end of this exercise your agent works in the practice repository on a mid-tier model, next to the app serving at `http://localhost:4200`.

> [!NOTE]
> The shell commands are for bash and zsh. Where PowerShell needs something different, a collapsed **Windows (PowerShell)** block follows.

## 0. Create your branch

You work on a branch of your own all day, so your changes stay apart from everyone else's. Run the command from the repository root. Replace `NAME` with your name, in lowercase with no spaces:

```bash
git switch -c workshop/NAME
```

Checkpoint: `git branch --show-current` prints `workshop/NAME` with your name.

## 1. Check Node.js and pnpm

The app needs Node.js 22 or later, with pnpm as the package manager. Check both:

```bash
node -v
pnpm -v
```

If `pnpm -v` reports that the command isn't found, install pnpm with the line for your system. Then open a new terminal, so the `pnpm` command is on your path:

```bash
# macOS (Homebrew)
brew install pnpm

# macOS or Linux (standalone installer)
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

<details>
  <summary>Windows (PowerShell): install pnpm</summary>

```powershell
iwr https://get.pnpm.io/install.ps1 -useb | iex
```

</details>

> [!TIP]
> If you already have Node.js and npm, `npm install -g pnpm` works on every system.

Checkpoint: `node -v` prints `v22` or later, and `pnpm -v` prints a version.

## 2. Serve the app

Let's get the app running first, so every later step has something to look at.

> [!WARNING]
> `pnpm-workspace.yaml` sets `nodeLinker: hoisted` on purpose, so the app gets a single `@angular/core`. Keep the file as it is. In exercise 00b, you write a rule that tells the agent the same.

Install the dependencies once from the repository root, and start the dev server. Leave `pnpm start` running in its own terminal:

```bash
pnpm install
pnpm start
```

Checkpoint: `http://localhost:4200` shows **DevConf 22**, and **Sessions** opens the sessions list.

## 3. Open the repository in your agent

Use the agent you already work with, in the form you like: a terminal tool, a desktop app, or an IDE extension. Claude Code, Codex, GitHub Copilot, Cursor, and Gemini all work. Open the repository root as the project folder, and sign in if the agent asks.

> [!NOTE]
> No agent yet? Use the one that comes with the subscription you already have: Claude Code with a Claude plan (Pro, Max, or Team), Codex with a ChatGPT plan (Plus, Pro, or Team), or Gemini with Google AI Pro.

Let's check that the agent sees the right folder. Ask it:

```text
Which folders are at the root of this repository?
```

Checkpoint: the agent names `apps`, `libs` among the folders.

## 4. Pick a mid-tier model

We run every exercise today on a mid-tier model with the default effort level. A bigger model or a higher effort level spends more tokens per answer.

Pick the mid-tier model in your agent's model picker, and leave the effort or reasoning level at its default.

<details>
  <summary>The mid-tier model in each agent</summary>

| Agent          | Mid-tier model                                  |
| -------------- | ----------------------------------------------- |
| Claude Code    | Sonnet                                          |
| Codex          | The Sol model                                   |
| Gemini         | A Flash model                                   |
| GitHub Copilot | The default model                               |
| Cursor         | One of the models in this table, such as Sonnet |

</details>

Checkpoint: your agent shows a mid-tier model as the active model.

Great, your agent is ready. [Exercise 00b](00b-write-agents-md.md) gives it its first instructions.
