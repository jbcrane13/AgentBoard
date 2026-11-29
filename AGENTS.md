# Agent Instructions

This project uses **GitHub Issues** (`gh` CLI) for issue tracking. Repo: `jbcrane13/AgentBoard`.

## Agent Readiness

**Read `docs/agent-readiness/README.md` before starting any work session.**

It contains the current agent readiness score, conventions, key file locations, and quality gate commands. Treat it as the source of truth for active tooling rules.

Quick orientation:
- **Lint:** `swiftlint lint --strict`
- **Build macOS:** `xcodebuild -scheme AgentBoard -destination 'platform=macOS' build`
- **Build iOS:** `xcodebuild -scheme AgentBoardMobile -destination 'generic/platform=iOS Simulator' build`
- **Build companion:** `xcodebuild -scheme AgentBoardCompanion -destination 'platform=macOS' build`
- **Test:** `xcodebuild test -scheme AgentBoard -destination 'platform=macOS'`
- **Regenerate xcodeproj after `project.yml` edits:** `xcodegen generate`

## Quick Reference

```bash
gh issue list --repo jbcrane13/AgentBoard --label "status:ready" --state open --json number,title,labels
gh issue edit <number> --repo jbcrane13/AgentBoard --add-label "status:in-progress" --remove-label "status:ready"
gh issue close <number> --repo jbcrane13/AgentBoard --comment "Done: <summary>"
```

## Worktree setup

Run `bash scripts/setup-worktree.sh` in every new worktree before starting work. It is noninteractive and rerunnable: it checks that Xcode, XcodeGen, SwiftLint and SwiftFormat are installed (it never installs them) and enables and verifies the codex-review gate through `~/.claude/scripts/enable-review-gate.sh` (set `SKIP_REVIEW_GATE=1` on a host without Codex). It leaves the committed Xcode project alone: run `xcodegen generate` after editing `project.yml` and commit the result. Setup also leaves secrets, builds, tests, branches, pulls and pushes alone. `scripts/setup.sh` is the one-time machine setup (it runs `brew install`), not a worktree setup.

## Agent skills

### Issue tracker

GitHub Issues on `jbcrane13/AgentBoard`, through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

The five triage roles map to this repo's labels: `triage`, `status:needs-info`, `status:ready`, `needs:blake`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: the architecture records are in `docs/ADR.md`. `GLOSSARY.md` at the repo root is created when the first domain term is defined; read it if present. See `docs/agents/domain.md`.

## Landing the Plane (Session Completion)

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

1. **File issues for remaining work** if follow-up is needed
2. **Run quality gates** for any code changes
3. **Update issue status** when working against tracked issues
4. **Push to remote**
   ```bash
   git pull --rebase
   git push
   git status
   ```
5. **Clean up** stashes or temporary branches if you created them
6. **Verify** the branch is up to date with origin
7. **Hand off** any relevant context for the next session
8. **Update AGENTS.md and ADR.md** for meaningful project changes

Critical rules:
- Work is not complete until `git push` succeeds
- Never leave implementation changes stranded locally
- Never say "ready to push when you are"
- Update this file and docs/ADR.md for architectural changes

## Active App Architecture

The active product is the Hermes-first SwiftUI rebuild.

### Targets

- `AgentBoard` — macOS app shell
- `AgentBoardMobile` — iOS app shell
- `AgentBoardUI` — shared SwiftUI views/components
- `AgentBoardCore` — shared stores, services, models, persistence
- `AgentBoardCompanionKit` — companion server/store implementation
- `AgentBoardCompanion` — companion executable
- `AgentBoardTests` — Swift Testing coverage for the shared stack

### Source of truth split

- **Hermes gateway** powers chat (HTTP + SSE, OpenAI-compatible `/v1/chat/completions`)
- **`~/.hermes/kanban.db`** is the task/work-tracking backend — all Kanban data lives here
- **AgentBoard companion** monitors live tmux sessions and agent health (process discovery + tmux pane capture)
- **GitHub Issues** are the external work-tracking source, consumed by Hermes agents

### Agent launch isolation

- Resolve `owner/repo` through `~/.hermes/projects.yaml` before falling back to `~/Projects/<repo>`.
- Launch each agent in a session-specific Git worktree under `~/.agentboard/worktrees/`; never launch two agents in the same mutable checkout.
- Generated PRDs must be repository-neutral and defer build, test, lint, and architecture rules to the target repository's own `AGENTS.md`/`CLAUDE.md`. Do not hardcode AgentBoard's Swift/Xcode rules into cross-repository launches.

### Key new files (2026-05-01 Kanban migration)

| File | Role |
|------|------|
| `AgentBoardCore/Models/KanbanModels.swift` | `KanbanTask`, `KanbanComment`, `KanbanRun`, `KanbanCreateDraft` |
| `AgentBoardCore/Services/KanbanDataService.swift` | Read-only SQLite access to `~/.hermes/kanban.db` |
| `AgentBoardCore/Services/KanbanCLIWriter.swift` | Write access via `hermes kanban` CLI subprocess |
| `AgentBoardCore/Stores/AgentsStore.swift` | Full kanban backend: columns by status, task CRUD |

### Task architecture (post-2026-05-01)

```
Read  → KanbanDataService (SQLite3 open/read/close)
Write → KanbanCLIWriter (Process.run → hermes kanban create/complete/block/comment/etc.)
```

- No SQLite contention — the gateway dispatcher owns all writes; the CLI routes through the same path
- No REST API dependency — CLI subprocess is the native path
- `KanbanTask` is self-contained — no GitHub work item anchoring

### What was removed (2026-05-01)

- `AgentTask`, `AgentTaskDraft`, `AgentTaskPatch`, `AgentTaskState` — removed from `DomainModels.swift`
- `CachedTaskRecord` + `loadTasks()`/`replaceTasks()` — removed from `AgentBoardCache.swift`
- Task CRUD routes (`POST/PATCH/DELETE /v1/tasks`, `GET /v1/tasks`) — removed from `CompanionServer.swift`
- `store.createTask`/`updateTask`/`deleteTask`/`listTasks` — removed from `CompanionSQLiteStore.swift`
- `CompanionEventKind.tasksChanged` — removed; companions no longer track tasks
- `AgentTask` CRUD methods — removed from `CompanionClient.swift`
- `CompanionLocalProbe.snapshot()` simplified — no longer takes `[AgentTask]`

### Networking requirement

Both app targets intentionally allow insecure development networking in their Info.plists because Hermes and the companion service may run on loopback or plain-HTTP LAN/Tailscale addresses during development.

### Project management

- `project.yml` is the source of truth
- Never edit `AgentBoard.xcodeproj/project.pbxproj` directly
- Run `xcodegen generate` after target, scheme, resource, or build-setting edits

### App icon

Located in `SharedResources/Assets.xcassets/AppIcon.appiconset/`. All 10 macOS sizes (16 through 512, 1x and 2x) are a dark kanban-themed design with colored card columns (cyan/amber/green). Generated 2026-05-01.

## Design decisions

See `docs/ADR.md` for the full architecture decision record. Key recent ADRs:
- **ADR-020** (2026-08-19): Interactive tmux sessions run the agent CLI directly (`claude`/`pi`/`codex`/`opencode`), skipping ralphy and the PRD, and attach read-write on open.
- **ADR-021** (2026-08-19): Kanban is the default screen; `AgentsStore` polls `task_events` every 2 s so the board tracks agents live.
- **ADR-022** (2026-08-19): Chat conversations are bound to the Hermes profile that created them; profiles carry their own API key and color.
- **ADR-019** (2026-07-21): Agent launches resolve canonical Hermes project paths, use isolated Git worktrees, and generate repository-neutral PRDs.
- **ADR-013** (2026-05-23): Native SwiftUI app shell controls
- **ADR-015** (2026-07-19): Replace neumorphic chrome with native macOS/iOS UI — the shared theme primitives in `AgentBoardUI/Theme/NeumorphicTheme.swift` now render platform-native surfaces/materials; screens compile unchanged.
- **ADR-011** (2026-05-01): Kanban.db as task backend
- **ADR-010** (2026-04-23): Hermes-first shared SwiftUI rebuild

## Historical Notes

The older OpenClaw/beads/macOS-only prototype has been removed from the active source tree. Historical documents such as `CLAUDE.md`, `DESIGN.md`, and `IMPLEMENTATION-PLAN.md` are archival context only. beads (bd) is **decommissioned** across all projects.

## Activity

### 2026-05-01
- 9cf07f9 **Kanban backend migration** — switch AgentsStore to `~/.hermes/kanban.db` via KanbanDataService (read) + KanbanCLIWriter (write). Kanban columns with create/comment/status change. Gut all AgentTask types and companion task CRUD. Add proper dark kanban-themed app icon.
- 512d7cd Replace app icon with dark geometric design
- 48e6e35 Add Hermes agent signatures
- 70b4389 Potential fix for pull request finding
- ce1e150 ci: add jscpd duplicate code detection for Swift

### 2026-04-23
- Multiple commits: Hermes-first shared SwiftUI rebuild (ADR-010)

## Activity — 2026-05-02
- d7be5af Refactor CompanionLocalProbe; macOS Kanban guard
- abb45c0 docs: update AGENTS.md and ADR.md for kanban migration

## Activity — 2026-05-03
- 24d19aa fix: assignee pick list and wait-for-create in kanban task sheet
- 1dd6d23 test: cover WorkStore.refresh error paths with and without cached items (#83)
- 08de3ee feat: validate companion URL and gate loopback hosts (#83)
- 108ea37 test: fix Swift 6 isolation errors blocking AgentBoardTests build (#83)
- 6425b3c test: add unit test suites for domain, kanban, label, and CRUD coverage (#83)
- 6bf9763 fix: add accessibility identifiers to issue create/edit sheets (#83)
- 07b262c fix: handle edge cases for work board drag-drop status updates (#83)
- 06aa661 fix: resolve 5 compiler warnings

## Activity — 2026-05-06
- (no commits)

## Activity — 2026-05-10
- f9d8052 fix: keep sessions live when cache persistence fails (#90)
- 0b2e524 test: switch session sync test fakes to OSAllocatedUnfairLock
- 8a75e74 chore: regenerate xcodeproj for SessionsStoreTests file
- 5726251 feat: surface companion sync state on sessions screen (#90)

## Activity — 2026-05-11
- (no commits)

## Activity — 2026-05-12
- (no commits)

## Activity — 2026-05-13
- (no commits)

## Activity — 2026-05-14
- (no commits)

## Activity — 2026-05-15
- (no commits)

## Activity — 2026-05-16
- (no commits)

## Activity — 2026-05-17
- (no commits)

## Activity — 2026-05-18
- Completed cross-device session sync follow-up for #90 and companion-backed chat history sync for #91.
- Added companion conversation/message routes, app client fixes, attachment-preserving SQLite message storage, and focused tests.
- Documented companion-backed cross-device sync in ADR-012.

## Activity — 2026-05-18
- 9ecdf1d feat: complete companion sync for sessions and chat
- beaf928 fix: keep sessions live when cache persistence fails (#90)

## Activity — 2026-05-23
- Native SwiftUI shell migration for #97-#100: macOS app shell now uses `NavigationSplitView`, source-list sidebar rows, toolbar actions, and a chat inspector; iOS root uses tagged SwiftUI `TabView(selection:)` without UIKit tab-bar overrides.
- Added `NativeSwiftUIInterfaceTests` to guard the app-shell contracts and documented the decision in ADR-013.

## Imported Claude Cowork project instructions

fix the ui theme

## Activity — 2026-05-24
- (no commits)

## Activity — 2026-05-25
- Fixed open ticket batch #130-#133: Work board repository selection now persists per scene and seeds create-issue sheets; create issue dismisses based on a successful created item; launched sessions auto-open the terminal; tmux `EXITED:` output now drives completed/failed state; companion-backed session details expose an interactive terminal tab when a tmux session is available.

## Activity — 2026-07-20
- Fixed GitHub Work reads with stale stored tokens: the macOS `gh api` fallback now forces GET semantics instead of accidentally POSTing query fields to the issues endpoint (issue #191, ADR-017).
- Fixed large-output subprocess deadlocks that left the Work board empty during the `gh` fallback: stdout and stderr now drain concurrently, with a one-megabyte-per-stream regression test (issue #194, ADR-018).

## Activity — 2026-08-19
- Graphify structural analysis: built knowledge graph (3792 nodes / 9102 edges). ADR-010's import-enforced seam is real: tests import only Core + CompanionKit (zero AgentBoardUI links). Coverage audit identified 8 unresolved edges (extraction limitation—tests exist but cross-file symbol resolution failed, e.g., `AgentBoardCache(inMemory:)`) and 4 genuine gaps: AudioRecorderService, LinkPreviewService, ShellEnvironment (filed #204–#206); DemoFixtures is test-support-only. Directed graph confirms WorkStore→WorkStoreTests flows through real symbol edges. Added graphify-out/ to .gitignore.
- **Interactive agent sessions (ADR-020):** added `pi` to `AgentType`, `SessionLauncher.LaunchMode`, `TmuxControlling.launchInteractiveSession`, and `SessionAttachmentController.attachInteractive`. Quick Launch defaults to Interactive with a mode picker; Autonomous hides `pi` since `ralphy` has no `--pi` flag.
- **Live kanban (ADR-021):** default destination is now `.agents`; `KanbanDataService` gained `fetchLatestEventID()`/`fetchEvents(taskID:limit:)` and reads `last_heartbeat_at`, `consecutive_failures`, `last_failure_error`, `branch_name`, `session_id`, `goal_mode`, `model_override`. Cards show heartbeat freshness and failure counts; the detail sheet gained Status and Events sections.
- **Per-profile chat (ADR-022):** `ChatConversation.profileID` persists through the SwiftData cache and companion SQLite (`profile_id` migration); the header groups conversations by profile with an "Other Profiles" submenu; failed streams surface a Retry control.
- **Dashboard endpoint decision:** chat stays on the Hermes API server (`127.0.0.1:8641`, Bearer, OpenAI-compatible SSE + `/api/sessions/*`) — that remains the right surface for streaming. **Correction (later same day, ADR-023):** the accompanying claim that the `:9119` dashboard's kanban routes were "dashboard-internal" was wrong. They are a documented plugin REST API (`/api/plugins/kanban/*`) and are now used by `HTTPKanbanBackend`. The blast-radius concern stands: a dashboard session also reaches shell-command approval.
- Lint housekeeping forced by the above: nested `SessionLauncher` models moved into an extension, SwiftData record types split into `AgentBoardCacheRecords.swift`, `ChatStore.retryLastSend` placed in `ChatStore+Internals.swift`, and backup/detail actions extracted into extensions.
- **Remote kanban over HTTP (ADR-023, #207):** the Hermes dashboard's bundled kanban plugin (`/api/plugins/kanban/*` on `:9119`) can serve the board, so `HTTPKanbanBackend` is now a second `KanbanDataReading` conformer alongside the SQLite `KanbanDataService`. Two endpoints cover the whole protocol: `GET /board` (columns + `latest_event_id` + server `now`) and `GET /tasks/{id}` (comments, runs, links, events). Both auth modes verified live over Tailscale — gated cookie login and ungated loopback SPA token. Not yet wired into Settings; backend selection by host is the follow-up.
- **`KanbanStatus` was missing `scheduled` and `review`** — two of the nine in `hermes_cli/kanban_db.py` `VALID_STATUSES`. Tasks in those states decoded to `.todo` and appeared in the wrong column. Both backends now order events `(created_at DESC, id DESC)` so ties are stable.
- **Kanban is still machine-local by default.** `KanbanDataService` reads `~/.hermes/kanban.db` and `KanbanCLIWriter` shells out to the local `hermes`, so pointing chat at a remote gateway leaves the board on local data with no error. Tracked in #207.



## Activity — 2026-08-21
- **HTTP write path for remote kanban (ADR-024, closes #207):** `HermesDashboardClient` gained `post`/`patch` methods sharing `get`'s auth + single-401-retry semantics. New `HTTPKanbanWriter: KanbanCLIWriting` wraps the client and maps writes to dashboard plugin endpoints: create → POST, comment → POST /comments, complete/block/unblock/promote/archive/assign → PATCH with status/reason/assignee fields. `KanbanBackendFactory.makeBackend` now returns `(backend:writer:locality:)` 3-tuple; remote mode constructs ONE shared `HermesDashboardClient` for both reader (`HTTPKanbanBackend`) and writer (`HTTPKanbanWriter`) to avoid double-login and guarantee read/write host parity. `AgentsStore.updateBackend` accepts the writer alongside the reader. Profile switches atomically reselect both backends together (issue #207). Verified HTTP write endpoints against live loopback dashboard; builds green on all three schemes; unit tests pass.