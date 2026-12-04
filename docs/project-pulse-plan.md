# Project Pulse Dashboard Implementation Plan

## Summary

Build Mona's lightweight, static Project Pulse dashboard for contributors. The dashboard should show active projects, owners, status, recent activity, priority/risk, and contributor-friendly summaries in a polished, accessible card layout.

Required outputs:

- `app/index.html`
- `app/styles.css`
- `app/project-data.json`
- `.vscode/launch.json`

No external framework or package dependency is required. The implementation should use native HTML, CSS, browser JavaScript, and Python's built-in HTTP server.

## Agent responsibilities

### Orchestrator

- Coordinate Planner, Coder, and Designer.
- Enforce file ownership and phase dependencies.
- Pass the Planner's decisions to implementation agents.
- Review the integrated dashboard and launch configuration.
- Do not implement application code directly.

### Planner

- Confirm repository conventions and requirements from `.github/project-pulse-brief.md`.
- Define the data schema, UI structure, accessibility expectations, launch behavior, and validation strategy.
- Identify risks such as JSON loading failures, empty project data, malformed data, and directory-listing launches.
- Maintain this plan in `docs/project-pulse-plan.md`.
- Do not modify application files.

### Designer

**Primary file assignment:** `app/styles.css`

- Define the visual hierarchy for the dashboard header, summary area, project grid, and project cards.
- Create polished responsive styling with readable spacing, typography, color contrast, rounded cards, shadows, and status/priority treatments.
- Establish deterministic selectors including `.dashboard` and `.project-card`.
- Define responsive behavior for narrow mobile screens and wider desktop layouts.
- Ensure status and priority are understandable without relying on color alone.
- Review the semantic HTML structure proposed by the Coder for accessibility, but do not modify `app/index.html` unless explicitly reassigned by the Orchestrator.

### Coder

**Primary file assignments:**

- `app/index.html`
- `app/project-data.json`
- `.vscode/launch.json`

- Implement the semantic Project Pulse page and exact title `Project Pulse`.
- Reference `styles.css` and `project-data.json`.
- Load the JSON data and render visible project cards.
- Display each project's `name`, `owner`, `status`, `recentActivity`, and `priority`.
- Handle loading, empty-data, malformed-data, and fetch-failure states explicitly.
- Create valid, strict JSON for the project data.
- Create the VS Code launch configuration named `Run Project Pulse Dashboard`.
- Configure the launch to serve from `app/` with `python3 -m http.server 5500` and open `index.html`.
- Validate the implementation before handing it back to the Orchestrator.

## Ordered implementation steps

### 1. Confirm requirements and establish the implementation contract

**Owner:** Planner, coordinated by Orchestrator  
**File:** `docs/project-pulse-plan.md`

- Confirm the required project fields:
  - `name`
  - `owner`
  - `status`
  - `recentActivity`
  - `priority`
- Confirm that `project-data.json` must contain a top-level `projects` array.
- Confirm that the dashboard is static and has no package manager or build step.
- Define the handoff contract:
  - HTML uses `.dashboard` and `.project-card`.
  - CSS supplies the required layout and visual states.
  - JSON remains data-only.
  - Inline browser JavaScript in `index.html` may fetch and render the JSON because no separate JavaScript file is required.
- Record validation requirements from the repository's exercise workflows.

### 2. Establish the data model and content

**Owner:** Coder  
**File:** `app/project-data.json`

- Create valid JSON with a top-level `projects` array.
- Include several representative active projects so the dashboard demonstrates multiple cards.
- Give every project all five required fields.
- Use concise, contributor-friendly values for status, activity, and priority.
- Keep values suitable for display as text and CSS state labels.
- Ensure there are no comments or trailing commas.

### 3. Define and implement visual styling

**Owner:** Designer  
**File:** `app/styles.css`

- Build the page foundation and dashboard layout.
- Include `.dashboard` and `.project-card`.
- Include `border-radius` and `box-shadow`.
- Style the page background, typography, dashboard header, summary, responsive project grid, card metadata, status badges, priority/risk indicators, activity text, and loading/empty/error states.
- Add responsive breakpoints so cards remain readable on mobile.
- Preserve sufficient color contrast and visible focus styles.
- Avoid relying solely on color to communicate status or priority.

### 4. Implement the semantic dashboard page

**Owner:** Coder  
**File:** `app/index.html`  
**Dependencies:** The data field contract from Step 2 and styling selectors from Step 3

- Add a valid HTML document with:
  - an accessible page title containing `Project Pulse`
  - a main dashboard landmark
  - a clear heading
  - a short contributor-focused description
  - a project summary area
  - a project-card container
- Link `styles.css`.
- Reference `project-data.json`.
- Render project cards with the exact class `project-card`.
- Display visible labels and values for project name, owner, status, recent activity, and priority.
- Use semantic elements and accessible labels.
- Fetch and render the JSON data in the browser.
- Provide deterministic fallback UI for loading, missing or empty `projects`, invalid JSON, and failed fetch.
- Keep the implementation dependency-free and compatible with a static HTTP server.

### 5. Add the VS Code launch configuration

**Owner:** Coder  
**File:** `.vscode/launch.json`  
**Dependency:** `app/index.html` and the required launch behavior

- Create strict JSON with no comments.
- Add a configuration named exactly `Run Project Pulse Dashboard`.
- Set the working directory to `${workspaceFolder}/app`.
- Use `python3 -m http.server 5500`.
- Configure server-ready behavior to open `http://localhost:%s/index.html`.
- Ensure the browser opens the dashboard page rather than the repository or `app/` directory listing.
- Use a deterministic launch configuration compatible with the existing Codespaces setup.

### 6. Integrate and review

**Owner:** Orchestrator  
**Files reviewed:** All four implementation files

- Confirm the HTML class names match the CSS selectors.
- Confirm the HTML data fields match the JSON schema.
- Confirm the JSON path is correct when served from `app/`.
- Confirm the launch working directory, command, port, and URL agree.
- Confirm Designer's visual requirements are represented without changing the data contract.
- Confirm no unassigned files were modified.

### 7. Run validation and manual preview

**Owner:** Coder, verified by Orchestrator  
**Files:** All four implementation files

- Parse `app/project-data.json` with a JSON parser.
- Parse `.vscode/launch.json` with a JSON parser.
- Check required selectors and strings.
- Launch `Run Project Pulse Dashboard` from VS Code.
- Verify the browser opens `index.html`, not a directory listing.
- Verify multiple project cards appear and show name, owner, status, recent activity, and priority.
- Test narrow and desktop viewports.
- Test keyboard focus visibility and basic screen-reader-friendly structure.
- Verify the error state by temporarily simulating unavailable or malformed data without committing temporary changes.

## Dependencies

| Dependency | Required before |
| --- | --- |
| Project brief and repository inspection | All implementation work |
| Data schema agreement | `app/project-data.json` and `app/index.html` |
| CSS selector contract | Final HTML integration |
| `app/index.html` and the `app/` working directory | Launch preview |
| Valid JSON files | Automated validation |
| Integrated application files | Manual browser validation |

There are no npm, framework, bundler, or external runtime dependencies.

## Parallel work decisions

After the Planner establishes the contract, these tasks can run in parallel:

- Designer implements `app/styles.css`.
- Coder creates `app/project-data.json`.
- Coder prepares the semantic structure of `app/index.html` using the agreed selectors.

These tasks have separate primary file ownership. The Coder's final HTML rendering must still be checked against the Designer's selectors before integration.

The following work must remain sequential:

1. Planner requirements and schema contract.
2. Data and styling contract creation.
3. Final `app/index.html` integration with the actual JSON fields and CSS selectors.
4. Creation or verification of `.vscode/launch.json` against the completed app location.
5. Integrated validation and browser preview.

The Orchestrator must not run overlapping Designer and Coder edits on the same file. Any HTML changes requested during visual review should be assigned explicitly to the Coder.

## Risks and edge cases

- `project-data.json` is missing, malformed, or unavailable.
- The JSON exists but has no `projects` array or contains an empty array.
- A project is missing one of the required fields.
- Status or priority values are unexpected or empty.
- Browser fetch fails when the page is opened directly with `file://`; validation must use the HTTP launch configuration.
- The launch configuration serves from the wrong directory.
- The launch opens the server root and shows a directory listing instead of `index.html`.
- Port `5500` is already in use.
- Project cards become unreadable at narrow widths.
- Status and priority rely only on color.
- Low contrast, missing focus styles, or non-semantic markup reduce accessibility.
- JSON comments or trailing commas make automated parsing fail.
- Designer and Coder accidentally edit the same file, creating ownership conflicts.

## Validation expectations

### Static checks

- `app/index.html` exists.
- `app/styles.css` exists.
- `app/project-data.json` exists.
- `.vscode/launch.json` exists.
- `app/index.html` contains `Project Pulse`.
- `app/index.html` references `styles.css` and `project-data.json`.
- `app/index.html` contains `project-card`, `status`, `recentActivity`, and `priority`.
- `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`.
- `app/project-data.json` parses successfully and contains `projects`, `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` parses successfully and contains `Run Project Pulse Dashboard` and `index.html`.

### Runtime checks

- The launch configuration starts `python3 -m http.server 5500`.
- The working directory is `${workspaceFolder}/app`.
- The browser opens `http://localhost:%s/index.html`.
- The dashboard renders project cards from the JSON data.
- Loading, empty, malformed-data, and fetch-error states are understandable.
- The layout works on mobile and desktop widths.
- Keyboard focus and text contrast are acceptable.

### Repository checks

- Run the repository's existing `scripts/validate-exercise.sh` where applicable.
- Treat the repository's Step 2 and Step 3 workflow checks as required content expectations.
- Do not rely solely on keyphrase checks; perform JSON parsing and manual browser validation as well.
- Do not stage, commit, or push changes as part of this implementation plan; git operations remain under learner control.
