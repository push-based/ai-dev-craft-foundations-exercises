# Exercises

Hands-on exercises for the **AI-Assisted Development Foundations** workshop. Do them in order: each one starts from the state the previous one left. Most exercises longer than 15 minutes are split into parts, one file each, with slides between them, so `04a` and `04b` are the 2 parts of exercise 04.

| # | Exercise | Module | You'll learn |
| --- | --- | --- | --- |
| 00a | [Set up your agent](00a-set-up-your-agent.md) | 1 | Serve the app, open it in your agent, and pick a mid-tier model |
| 00b | [Write `AGENTS.md`](00b-write-agents-md.md) | 1 | Write the 2 workshop rules, and check that the agent loads them |
| 01 | [Advice or control](01-advice-or-control.md) | 1 | What a rule in `AGENTS.md` stops, what a deny rule stops, and where your tool's deny rule ends |
| 02a | [Run the ticket without a plan](02a-start-the-run.md) | 2 | Start the agent on a product owner's ticket alone, and let it build on its own |
| 02b | [Trace the agent's decisions](02b-trace-the-decisions.md) | 2 | Find which decisions came from the repository and which the agent made without asking |
| 03a | [Plan first](03a-plan-first.md) | 2 | Plan the same feature, answer the agent's questions yourself, review the plan before any code, and commit the build |
| 03b | [Compare the 2 runs](03b-compare-the-runs.md) | 2 | Compare the plan-first build with the run without a plan |
| 04a | [Gather the context](04a-gather-the-context.md) | 3 | Connect the Nx and Chrome DevTools MCP servers, and let a skill interview you and write the context files |
| 04b | [Check the context](04b-check-the-context.md) | 3 | Read what the skill wrote, and test that a fresh session uses it |
| 05 | [Build a skill from your candidate list](05-build-a-skill.md) | 3 | Let the agent draft a skill, review it and write its traps, and check one run against its **Verification** table |
| 06a | [Verify your personal schedule](06a-run-the-verifier.md) | 4 | Create a verifier sub-agent, and start it on the personal schedule |
| 06b | [Decide each finding](06b-decide-each-finding.md) | 4 | Act on the verifier's report by each finding's class |
| 07a | [Take your schedule with you](07a-write-the-spec.md) | 4 | Turn a ticket into a spec, a design, and tasks, and review them before any code |
| 07b | [One task per session](07b-one-task-per-session.md) | 4 | Run every task in a fresh session until the increment works, and start the verifier on the whole change |
| 07c | [Verify against the spec](07c-verify-against-the-spec.md) | 4 | Act on the verifier's report against the spec |

The app throughout is **DevConf 22**, a conference manager: a sessions list and detail, a speakers list, and a multi-step talk-submission form. Data is served as static JSON from `public/api/`.

Start with [00a Set up your agent](00a-set-up-your-agent.md).
