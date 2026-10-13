# Exercise: Gather the context

In this exercise we write down what the agent can't guess from the code: which patterns are the standard in this project, and which are legacy. A skill reads the code, interviews you, and writes the context files from your answers. You answer from the team's target state, written out in step 3.

## Goal

At the end of this exercise the `context-gatherer` has written the context files from your answers to its questions.

> [!NOTE]
> The steps cover Claude Code, Codex, and Gemini. The shell commands are for bash and zsh. Where PowerShell needs something different, a collapsed **Windows (PowerShell)** block follows.

## 0. Check the starting point

The skill writes into the root `AGENTS.md`, so let's start from a clean tree. Your personal schedule from Module 2 is committed, and `AGENTS.md` holds the 2 rules from Module 1.

The `context-gatherer` skill ships with the repository in `.agents/skills/context-gatherer/`. For Claude Code, `.claude/skills/context-gatherer` links to it.

<details>
  <summary>Windows (PowerShell): replace the link with a junction</summary>

If `.claude/skills/context-gatherer` is a plain file instead of a link, replace it with a junction:

```powershell
Remove-Item .claude/skills/context-gatherer
New-Item -ItemType Junction -Path .claude/skills/context-gatherer -Target (Resolve-Path .agents/skills/context-gatherer)
```

</details>

Checkpoint: `git status` reports a clean working tree, and `AGENTS.md` holds the 2 rules from Module 1.

## 1. Connect the Nx and Chrome DevTools MCP servers

Without a project list, the agent guesses the workspace layout from folder names. The Nx MCP server returns the projects and their dependencies from Nx itself. The code says what the app should do, and the Chrome DevTools MCP server shows what it does: the agent opens the running app in Chrome, reads the page, and checks the console and the network requests.

> [!WARNING]
> Keep `--no-minimal` in the command. Without it, the server starts with only the `nx_docs` tool, and the project list stays hidden.

Add 2 servers to your agent's MCP configuration: `nx`, which runs `npx nx mcp --no-minimal`, and `chrome-devtools`, which runs `npx -y chrome-devtools-mcp@latest`. In an agent this exercise doesn't cover, add the same servers in its MCP settings.

> [!NOTE]
> The Chrome DevTools server needs Google Chrome installed. It starts Chrome with a profile of its own, so your signed-in sessions stay out of the agent's reach.

<details>
  <summary>Claude Code: the .mcp.json file</summary>

```json
// .mcp.json
{
  "mcpServers": {
    "nx": {
      "command": "npx",
      "args": ["nx", "mcp", "--no-minimal"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

The file sits at the repository root, so the servers work for this project only. Approve both servers when Claude Code asks.

</details>

<details>
  <summary>Codex: the config.toml file</summary>

```toml
# ~/.codex/config.toml
[mcp_servers.nx]
command = "npx"
args = ["nx", "mcp", "--no-minimal"]

[mcp_servers.chrome-devtools]
command = "npx"
args = ["-y", "chrome-devtools-mcp@latest"]
```

Codex keeps MCP servers in your user configuration, so the servers apply to every project.

</details>

<details>
  <summary>Gemini: the .gemini/settings.json file</summary>

```json
// .gemini/settings.json
{
  "context": {
    "fileName": ["AGENTS.md", "GEMINI.md"]
  },
  "mcpServers": {
    "nx": {
      "command": "npx",
      "args": ["nx", "mcp", "--no-minimal"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

Keep the `context` block from exercise 00b, and add `mcpServers` next to it.

</details>

Then start a fresh session in the repository root, and ask:

```text
Which tools does the nx MCP server give you?
```

<details>
  <summary>What a connected Nx server lists</summary>

The agent names 7 tools: `nx_docs`, `nx_available_plugins`, `nx_workspace`, `nx_workspace_path`, `nx_project_details`, `nx_generators`, and `nx_generator_schema`.

With only `nx_docs`, the server runs without `--no-minimal`. Add it to the server's `args`, and start a fresh session.

`nx_workspace` returns the projects and their dependencies. `nx_project_details` fails with the server version that `npx nx mcp` downloads as of October 2026, so the skill doesn't use it.

</details>

Keep `pnpm start` running from exercise 00a, and check the browser in the same session:

```text
Open http://localhost:4200 with the chrome-devtools MCP server. What does the page heading say, and does the console show any errors?
```

Chrome opens a new window, and the agent reads the page from it.

Checkpoint: the agent lists `nx_workspace` among the tools of the `nx` server, and reads **DevConf 22** from the page in Chrome.

## 2. Run the context-gatherer

The skill reads the code first, then asks you about the patterns it found, and only then writes anything. In a fresh session, paste:

```text
Run the context-gatherer.
```

While it surveys the code, the skill runs read-only shell commands, such as `grep` and `cat`. Approve them. Wait for the first set of questions, and keep your answers for step 3.

<details>
  <summary>How each tool shows the skill loading</summary>

| Tool | In the transcript |
| --- | --- |
| Claude Code | `Skill(context-gatherer)` |
| Gemini | `activate_skill` |
| Codex | The agent reads `SKILL.md` |

</details>

Checkpoint: the transcript shows the skill loading and a call to `nx_workspace`. The agent asks numbered questions, and no file has changed yet.

## 3. Answer from the target state

Every rule the skill writes comes from your answers. Answer each question from the team's target state: standard or legacy, and what new code does. For the product rules, answer from the decisions you made for the personal schedule in Module 2.

**The team's target state:**

- **Services and state:** a service that holds its state in a `BehaviorSubject` is legacy. New services, and services you extend, hold their state in signals. Existing services stay until someone chooses to migrate them.
- **Forms:** Reactive Forms are legacy. New forms use Signal Forms. The date picker in `libs/shared/` stays as it is, and a new form binds it.
- **Design system:** feature libraries build their UI from the components in `@devconf/design-system`. A new UI component goes into `libs/design-system/`.
- **Everything else**, such as change detection or page titles: not decided.

> [!WARNING]
> The agent can ask about a pattern the target state doesn't cover. Answer "not decided". The agent leaves that rule out and names it in its summary, and it can list the pattern under a **Not decided** heading in the file. If it writes a rule for it anyway, tell it to drop the rule.

<details>
  <summary>The shape of one answer</summary>

One line per pattern: the pattern, standard or legacy, and what new code does. If the target state said that every route sets a page title, the answer would read:

```text
5. Page titles: every route in app.routes.ts sets a `title`. Standard. New routes set one too.
```

The target state doesn't cover page titles, so if the agent asks about them, you answer "not decided".

</details>

Checkpoint: the agent asked about services, forms, the design system, and the product rules, and you answered "not decided" to every other pattern it asked about. It ends with a list of the rules it wrote, each next to your answer, and no rule you didn't give it.

[Exercise 04b](04b-check-the-context.md) checks what it wrote.
