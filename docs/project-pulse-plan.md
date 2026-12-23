# Project Pulse implementation plan

## Summary

Project Pulse is a small static dashboard for Mona's team. It shows one card per project with the project name, owner, status, recent activity, priority, and a short summary. Status and priority appear as badges. The app has three files in `app/` (`app/index.html`, `app/styles.css`, `app/project-data.json`). A VS Code launch configuration in `.vscode/launch.json`, named **Run Project Pulse Dashboard**, serves `app/` with `python3 -m http.server 5500` and opens `http://localhost:%s/index.html`, so the learner sees the dashboard rather than a directory listing.

Two specialists do the work, and the Orchestrator coordinates them:

- **Designer** owns the visual layer: layout, hierarchy, accessibility, badges, and responsive styling.
- **Coder** owns markup and rendering logic, the data file, and the launch tooling.

This plan defines the shared class names and data schema up front. Because both agents work from these fixed contracts and never touch the same file, their build phase can run in parallel.

### Repo findings that shaped this plan

- `.github/project-pulse-brief.md` sets the required files, the top-level `projects` array, the required fields (`name`, `owner`, `status`, `recentActivity`, `priority`), the launch name, and the rule that the launch opens `index.html` instead of a directory listing.
- `.github/steps/3-step.md` lists further requirements:
  - the exact title "Project Pulse"
  - `index.html` must reference `styles.css` and `project-data.json`
  - a `project-card` class
  - `.dashboard` and `.project-card` selectors
  - `border-radius` and `box-shadow`
  - strict-JSON `launch.json`
  - `python3 -m http.server 5500`
  - a `serverReadyAction` that opens `http://localhost:%s/index.html`
- `.github/workflows/3-step.yml` checks for literal text. `app/index.html` must contain `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, and `priority`. `app/styles.css` must contain `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`. `app/project-data.json` and `.vscode/launch.json` must pass `python3 -m json.tool`. `launch.json` must contain `Run Project Pulse Dashboard` and `index.html`.
- `.github/agents/coder.agent.md` says launch JSON must be strict JSON with no comments and use `cwd` `${workspaceFolder}/app`. `.github/agents/designer.agent.md` asks for the `.dashboard` and `.project-card` hooks, rounded corners, shadows, and a polished look.
- `app/` is empty today. `.vscode/` only has `tasks.json`, which must stay untouched. There is no build system, package manager, or test framework, so the app is plain HTML, CSS, and JS with no dependencies.
- The devcontainer uses `mcr.microsoft.com/devcontainers/universal:2`, which includes `python3` and Node. It does not add the Python VS Code extension, so the launch config should use a debug type built into VS Code (`node-terminal`) rather than `debugpy`.
- Tool limits: Designer has no `execute` tool and cannot run commands. Coder has `execute` and will run all command-line checks. Orchestrator only reads and delegates.

---

## File assignments

| File | Owner agent | Purpose |
| --- | --- | --- |
| `app/index.html` | **Coder** | Page structure, exact title "Project Pulse", `<link>` to `styles.css`, inline script that fetches `project-data.json` and renders one `.project-card` per project showing `name`, `owner`, `status`, `recentActivity`, `priority` (and `summary`), plus loading, empty, and error states. Uses the class names in the contract below. |
| `app/styles.css` | **Designer** | All visual styling: `.dashboard` layout, responsive card grid, `.project-card` with `border-radius` and `box-shadow`, status and priority badge variants, typography, spacing, focus states, reduced motion, and message states. |
| `app/project-data.json` | **Coder** | Sample data: top-level `projects` array whose entries follow the schema below and together cover every status and priority value. |
| `.vscode/launch.json` | **Coder** | Strict JSON (no comments) launch config named "Run Project Pulse Dashboard". It runs `python3 -m http.server 5500` with `cwd` `${workspaceFolder}/app` and uses `serverReadyAction` to open `http://localhost:%s/index.html`. |

Each file has exactly one owner. Non-owners may read a file and suggest changes to it, but must not edit it. Out of scope for both agents: `.vscode/tasks.json`, `.devcontainer/**`, `.github/**`, `scripts/**`, `docs/**` (the Orchestrator handles the docs), and any extra files such as `app/app.js`, because the workflow checks look for the field names inside `app/index.html`.

---

## Designer responsibilities

Owns `app/styles.css`. Advises on the markup in `app/index.html` but does not edit it.

1. **Layout and hierarchy**
   - `.dashboard` is the page container: centered, max-width around 1200px, comfortable side padding.
   - The header has a prominent "Project Pulse" title, a short subtitle, and an optional row of summary counts.
   - `.project-grid` is a responsive CSS grid using `repeat(auto-fill, minmax(~280px, 1fr))`, giving one column on phones and several on desktop.
2. **Project cards**
   - `.project-card` has a surface background, `border-radius`, a subtle `box-shadow`, padding, and a clear internal order: name, then owner, then badges, then summary, then recent activity.
   - A priority accent, such as a colored left border, comes from the `.project-card--priority-{high|medium|low}` modifiers.
3. **Badges**
   - `.status-badge` and `.priority-badge` are pill-shaped and always show text, so meaning is never carried by color alone.
   - Each modifier in the contract (including `--unknown`) gets its own color, and every combination must reach WCAG AA contrast (4.5:1 for normal text).
4. **States**: style `.dashboard-message` plus its `--loading`, `--empty`, and `--error` modifiers so they are visible, readable, and clearly not project cards.
5. **Accessibility and polish**
   - Visible `:focus-visible` styles.
   - Readable base size (at least 16px) and line-height (about 1.5).
   - Long names and activity text wrap via `overflow-wrap: anywhere`.
   - A `prefers-reduced-motion` guard for any hover or transition effects.
   - Optionally, `prefers-color-scheme` support.
6. **Markup review (Phase 3)**: read Coder's `app/index.html` and give Coder a list of needed changes covering semantics, heading order, landmarks, list semantics, `aria-live`, and class usage.
7. **Report**: design decisions, tradeoffs (for example, CSS custom properties for the palette and grid vs. flex), files touched, and recommended visual checks.

## Coder responsibilities

Owns `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Runs all command-line validation.

1. **`app/project-data.json`**
   - Strict JSON with top-level `{ "projects": [ ... ] }`.
   - 5–6 projects that follow the schema, cover every status value (`on-track`, `at-risk`, `blocked`, `completed`) and every priority value (`high`, `medium`, `low`), and include at least one long name or activity string to test wrapping.
2. **`app/index.html`**
   - `<!DOCTYPE html>`, `<html lang="en">`, UTF-8 meta, viewport meta, `<title>Project Pulse</title>`, and `<link rel="stylesheet" href="styles.css">`.
   - Uses the class names from the contract.
   - An inline `<script>` (no external JS file) that:
     - calls `fetch("project-data.json", { cache: "no-store" })`
     - checks `response.ok`
     - parses the JSON and checks that `projects` is an array
     - renders each project into an `<li class="project-card ...">` holding an `<article>`, using `textContent` (never `innerHTML` with data) so data cannot inject markup
     - shows `status`, `recentActivity`, `priority`, `owner`, `name`, and `summary` when present
   - Maps enum values to display labels ("On track", "At risk", "Blocked", "Completed"; "High", "Medium", "Low"). Unrecognized values get the `--unknown` modifier and show the raw value.
   - Missing required fields display a fallback such as "Not provided", and the rest of the page keeps rendering.
   - Loading, empty, and error messages go in a `role="status"` / `aria-live="polite"` region.
   - The error message tells the user to start the page with **Run Project Pulse Dashboard**, because `fetch` fails when the page is opened via `file://`.
   - A `<noscript>` message.
   - The field names `status`, `recentActivity`, and `priority` appear literally in the script, which satisfies the workflow text checks.
3. **`.vscode/launch.json`**: strict JSON per the launch contract below. Do not modify `.vscode/tasks.json`.
4. **Validation**: run every command-line check in the validation section and report results and remaining risks.
5. **Phase 3**: apply the markup changes Designer recommends to `app/index.html`.

---

## Ordered implementation steps / phases

### Phase 0: Lock the contracts (Orchestrator, no file edits)

- Pass the **class-name contract** and **data schema contract** (below) word for word to both Designer and Coder.
- Confirm file ownership from the table above.

### Phase 1: Parallel build (Designer ∥ Coder)

| Track | Agent | Files | Ordered tasks |
| --- | --- | --- | --- |
| A | Designer | `app/styles.css` | 1. Palette and typography tokens (CSS custom properties). 2. `.dashboard`, header, and `.project-grid` layout. 3. `.project-card` (with `border-radius` and `box-shadow`) and priority modifiers. 4. `.status-badge--*` and `.priority-badge--*`. 5. `.dashboard-message--*` states. 6. Responsive, focus, and reduced-motion rules. |
| B | Coder | `app/project-data.json` → `app/index.html` → `.vscode/launch.json` | 1. Write `app/project-data.json` first, since the rendering is built against it. 2. Write `app/index.html` (markup plus inline render script). 3. Write `.vscode/launch.json`. 4. Run JSON and text-presence checks plus a local HTTP smoke test. |

Within track B the order is fixed: data, then HTML, then launch config.

### Phase 2: Integration check (Orchestrator)

- Orchestrator reads all four files and confirms:
  - every class name used in `index.html` is styled in `styles.css`
  - every modifier the CSS expects can actually be produced by the JS mapping
  - the data values match the schema enums
- Any mismatches are assigned to the file's owner.

### Phase 3: Accessibility and markup review (sequential: Designer, then Coder)

1. Designer reads `app/index.html` and returns a list of recommended markup and ARIA fixes. Designer edits nothing outside `app/styles.css`, and may refine `app/styles.css` in this step.
2. Coder applies the accepted fixes to `app/index.html`.

### Phase 4: Final validation (Coder runs the checks; Orchestrator reports)

- Coder runs the full validation checklist below and reports pass or fail for each item.
- The learner (or Orchestrator, via the learner) runs **Run Project Pulse Dashboard** and visually confirms the result.
- Orchestrator summarizes. The final handoff in `docs/final-handoff.md` belongs to Step 4, not this plan.

---

## Dependencies between steps/files

### Class-name contract (shared by `app/index.html` ↔ `app/styles.css`)

| Element | Class(es) | Notes |
| --- | --- | --- |
| Page container | `<main class="dashboard">` | Required hook `.dashboard` |
| Header | `<header class="dashboard-header">` | |
| Title | `<h1 class="dashboard-title">Project Pulse</h1>` | Exact text "Project Pulse" |
| Subtitle | `<p class="dashboard-subtitle">` | |
| Summary counts (optional) | `.dashboard-summary`, `.summary-stat`, `.summary-stat__value`, `.summary-stat__label` | Counts per status |
| Status/message region | `.dashboard-message` + `--loading` / `--empty` / `--error` | `role="status"`, `aria-live="polite"` |
| Card list | `<ul class="project-grid" role="list">` | |
| Card | `<li class="project-card project-card--priority-{high\|medium\|low\|unknown}">` holding an `<article>` | Required hook `.project-card` |
| Card header | `.project-card__header` | |
| Name | `<h2 class="project-card__name">` | |
| Owner | `.project-card__owner` | |
| Badges row | `.project-card__badges` | |
| Status badge | `.status-badge` + `.status-badge--{on-track\|at-risk\|blocked\|completed\|unknown}` | Text label always shown |
| Priority badge | `.priority-badge` + `.priority-badge--{high\|medium\|low\|unknown}` | Text label always shown, e.g. "High priority" |
| Summary | `.project-card__summary` | Shown only when `summary` exists |
| Recent activity | `.project-card__activity` (label + text) | |

### Data schema contract (`app/project-data.json` ↔ `app/index.html`)

```
{
  "projects": [
    {
      "name":           string, required, non-empty
      "owner":          string, required (display name or @handle)
      "status":         required enum: "on-track" | "at-risk" | "blocked" | "completed"
      "recentActivity": string, required, one sentence
      "priority":       required enum: "high" | "medium" | "low"
      "summary":        string, optional, one short contributor-friendly sentence
    }
  ]
}
```

The Coder must keep the five required field names spelled exactly as shown, including the case of `recentActivity`.

### Launch contract (`.vscode/launch.json` → `app/`)

| Key | Value |
| --- | --- |
| `version` | `"0.2.0"` |
| `configurations[0].name` | `"Run Project Pulse Dashboard"` |
| `configurations[0].type` / `request` | `"node-terminal"` / `"launch"` (built into VS Code, no extra extension) |
| `configurations[0].command` | `"python3 -m http.server 5500"` |
| `configurations[0].cwd` | `"${workspaceFolder}/app"` |
| `serverReadyAction.pattern` | A regex that captures the port from Python's startup line, e.g. `"port ([0-9]+)"`. It must match both `Serving HTTP on 0.0.0.0 port 5500` and `Serving HTTP on :: port 5500`. |
| `serverReadyAction.uriFormat` | `"http://localhost:%s/index.html"` |
| `serverReadyAction.action` | `"openExternally"` |

### Step and file dependencies

- `app/index.html` render logic **depends on** the data schema contract. The Coder writes `app/project-data.json` first.
- `app/styles.css` **depends on** the class-name contract only, not on the finished HTML.
- `.vscode/launch.json` **depends on** `app/index.html` existing at `app/` root, which the launch opens.
- Phase 2 depends on both Phase 1 tracks finishing. Phase 3 depends on Phase 2. Phase 4 depends on Phase 3.

---

## Parallel work decisions

- **Parallel: Phase 1 Track A (Designer → `app/styles.css`) ∥ Track B (Coder → data, HTML, launch).**
  - The file scopes don't overlap; each file has one owner.
  - The only coupling is the class names and badge modifier values, and Phase 0 fixes those before work starts. Neither track needs the other's output to begin.
- **Sequential within Track B: `app/project-data.json`, then `app/index.html`, then `.vscode/launch.json`.**
  - The render code depends on the data shape.
  - The launch smoke test needs the page and data to exist.
  - One agent owns all three, so this costs no parallelism.
- **Sequential: Phase 2 integration check after both tracks.** It compares the outputs of both tracks.
- **Sequential: Phase 3 (Designer reviews, then Coder edits `app/index.html`).**
  - Designer's review depends on Coder's finished markup.
  - Only Coder may edit `app/index.html`, so the two agents must not run at the same time against that file.
  - If Designer needs CSS tweaks in the same phase, they can run alongside Coder's HTML edits, but only if no class names change. If a class name changes, update the contract first, then let both proceed.
- **Sequential: Phase 4 validation last.** It must check the final integrated state.
- **Not parallelized: Designer editing `app/index.html`.** That would make two agents write one file, which breaks the ownership rule.

---

## Edge cases

| Edge case | Expected handling |
| --- | --- |
| Page opened via `file://` (fetch blocked) | Catch the error. Show `.dashboard-message--error` telling the user to use **Run Project Pulse Dashboard**. No blank page. |
| `project-data.json` missing / HTTP 404 | `response.ok` is false, so show an error message that includes the HTTP status. |
| Malformed JSON | Catch the `response.json()` rejection and show an error. Validation also prevents this. |
| `projects` missing or not an array | Show an error saying the data has an invalid shape. |
| `projects` is empty | Show `.dashboard-message--empty`, e.g. "No projects to show yet." |
| A project missing a required field | Render the card with a "Not provided" fallback for that field. Don't throw. Optionally log a warning to the console. |
| Unknown `status` / `priority` value | Use the `--unknown` modifier with neutral styling and show the raw value as the label. |
| Long names, owners, or activity text | Wrap without overflowing the card (`overflow-wrap: anywhere`). Cards in a row grow to equal height. |
| HTML-like characters in data | Render with `textContent` so no markup is injected. |
| Narrow viewport (≤360px) | One-column grid, no horizontal scroll. |
| Many projects (20+) | Grid wraps naturally. No pagination needed (see Open questions). |
| JavaScript disabled | A `<noscript>` message explains that the dashboard needs JavaScript. |
| Browser caching stale data | `fetch` with `cache: "no-store"`. |
| Color-only meaning | Badges always include text. Contrast is checked against WCAG AA. |
| Port 5500 already in use (e.g. a previous run, or the Live Server extension) | The server fails to start. Fix: stop the other process. Documented as a known limitation, not handled in code. |
| Codespaces port forwarding | `openExternally` on `localhost:5500` relies on Codespaces auto-forwarding. If the browser doesn't open, use the Ports panel. |
| Startup line not seen, so `serverReadyAction` never fires | `node-terminal` runs in a real terminal (line-buffered stdout), so the line appears. The pattern `port ([0-9]+)` covers both the IPv4 and IPv6 forms. |
| Accidental comments or trailing commas in `launch.json` | Not allowed. Must pass `python3 -m json.tool`. |

---

## Validation expectations

The Coder runs the command-line checks from the repo root. The Designer gives the visual checklist, and the learner confirms it by running the dashboard. Each item should be reported as pass or fail.

**JSON validity**

1. `python3 -m json.tool app/project-data.json` exits 0.
2. `python3 -m json.tool .vscode/launch.json` exits 0 (strict JSON, no comments).
3. A Python one-liner loads `app/project-data.json` and confirms:
   - `projects` is a non-empty list
   - every entry has non-empty `name`, `owner`, `status`, `recentActivity`, `priority`
   - `status` and `priority` values are in the enums
   - every status and priority value appears at least once

**Text checks matching `.github/workflows/3-step.yml`** (`grep -F` / `grep -q`)

4. `app/index.html` contains `Project Pulse` (in both `<title>` and `<h1>`), `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, and `priority`.
5. `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
6. `app/project-data.json` contains `projects`, `name`, `owner`, `status`, `recentActivity`, and `priority`.
7. `.vscode/launch.json` contains:
   - `Run Project Pulse Dashboard`
   - `index.html`
   - `python3 -m http.server 5500`
   - `${workspaceFolder}/app`
   - `serverReadyAction`
   - `http://localhost:%s/index.html`

**Contract consistency**

8. Every class in the class-name contract that `app/index.html` emits has a matching selector in `app/styles.css`, including all `--{modifier}` variants.
9. `.vscode/tasks.json` is unchanged, and no files exist outside the four assigned ones (e.g. no `app/app.js`).

**Serving smoke test** (Coder, via `execute`)

10. From `app/`, start `python3 -m http.server 5500` in the background, then:
    - `curl -sf http://localhost:5500/index.html` returns 200 and the output contains `Project Pulse`
    - `curl -sf http://localhost:5500/project-data.json` returns 200 and the body passes `python3 -m json.tool`
    - `curl -sf http://localhost:5500/styles.css` returns 200
    - Then stop the server.

**Launch config and visual checks** (learner, in VS Code)

11. In Run and Debug, select **Run Project Pulse Dashboard** and press play. Confirm:
    - The terminal shows the `Serving HTTP ... port 5500` line.
    - A browser opens `…/index.html` (not a directory listing).
    - The page shows the "Project Pulse" header and one styled card per project, with status and priority badges and recent activity visible.
    - Stop the server afterwards.
12. Designer's checklist:
    - Cards have rounded corners and a shadow.
    - The layout goes to one column on a narrow window and several columns on a wide one.
    - Badges are readable and distinguishable without color.
    - Keyboard focus is visible.
    - No horizontal scrolling at 360px width.
13. Error-path check: temporarily serving with a missing or renamed data file (or opening `index.html` via `file://`) shows the error message instead of a blank page. Restore the file afterwards.

**Note:** don't use `scripts/validate-exercise.sh` to validate the app. It checks the exercise template's integrity, including that learner files are *not* tracked, so it will report failures once these files are committed.

---

## Open questions

1. **Card order:** keep the data-file order (deterministic, the default here), or sort by priority or status?
2. **Extra fields:** is the optional `summary` field enough for the brief's "short contributor-friendly summary", or should there also be a `lastUpdated` date (ISO `YYYY-MM-DD`) shown next to `recentActivity`?
3. **Summary counts:** should the header show per-status counts (`.dashboard-summary`), or would that clutter the first view? The plan treats it as optional for the Designer to decide.
4. **Status vocabulary:** is `on-track` / `at-risk` / `blocked` / `completed` right for Mona's team, or do they use other terms (e.g. "paused", "planning")?
5. **Dark mode:** should `prefers-color-scheme: dark` be supported, or is light mode enough?
6. **Launch debug type:** `node-terminal` is chosen because it is built into VS Code and works without the Python extension. If the learner's environment lacks `js-debug` (very unlikely), a fallback (e.g. `debugpy` with `"module": "http.server"`) would need the Python extension. Confirm `node-terminal` is fine.
7. **Port 5500 conflict:** the step instructions require port 5500, so it is kept even though the Live Server extension also uses it by default. Should the handoff document mention this?
8. **Sample data:** should the project names and owners be fictional (e.g. Mona, Hubot, and other Octocat-themed names), or does Mona's team have real projects to list?