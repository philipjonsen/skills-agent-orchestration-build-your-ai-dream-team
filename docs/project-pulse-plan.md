# Project Pulse implementation plan

## Goal

Build a lightweight, polished static dashboard that helps contributors see active projects, owners, status, recent activity, and priority or risk at a glance. Follow `.github/project-pulse-brief.md` and the design and implementation guidance in `.github/agents/`.

## Implementation phases and file assignments

### 1. Agree on the interface

- **Orchestrator** asks the Planner to coordinate the work, confirms the project brief, and gives each specialist an explicit file scope.
- **Planner** confirms the data contract (`projects` array with `name`, `owner`, `status`, `recentActivity`, and `priority`) and the shared CSS hooks before implementation.
- **Files:** none.

### 2. Build the dashboard in parallel

- **Designer — `app/styles.css`:** define a polished, responsive visual system for `.dashboard` and `.project-card`; make status and priority easy to distinguish; use readable spacing, contrast, rounded corners, and shadows; account for keyboard focus and reduced-width layouts.
- **Coder — `app/project-data.json`:** create a top-level `projects` array with several realistic contributor-friendly project records and every required field.
- **Coder — `app/index.html`:** create a semantic page titled “Project Pulse,” link `styles.css`, load `project-data.json`, and render the projects as visible cards with name, owner, status, recent activity, and priority. Keep rendering logic in the page so no unassigned application file is needed.
- **Parallel decision:** Designer and Coder may work concurrently after agreeing on `.dashboard`, `.project-card`, and the project data fields. Their file scopes do not overlap.

### 3. Add a runnable preview

- **Coder — `.vscode/launch.json`:** add a strict-JSON launch configuration named `Run Project Pulse Dashboard`. Run `python3 -m http.server 5500` with the working directory `${workspaceFolder}/app`; configure `serverReadyAction` to open `http://localhost:%s/index.html`.
- **Dependency:** configure this after agreeing on the app directory and the `index.html` entry point. Serving `app/` avoids a directory listing and lets the page fetch its JSON over HTTP.

### 4. Integrate and validate

- **Orchestrator:** review the integrated output against the brief, resolve any interface mismatches, and report what is ready.
- **Dependencies:** `project-data.json` defines the record shape used by `index.html`; `index.html` references the CSS hooks supplied by `styles.css`; the launch configuration depends on the app directory and page entry point.
- **Validation:** parse `app/project-data.json` and `.vscode/launch.json`; confirm required fields and assets are referenced; run the `Run Project Pulse Dashboard` configuration and verify the browser opens the dashboard, displays multiple project cards and all required values, and does not show a directory listing or browser-console errors. Check keyboard focus, readable contrast, and a narrow viewport.

## Risks and edge cases

- Opening `index.html` directly with `file://` can prevent fetching JSON; validate through the configured local HTTP server.
- Keep status and priority labels understandable without relying on color alone.
- Handle an empty or unavailable project list with a clear message instead of a blank page.
- If port 5500 is already occupied, report the conflict and stop the existing preview before retrying.

## Open questions

None for the initial implementation; the Project Pulse brief and Step 3 requirements define the scope, fields, and preview behavior.
