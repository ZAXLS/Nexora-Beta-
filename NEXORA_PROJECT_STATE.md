# NEXORA – Project State

Last updated: 2026-12-06 · Current stage: **Stage 1 audited and fixed. Stage 2 not started.**

## Files
| File | Purpose |
|---|---|
| `nexora.html` | The app (single file: React 18 UMD + htm from CDN, IndexedDB, no build step). Published at https://claude.ai/artifact/FVeboM9MqwEdpRnWESJdQN |
| `tests/nexora.test.cjs` | Playwright suite (24 tests). Needs `/tmp/h/shim.js` (offline React + htm stand-in) when the CDN is unreachable. |
| `NEXORA_PROJECT_STATE.md` | This file (created in this audit; it did not exist before). |

## Architecture (sections inside nexora.html)
`core/helpers` → `core/db` (IndexedDB repo, one store per entity: tasks, notes, subjects, sessions, transactions, projects, meta) → `core/store` (`useData`: load, save, remove, retry, read-only mode) → `ui` (icons, Sheet, Empty) → `modules/home` (TaskForm, NoteForm, Home) → `layout` (Search, TABS, App shell).
Field names later stages must use: `transactions{type:'income'|'expense',amount,date,category,description}`, `sessions{minutes}`, `projects{status,archived,name,description}`, `subjects{name,description}`.

## Stage 1 – working features (tested)
- Five-tab navigation (bottom bar on mobile, collapsible sidebar on desktop), hash routing, Back button.
- Dashboard: greeting, summary tiles, weekly planner, upcoming deadlines, weekly completion bars.
- Tasks: create, edit, complete, delete (with confirmation), validation. Notes: create, edit, delete via quick action and search.
- Global search (tasks, notes, projects, subjects, transactions), quick-action menu, profile name (persisted).
- Read-only mode when IndexedDB can't start, with Retry.

## Audit fixes (this session)
1. IndexedDB failure: no more in-memory "saves". Writes are refused, Add task/Add note/Save name are disabled, a banner explains why, and Retry recovers.
2. Double-tapping Save created two records. Fixed with a busy guard. Save failures now show inside the dialog.
3. Dialogs: Tab is trapped inside, focus returns to the trigger, background scroll is locked, only the top dialog handles Escape, and the Cancel button is focused in confirmations. Swapping dialogs no longer steals focus.
4. Search: every word must match (any order), accent- and case-insensitive, title matches first, snippets, result count, clear button.
5. Phones: inputs are 16px, dialogs use `dvh`, checkbox tap area is enlarged, scroll resets to the top on tab change.
6. Completed tasks without a due date, or overdue ones, no longer vanish from Today.

## Test results
24/24 passed on the fixed page (4 consecutive runs). The same suite on the original page: 14 passed, 10 failed (double-submit, focus trap, multi-word search, search count, 3× input size on phones, IndexedDB banner/disabled buttons, Retry, undated task visibility).

## Not verified / known gaps
- Tests ran in headless Chromium with React 19 and a locally written htm stand-in, because the sandbox can't reach the CDN. The published page uses React 18.3.1 and real htm 3.1.1. Not yet checked in the published page.
- Not tested on a real Android device, in Firefox/Safari, with the on-screen keyboard, or with backdrop-filter disabled.
- Reduced-motion behavior is in the CSS but has no test.
- Monthly calendar view and a notes list are not built yet.
- Recharts, TypeScript, Tailwind and Lucide are not used (CDN single-file build).
- Backup/restore is planned for Stage 5.

## Next
Stage 2: Study Assistant (subjects, notes, quizzes, exam simulator, analytics).
