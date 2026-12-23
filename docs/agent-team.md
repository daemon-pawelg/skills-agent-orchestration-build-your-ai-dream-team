# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a team of custom agents that will build Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks the request into phases, delegates to Planner, Coder, and Designer with explicit file scopes, runs work in parallel only when scopes don't overlap, and verifies the integrated result. It does not implement anything itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repo and docs, then returns an ordered plan with file assignments, dependencies, parallel vs. sequential work, edge cases, and validation expectations. It does not write code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements the logic and any assigned support files (such as `.vscode/launch.json` with `cwd` set to `${workspaceFolder}/app`), favoring clear, explicit, testable code, and validates before reporting. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, information hierarchy, and responsive visual design, including project cards, status badges, priority treatment, and `.dashboard` / `.project-card` CSS hooks. | `.github/agents/designer.agent.md` |

All agents are told not to stage, commit, or push; git operations stay under my control through Copilot CLI prompts.
Orchestrator, Planner, Coder, and Designer.
The model assigned to each agent.
The responsibility of each agent.
The .github/agents/ file for each agent.
How the team will work together to build Project Pulse.