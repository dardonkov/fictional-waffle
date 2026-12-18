# Project Pulse Implementation Plan

## Goal

Create a lightweight, polished static dashboard for contributors that shows active projects, owners, status, recent activity, priority or risk, and concise contributor-friendly summaries. The delivered app must live in `app/` and open directly to `app/index.html` through the VS Code **Run Project Pulse Dashboard** launch configuration.

## Implementation phases

1. **Establish the data contract**
   - Confirm a top-level `projects` array and use `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.
   - Define the HTML/CSS hooks that the integration will rely on: `.dashboard`, `.project-card`, status badges, and priority treatment.

2. **Create the dashboard shell and sample data**
   - Coder creates `app/index.html` with the exact title “Project Pulse”, semantic page structure, dashboard and project-card hooks, and client-side rendering that references `app/project-data.json`.
   - Coder creates `app/project-data.json` with representative projects and valid values for all required fields.

3. **Apply the visual system**
   - Designer creates `app/styles.css` for the layout, cards, badges, priority cues, readable typography and spacing, shadows, rounded corners, responsive behavior, and accessible contrast.
   - Designer supplies deterministic `.dashboard` and `.project-card` selectors and keeps controls and text usable at narrow widths.

4. **Add runnable preview support**
   - Coder creates strict JSON `.vscode/launch.json`, with name **Run Project Pulse Dashboard**, working directory `${workspaceFolder}/app`, command `python3 -m http.server 5500`, and a `serverReadyAction` that opens `http://localhost:%s/index.html`.

5. **Integrate and validate**
   - Orchestrator reviews the complete app and launch configuration, checks file ownership and data/UI consistency, and confirms the dashboard opens without a directory listing.

## File assignments

- `app/index.html` — Coder: page structure, exact Project Pulse title, `styles.css` link, `project-data.json` loading, project-card markup, and explicit rendering of status, recent activity, and priority.
- `app/styles.css` — Designer: all dashboard styling and responsive behavior using `.dashboard`, `.project-card`, border-radius, shadow, badge, and priority conventions.
- `app/project-data.json` — Coder: strict JSON containing `{"projects":[...]}`; every project contains `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` — Coder: strict launch JSON named **Run Project Pulse Dashboard**; run from `app/` on port 5500 and open `index.html` through `http://localhost:%s/index.html`.

## Designer responsibilities

- Define information hierarchy and a clear first-view Project Pulse dashboard.
- Create polished project cards, status badges, visible priority or risk treatment, and readable spacing.
- Ensure responsive layout, semantic visual states, keyboard-safe markup, sufficient contrast, and no reliance on color alone.
- Use deterministic CSS hooks and report design tradeoffs and validation recommendations.
- Modify only `app/styles.css`; coordinate markup hooks with the Coder without changing Coder-owned files.

## Coder responsibilities

- Implement Coder-owned files only: `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
- Keep JavaScript simple and deterministic, validate fetched data, and render project cards with explicit status, recent activity, and priority values.
- Use `.dashboard` and `.project-card` hooks expected by the Designer.
- Create strict JSON with no comments in `.vscode/launch.json`, set `cwd` to `${workspaceFolder}/app`, and ensure the preview targets `/index.html`.
- Run available validation and report errors or remaining risks.

## Dependencies

- `app/index.html` depends on the agreed project-data field names and `app/project-data.json`.
- `app/styles.css` depends on the final HTML class and section structure, especially `.dashboard` and `.project-card`.
- `.vscode/launch.json` depends on the app being under `app/` and on `app/index.html` existing.
- Integration validation depends on completed HTML, CSS, data, and launch files.

## Parallel work

- After the data contract and markup hooks are agreed, Designer may create `app/styles.css` in parallel with Coder work on `app/project-data.json` and `.vscode/launch.json`.
- Coder may also prepare `app/index.html` concurrently with final CSS work because file ownership does not overlap.
- Parallel work must stop before integration if markup-hook or field-name decisions change.

## Sequential work

- Define required fields and HTML/CSS hooks before rendering and styling begin.
- Complete `app/project-data.json` before final fetch/render behavior is integrated in `app/index.html`.
- Complete app files before launch or integration validation.
- Review and correct one shared contract issue at a time when HTML, JSON, or CSS disagree.
- The Orchestrator performs final integration review only after implementation phases complete.

## Edge cases

- Empty or malformed `project-data.json`; show an explicit, user-readable state rather than silently leaving a blank dashboard.
- Fetch failure under preview or browser security; keep the error informative and distinguish it from a valid empty project list.
- Missing, null, duplicate, or unexpected status/priority values; normalize display safely and avoid losing required project fields.
- Long project names, owner names, activity text, or summaries; prevent overflow and preserve card readability.
- Narrow screens, zoomed layouts, and high-contrast or keyboard-only use; maintain a responsive, accessible presentation.
- Status and priority must not depend on color alone; use text badges and clear labels.
- Launch port conflict or server startup failure; report it clearly and verify port 5500 is free before retrying.

## Validation expectations

- Parse `app/project-data.json` and `.vscode/launch.json` with JSON validators; no comments or syntax errors are allowed.
- Confirm `app/index.html` contains the exact title “Project Pulse”, links `styles.css`, references `project-data.json`, and renders `.project-card` elements.
- Confirm every rendered project exposes its name, owner, status, recent activity, and priority.
- Confirm `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow` styling.
- Start the server with `python3 -m http.server 5500` from `${workspaceFolder}/app` and verify **Run Project Pulse Dashboard** opens `http://localhost:<port>/index.html`, not a directory listing.
- Verify desktop and narrow-width layouts, accessible contrast, readable text, and explicit empty/error states.
- Confirm no staging, commit, or push occurs as part of planning or implementation unless the learner separately requests it.
