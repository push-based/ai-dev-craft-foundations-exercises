# Exercise: Gather the context

In this exercise we write down what the agent can't guess from the code: which patterns are the
standard in this project, and which are legacy. A skill reads the code, interviews you, and writes the
context files from your answers. You answer from the team's target state, written out in step 3.

## Goal

At the end of this exercise the `context-gatherer` has written the context files from your answers to
its questions.

> [!NOTE]
> The steps cover Claude Code, Codex, and Gemini. The shell commands are for bash and zsh. Where
> PowerShell needs something different, a collapsed **Windows (PowerShell)** block follows.

## 0. Check the starting point

The skill writes into the root `AGENTS.md`, so let's start from a clean tree. Your personal schedule
from Module 2 is committed, and `AGENTS.md` holds the 2 rules from Module 1.

The `context-gatherer` skill ships with the repository in `.agents/skills/context-gatherer/`. For
Claude Code, `.claude/skills/context-gatherer` links to it.

<details>
  <summary>Windows (PowerShell): replace the link with a junction</summary>

If `.claude/skills/context-gatherer` is a plain file instead of a link, replace it with a junction:

```powershell
Remove-Item .claude/skills/context-gatherer
New-Item -ItemType Junction -Path .claude/skills/context-gatherer -Target (Resolve-Path .agents/skills/context-gatherer)
```

</details>

Checkpoint: `git status` reports a clean working tree, and `AGENTS.md` holds the 2 rules from Module 1.

## 1. Connect the Nx MCP server

Without a project list, the agent guesses the workspace layout from folder names. The Nx MCP server
returns the projects and their dependencies from Nx itself.

> [!WARNING]
> Keep `--no-minimal` in the command. Without it, the server starts with only the `nx_docs` tool, and
> the project list stays hidden.

Add a server named `nx` that runs `npx nx mcp --no-minimal` to your agent's MCP configuration. In an
agent this exercise doesn't cover, add the same server in its MCP settings.

<details>
  <summary>Claude Code: the .mcp.json file</summary>

```json
// .mcp.json
{
  "mcpServers": {
    "nx": {
      "command": "npx",
      "args": ["nx", "mcp", "--no-minimal"]
    }
  }
}
```

The file sits at the repository root, so the server works for this project only. Approve the server
when Claude Code asks.

</details>

<details>
  <summary>Codex: the config.toml file</summary>

```toml
# ~/.codex/config.toml
[mcp_servers.nx]
command = "npx"
args = ["nx", "mcp", "--no-minimal"]
```

Codex keeps MCP servers in your user configuration, so the server applies to every project.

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

The agent names 7 tools: `nx_docs`, `nx_available_plugins`, `nx_workspace`, `nx_workspace_path`,
`nx_project_details`, `nx_generators`, and `nx_generator_schema`.

With only `nx_docs`, the server runs without `--no-minimal`. Add it to the server's `args`, and start
a fresh session.

`nx_workspace` returns the projects and their dependencies. `nx_project_details` fails with the server
version that `npx nx mcp` downloads as of October 2026, so the skill doesn't use it.

</details>

Checkpoint: the agent lists `nx_workspace` among the tools of the `nx` server.

## 2. Run the context-gatherer

The skill reads the code first, then asks you about the patterns it found, and only then writes
anything. In a fresh session, paste:

```text
Run the context-gatherer.
```

Wait for the first set of questions, and keep your answers for step 3.

<details>
  <summary>How each tool shows the skill loading</summary>

| Tool | In the transcript |
| --- | --- |
| Claude Code | `Skill(context-gatherer)` |
| Gemini | `activate_skill` |
| Codex | The agent reads `SKILL.md` |

</details>

Checkpoint: the transcript shows the skill loading and a call to `nx_workspace`. The agent asks numbered
questions, and no file has changed yet.

## 3. Answer from the target state

Every rule the skill writes comes from your answers. Answer each question from the team's target state:
standard or legacy, and what new code does. For the product rules, answer from the decisions you made
for the personal schedule in Module 2.

**The team's target state:**

- **Services and state:** a service that holds its state in a `BehaviorSubject` is legacy. New
  services, and services you extend, hold their state in signals. Existing services stay until
  someone chooses to migrate them.
- **Forms:** Reactive Forms are legacy. New forms use Signal Forms. The date picker in `libs/shared/`
  stays as it is, and a new form binds it.
- **Design system:** feature libraries build their UI from the components in `@devconf/design-system`.
  A new UI component goes into `libs/design-system/`.
- **Everything else**, such as change detection or page titles: not decided.

> [!WARNING]
> The agent can ask about a pattern the target state doesn't cover. Answer "not decided". The agent leaves
> that rule out and names it in its summary, and it can list the pattern under a **Not decided**
> heading in the file. If it writes a rule for it anyway, tell it to drop the rule.

<details>
  <summary>The shape of one answer</summary>

One line per pattern: the pattern, standard or legacy, and what new code does. If the target state said
that every route sets a page title, the answer would read:

```text
5. Page titles: every route in app.routes.ts sets a `title`. Standard. New routes set one too.
```

The target state doesn't cover page titles, so if the agent asks about them, you answer "not decided".

</details>

Checkpoint: the agent asked about every pattern group, that is services, forms, the design system, and
everything else, and about the product rules. It ends with a list of the rules it wrote, each next to
your answer, and no rule you didn't give it.

After the slides, [exercise 04b](04b-check-the-context.md) checks what it wrote.
