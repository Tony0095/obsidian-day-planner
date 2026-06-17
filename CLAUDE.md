# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **Obsidian plugin** for day planning with pomodoro-style task tracking. It parses markdown task lists from daily notes and drives a status bar display and a timeline sidebar view. Written in TypeScript with Svelte for UI components.

## Commands

```bash
npm run dev       # Rollup watch mode (development)
npm run build     # Production build → dist/main.js
npm run test      # Mocha + ts-node (all tests)
npm run coverage  # NYC coverage report (LCOV)
```

**Run a single test file:**
```bash
npx mocha --require ts-node/register --require jsdom-global/register tests/parser.test.ts
```

Tests live in `tests/*.test.ts` and use Mocha + Chai assertions with jsdom for DOM context.

There is no linter or formatter configured in this project.

## Build System

Rollup bundles `src/main.ts` → CommonJS `dist/main.js`. The Obsidian API is marked external (not bundled). Rollup copies output to a local test vault via `rollup-plugin-copy`. TypeScript 4, Svelte 3 with `svelte-preprocess`.

## Architecture

### Plugin Lifecycle (`src/main.ts`)

`DayPlanner` extends Obsidian's `Plugin` class. On load it:
1. Reads settings from Obsidian's data store
2. Registers a custom sidebar view (`timeline`, rendered by `TimelineView`)
3. Registers 5 commands (add template, link/unlink note, show timeline, show today's note)
4. Starts a **2-second polling interval** that drives all real-time state

The interval loop is the core engine: read the day's markdown → parse tasks → compute current/next/past state → update status bar + timeline view.

### Two Modes

Controlled by `DayPlannerMode` enum in `settings.ts`:
- **File mode** (default): auto-creates `Day Planners/Day Planner-YYYYMMDD.md`
- **Command mode**: user manually links any note to the planner via a command

### Data Flow

```
Vault file (markdown)
  → Parser (regex match on task lines)
  → PlanItem[]
  → PlanSummaryData.calculate() (determines current/next/past)
  → StatusBar.render()
  → timeline-store (Svelte stores) → timeline.svelte
  → PlannerMarkdown.updateDayPlannerMarkdown() (auto-checks past items, injects mermaid)
```

### Core Modules

| File | Role |
|---|---|
| `src/main.ts` | Plugin entry, polling loop, command registration |
| `src/parser.ts` | Regex parser: `- [ ] HH:mm <text>` with `BREAK`/`END` keywords |
| `src/plan-data.ts` | `PlanItem`, `PlanSummaryData`, `PlanItemFactory` — data models |
| `src/planner-md.ts` | Orchestrates parsing + markdown writes; 6s debounce on writes |
| `src/file.ts` | Vault file I/O: read/write/create today's note |
| `src/status-bar.ts` | Status bar HTML renderer (progress bar, task info, hover card) |
| `src/timeline-view.ts` | Obsidian `ItemView` wrapper for the timeline panel |
| `src/timeline.svelte` | Svelte component: visual timeline with current-time line |
| `src/timeline-store.ts` | Svelte stores shared between view and component |
| `src/mermaid.ts` | Generates Mermaid Gantt chart blocks from task data |
| `src/settings.ts` | `DayPlannerSettings` class + `NoteForDateQuery` |
| `src/settings-tab.ts` | Obsidian `PluginSettingTab` UI |
| `src/moment-date-regex.ts` | Interpolates `{{date:FORMAT}}` tokens using moment.js |
| `src/constants.ts` | Shared regexes, view type IDs, icon names |
| `src/progress.ts` | Time-based percentage/remaining calculations |

### Task Format

The parser matches lines of the form:
```
- [ ] HH:mm Task description
- [x] HH:mm BREAK
- [ ] HH:mm END
```
`BREAK` and `END` keywords (configurable via settings) mark special item types. `END` signals the end of the day's plan and is required to calculate the duration of the last real task.

### Svelte Integration

The timeline panel uses Svelte stores (`timeline-store.ts`) for reactivity. The polling loop writes new plan summaries into these stores; `timeline.svelte` reacts automatically. Svelte is compiled by `rollup-plugin-svelte` during the build.

### Markdown Write Debouncing

`PlannerMarkdown` tracks the last time the user edited the active file and suppresses automated writes for 6 seconds after any user edit, to avoid clobbering in-progress edits.

## CI

GitHub Actions (`.github/workflows/`):
- **test.yml**: Runs `npm install && npm run build && npm run test` on PRs targeting `main` and `feature/*` branches (Node 14)
- **release.yml**: On tag push, builds + tests + publishes a GitHub Release with `obsidian-day-planner.zip`, `main.js`, `manifest.json`, `styles.css`
