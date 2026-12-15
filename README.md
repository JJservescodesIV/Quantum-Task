# Quantum Task Orchestrator

A single-file, offline-first task orchestrator: Eisenhower matrix lanes, drag-and-drop
board, natural-language quick add, focus bubbles, recurring tasks, analytics, and a
command palette — all in one `index.html` with no dependencies or build step.

## Running it

Open `index.html` in any modern browser. Everything (data, theme, view) is stored in
`localStorage` — nothing leaves your machine.

## Files

- `index.html` — the current app. The original v3 remains available in git history
  (commit `2f97c23`, `quantum-task-orchestrator-v3.html`).

## v4 highlights

- Cosmic redesign: dark neon theme (cyan/magenta glows), floating particle field,
  glass surfaces, centered header with top tab navigation (defaults to dark,
  light theme included; system-aware).
- Mobile-first top layout: tabs sit directly above the content, filter rows
  scroll horizontally, board columns take most of the viewport.
- Natural-language quick add — type things like
  `Pay rent friday ~30m #home !high` or `Standup every weekday @work`.
- Drag-and-drop across board lanes and matrix quadrants (with ordering).
- Command palette (`⌘K` / `Ctrl+K`) for navigation, search, and actions.
- Undo for destructive actions (`Ctrl+Z`) plus toast undo buttons.
- Live task drawer with inline subtasks, tags, recurrence, and auto-save.
- Dashboard with KPIs, Today's Focus, streaks, and a priority snapshot.
- Analytics with a 14-day completion sparkline and lane/status/bubble breakdowns.
- Automatic migration of v3 `localStorage` data on first run; JSON import/export
  remains compatible in both directions.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `⌘K` / `Ctrl+K` | Command palette |
| `N` | New task |
| `/` | Search |
| `Ctrl+Z` | Undo |
| `T` | Toggle theme |
| `Esc` | Close overlay |
