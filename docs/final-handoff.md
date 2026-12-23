# Project Pulse final handoff

Project Pulse is a static dashboard for Mona's team. It shows each project's name, owner, status, priority, and recent activity. A team of custom agents built it, and all git operations stayed under the learner's control.

## Agent team

| Agent | Role in this build |
| --- | --- |
| Orchestrator | Coordinated the build through the GitHub Copilot CLI in a Codespace. It split the work into phases, gave each agent an explicit file scope, and checked the integrated result. |
| Planner | Wrote `docs/project-pulse-plan.md`, which covers file assignments, the class-name and data-schema contracts, edge cases, validation expectations, and open questions. |
| Designer | Owned `app/styles.css` and reviewed accessibility (contrast, focus visibility, non-color cues, reduced motion, forced colors). |
| Coder | Owned `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`, and ran validation. |

The Designer and Coder built in parallel because their file scopes didn't overlap. The shared class-name contract in the plan kept their work compatible.

## Delivered files

| Path | Contents |
| --- | --- |
| `app/index.html` | The dashboard page: header, per-status summary counts, a live status region, and an inline script. The script fetches `project-data.json`, renders one `.project-card` per project in data-file order, and shows loading, empty, and error messages. |
| `app/styles.css` | Design tokens with an optional dark theme, a responsive card grid, rounded and shadowed cards, status and priority badges with non-color cues, and guards for reduced motion, forced colors, and print. |
| `app/project-data.json` | Sample data under a top-level `projects` array. It has 6 fictional projects, each with `name`, `owner`, `status`, `recentActivity`, and `priority`, plus an optional `summary`. One entry uses very long text to test wrapping. |
| `.vscode/launch.json` | A single `node-terminal` launch configuration named "Run Project Pulse Dashboard", with `cwd` set to `${workspaceFolder}/app`. |

## How to run

1. In VS Code, open **Run and Debug**.
2. Choose **Run Project Pulse Dashboard** and press play.
3. The configuration serves `app/` with `python3 -m http.server 5500`. Once the server is ready, it opens `http://localhost:%s/index.html` (`%s` becomes `5500`).
4. Stop the debug session when you're done.

## Dashboard validation results

I ran these checks on the committed files without changing them.

| Check | Result |
| --- | --- |
| `python3 -m json.tool app/project-data.json` | Pass |
| `python3 -m json.tool .vscode/launch.json` | Pass |
| Schema: top-level `projects` key; every project has `name`, `owner`, `status`, `recentActivity`, `priority` | Pass (6 projects) |
| `.github/workflows/3-step.yml`: all four app files exist | Pass |
| 3-step text checks on `app/index.html` (`Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`) | Pass |
| 3-step text checks on `app/styles.css` (`.dashboard`, `.project-card`, `border-radius`, `box-shadow`) | Pass |
| 3-step text checks on `app/project-data.json` (`projects`, `name`, `owner`, `status`, `recentActivity`, `priority`) | Pass |
| 3-step text checks on `.vscode/launch.json` (`Run Project Pulse Dashboard`, `index.html`) | Pass |
| Smoke test with `python3 -m http.server 5500` from `app/`: `index.html` returns 200 | Pass |
| Smoke test: `styles.css` returns 200 | Pass |
| Smoke test: `project-data.json` returns 200 | Pass |
| Server stopped after the smoke test | Pass |

## Team handoff notes

### Remaining manual checks

- **Real-browser visual check:** launch the configuration and confirm the header and styled cards appear. Also confirm the grid shows one column when narrow and several when wide, there's no horizontal scroll at 360px, and keyboard focus is visible.
- **Screen-reader pass:** confirm that the card headings, status and priority badges, summary counts, and loading and error messages are announced correctly.

### Known limitations

- Port 5500 conflicts with the Live Server extension's default port. Stop Live Server before launching, or the server won't start.
- Opening `index.html` directly via `file://` can't fetch the data, so the page shows an error message. Use the launch configuration instead.

### Open questions from the plan that are still open

- **Extra fields:** is the optional `summary` enough, or should there also be a `lastUpdated` date?
- **Status vocabulary:** are `on-track`, `at-risk`, `blocked`, and `completed` the right terms for Mona's team?
- **Launch debug type:** confirm that `node-terminal` is acceptable rather than a Python-extension fallback.
- **Sample data:** the data is fictional and Octocat-themed. Does Mona's team have real projects to list instead?

The build already settled the plan's other questions. Cards keep data-file order, per-status summary counts are shown, dark mode follows the OS setting, and this document notes the port 5500 conflict.
