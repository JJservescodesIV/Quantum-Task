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

## User's guide

### The basics in 60 seconds

1. **Add a task** — click **New Task** (or press `N`) and fill in the drawer, or just
   type into the quick-add bar at the top and press Enter.
2. **Triage it** — open the **Board** and drag the card into the lane it belongs in.
3. **Work it** — check cards off from anywhere (Dashboard, Board, Planner) with the
   round check button, or open a card to work through subtasks.
4. **Review** — the **Dashboard** shows what needs you today; **Analytics** shows how
   you've been doing.

### Quick add (natural language)

The quick-add bar parses extra details out of plain text — type them in any order:

| You type | It becomes |
| --- | --- |
| `today`, `tomorrow`, `friday`, `next week`, `in 3 days`, `2026-01-05` | Due date |
| `~30m`, `~2h`, `45 min` | Time estimate |
| `#home`, `#sprint` | Tags |
| `@work` | Assigns to a Bubble (creates it if the name is new) |
| `!high` / `!1`, `!med` / `!3`, `!low` / `!4` | Priority lane (Do First / Schedule / Eliminate) |
| `every day`, `every week`, `every month`, `daily`, `weekly`, `monthly` | Repeats |

Everything left over becomes the title. A live preview of the parsed details appears
under the bar while you type. Example:

```
Pay rent friday ~30m #home !high
```
→ "Pay rent", due Friday, 30-minute estimate, `#home` tag, in the Do First lane.

### The six views

- **Dashboard** — your daily home base: KPI cards (open tasks, due today, overdue,
  streak, completion rate, focus time left), a *Today's Focus* list (overdue and
  in-progress work), *Coming Up*, and a priority snapshot of the four lanes.
- **Board** — a kanban board with one column per lane. Drag cards between lanes to
  re-prioritize (and reorder within a lane). Add custom lanes with the **+ Lane**
  button; core priority lanes can't be removed.
- **Planner** — two modes:
  - *Matrix*: the Eisenhower grid (Urgent/Important). Drag chips between quadrants to
    re-triage.
  - *Timeline*: everything with a due date, grouped into Overdue / Today / This week /
    Later / No date.
- **Tasks** — your full inventory with filters (lane, bubble, status), sorting, and
  inline actions (edit, archive, delete).
- **Analytics** — a 14-day completion sparkline, lane/status/bubble distribution, and
  efficiency signals (estimated effort, average subtasks, streak).
- **Archive** — cold storage. Archived tasks can be restored or deleted permanently;
  nothing here counts toward your active workload.

### The four priority lanes

Tasks live in one of four Eisenhower lanes (plus any custom lanes you add):

| Lane | Meaning |
| --- | --- |
| 🔴 **Do First** | Urgent *and* important — act now |
| 🟠 **Delegate** | Urgent, but someone else can own it |
| 🔵 **Schedule** | Important, not urgent — time-block it (default for quick adds) |
| ⚪ **Eliminate** | Neither urgent nor important — drop, automate, or defer |

### Bubbles

Bubbles are colored groups for projects, clients, or life areas (e.g. *Deep Work*,
*Clients*, *Home*). Create them from the Dashboard, the bubble chip row on the Board or
Tasks views, or on the fly with `@name` in quick add. Click a bubble chip to filter any
view down to just that group; click the pencil on a chip to rename or recolor it.

### The task drawer

Click any task card, row, or chip to open the drawer. There's no save button — edits
apply as you type:

- Title, notes, status (To do / In progress / Done)
- Priority lane, bubble, due date, time estimate, repeat interval
- Tags and subtasks (check them off, add more with Enter, remove with ✕)
- Footer actions: Archive, Delete (both undoable), or Done to close

### Recurring tasks & streaks

Set *Repeats* to daily/weekly/monthly and a fresh copy of the task is automatically
scheduled for the next occurrence when you complete it. Completing any task on a new
day extends your 🔥 streak (visible on the Dashboard).

### Safety nets

- **Undo** — creates, moves, archives, deletes, and bubble/lane changes are undoable
  with `Ctrl+Z` or the **Undo** button on the toast that appears after the action.
  Drawer edits save live, so they apply immediately.
- **No accidental data loss** — deleting a custom lane moves its tasks to *Schedule*;
  deleting a bubble just ungroups its tasks.
- **Backups** — *Export* downloads all your data as JSON; *Import* restores it (also
  accepts v3 exports). Your v3 data even migrates automatically the first time v4 runs
  in the same browser.

### Themes & devices

Press `T` (or the theme button) to switch between the dark cosmic theme and the light
one; your choice is remembered. The layout adapts down to phone size — tabs sit just
above the content, filter rows scroll sideways, and board columns swipe horizontally.

