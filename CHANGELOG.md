# Changelog

## [0.1.16] - 2026-12-14

- Fixed startup notification replays when a Codex session log is truncated or rewritten. The watcher now keeps a per-session history cutoff for its whole lifetime and resets its tail offset correctly, so historical `task_complete` and `request_user_input` events can no longer retrigger sounds. Added regression tests covering truncate-to-zero-then-rewrite. Fixes [#11](https://github.com/zis3c/Codex-notifier-vscode/issues/11).

## [0.1.15] - 2026-11-26

- Renamed the Remote SSH companion package to `codex-notifier-ssh` because the Marketplace name `codex-notifier-remote` was unavailable. The display name remains `Codex Notifier Remote`. Remote SSH users install `zis3c.codex-notifier-ssh` on the SSH host.

## [0.1.14] - 2026-11-26

- Added clickable macOS system notifications using `terminal-notifier`. A click returns to the originating VS Code window and opens the local Codex conversation when a thread ID is available. Thanks to [6apxat](https://github.com/6apxat) for [PR #10](https://github.com/zis3c/Codex-notifier-vscode/pull/10).
- Added support for `request_user_input_async`. Completion notifications are suppressed while asynchronous questions remain unanswered, and resume after the user answers or starts a new request.
- Remote SSH notification clicks focus VS Code but do not open a specific Codex conversation. Pending-question suppression is local-only.
- Hardened the macOS notification helper: `terminal-notifier` discovery uses POSIX path rules, the macOS notification test now passes on Windows CI, and async request parsing reuses the shared session parser.
- Added a maintenance status note to the README.

## [0.1.13] - 2026-11-11

- Fixed excessive Remote SSH bandwidth usage by moving Codex session-log tailing onto the SSH host. A new `Codex Notifier Remote` workspace extension tails JSONL files locally and emits small event records; the local UI extension no longer reads whole session transcripts through `vscode.workspace.fs`.
- The local extension now reads only bounded event files from `~/.codex/codex-notifier-events` (or next to `codexNotifier.remoteSessionsPath`).
- Added tests for the remote tailer and the local event bridge.
- Added opt-in `codexNotifier.alwaysSystemNotify` for Windows so system notifications can appear while VS Code is focused. It respects `enablePopup`, overrides `toastWhenUnfocused` on Windows only, and defaults to off. Thanks to [willsqow](https://github.com/willsqow) for [PR #6](https://github.com/zis3c/Codex-notifier-vscode/pull/6).
- Thanks to [TheGhostFish](https://github.com/TheGhostFish) for reporting [issue #8](https://github.com/zis3c/Codex-notifier-vscode/issues/8).

## [0.1.12] - 2026-08-28

- Fixed Windows toast clicks defaulting to a new VS Code window. Existing-window focus now enables automatically, so toast activation uses the `codex-notifier://` helper instead of VS Code's default launcher.

## [0.1.11] - 2026-08-28

- Added opt-in Windows toast click focus for the exact VS Code window that owns a Codex prompt.
- Added native per-window HWND registration and a hidden `codex-notifier://` activation helper so clicking a toast restores an existing VS Code window without opening a new one or flashing a PowerShell window.
- Added per-session and per-turn ownership tracking. Multiple VS Code windows can now use the same existing Codex chat while each completion toast keeps its own originating window target.
- Added atomic notification deduplication across extension hosts so opening multiple VS Code windows does not multiply sounds or system toasts for one Codex event.
- Kept the focus helper fail-safe. It only focuses a verified Code window and does nothing when the target cannot be identified exactly.
- Improved toast content to show a short, cleaned prompt summary so users can identify which Codex request completed.
- Fixed existing and resumed chats being ignored by removing the old recent-session limit and processing eligible Codex session files consistently.
- Removed routine debug output, the debug snapshot command, and the public debug setting from the release build. Explicit diagnostics remain available through `Codex Notifier: Show Diagnostics`.
- Thanks to [melan0802](https://github.com/melan0802) for reporting [issue #5](https://github.com/zis3c/Codex-notifier-vscode/issues/5) and requesting that notification clicks return to the correct VS Code window when working across multiple windows. This release addresses that request, including existing chats and repeated prompts in the same chat.

All notable changes to this project will be documented in this file.

## [0.1.10] - 2026-08-18

- Fixed Windows unfocused system toast notifications by sending valid PowerShell toast XML instead of a broken one-line here-string.
- Fixed Windows unfocused system toast notifications to use the VS Code AppUserModelID `Microsoft.VisualStudioCode` so the OS can surface the toast correctly.
- Thanks to [mapengsen](https://github.com/mapengsen) for reporting [issue #3](https://github.com/zis3c/Codex-notifier-vscode/issues/3) and to [CaoeUU](https://github.com/CaoeUU) for contributing the fix in [PR #4](https://github.com/zis3c/Codex-notifier-vscode/pull/4).

## [0.1.9] - 2026-08-03

- Added prompt notifications when Codex pauses with `request_user_input`.
- Kept completion notifications on `task_complete` and made prompt pauses notify with the same local sound and popup flow.
- Thanks to [CarlossShi](https://github.com/CarlossShi) for the idea and report in [issue #2](https://github.com/zis3c/Codex-notifier-vscode/issues/2).

## [0.1.8] - 2026-07-31

- Added Remote SSH workspace support for Codex session notifications.
- Kept notifications and sounds running in the local UI extension host.
- Switched auto-detection to authoritative Codex session JSONL `task_complete`
  events.
- Ignored inherited, replayed, guardian, and subagent session history so only
  fresh top-level work notifies.
- Added detailed remote session diagnostics and configurable local or remote
  session paths.
- Credit: Remote SSH implementation and follow-up fixes were contributed by
  Ae-Mc in [PR #1](https://github.com/zis3c/Codex-notifier-vscode/pull/1).

## [0.1.7] - 2026-07-24

- Added unfocused system notifications so Codex responses can alert you even when VS Code is not the active window.
- Extended the unfocused notification path beyond Windows to support macOS and Linux where available.

## [0.1.6] - 2026-07-21

- Fixed workspace switching so Codex Notifier keeps watching the active folder instead of staying stuck on the first workspace.
- Improved manual `.codex-notify` handling so a new trigger file can be created after the extension is already running.
- Lowered the default auto-detect burst thresholds so fresh workspaces do not depend on folder-local settings to fire notifications.

## [0.1.5] - 2026-07-21

- Release cut for the Codex 26.715.31925 compatibility fix and the follow-up auto-detect polish.

## [0.1.4] - 2026-07-21

- Tightened Codex auto-detect so open and close chatter does not fire notifications on its own.
- Reduced debug log noise by logging burst start and completion edges instead of every poll hit.
- Raised the default auto-detect burst threshold a bit for safer completion detection.

## [0.1.0] - 2026-05-07

- Promoted release version from `0.0.1` to `0.1.0` for VSIX distribution maturity.
- Replaced placeholder extension publisher value with a non-placeholder local distribution identifier.
- Added `SECURITY.md` and documented private vulnerability reporting expectations.
- Added a lightweight release validator script (`scripts/validate-release.js`).
- Added `npm` checks:
  - `npm run check`
  - `npm run release:check`
  - `npm run lint` (mapped to `check`)
- Improved toast wording so completion, input requests, and errors clearly explain the Codex state and click action.
