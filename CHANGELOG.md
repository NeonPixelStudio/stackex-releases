# Changelog

All notable changes to Stackex are listed here, newest first. Each version's notes also appear on its
[GitHub release](https://github.com/NeonPixelStudio/stackex-releases/releases) and in the update prompt inside Stackex.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). While Stackex is below 1.0, a minor version (0.**2**.0)
marks bigger changes and a patch version (0.1.**9**) marks fixes and smaller improvements.

## [Unreleased]

## [0.3.0] - 2026-12-11

A sidebar that matches Codex, and a much faster Stackex: it starts sooner, long chats open without a pause, and
switching between chats is close to instant.

### Changed

- The sidebar matches Codex 26.1204: one column with New chat, Scheduled, Library, Plugins, Code Review and More
  (Images, Projects, Cloud tasks) above your chats, and your name at the bottom. The icon rail is gone, and the
  sidebar stays put on every page except Settings.
- Scheduled lists your tasks on its page, with Add; Plugins and Skills are tabs on one page.
- The Getting started checklist starts open, shows how many steps are done, and remembers if you collapse it.

### Fixed

- Faster everywhere: Stackex starts sooner (its scripts are cached again), long chats open without freezing the
  window, and replies stay smooth while they stream, even with large code blocks. Switching back to a chat reuses
  what was already drawn, so it takes about a frame.
- Opening a chat no longer makes its newest message jump down a moment after it appears.

## [0.2.3] - 2026-12-09

Updates that reach you even if you never quit Stackex, and a chat header that matches Codex. To install this one,
choose Restart now (or quit Stackex once); later updates also install by themselves while Stackex is idle.

### Changed

- Updates reach you even if you never quit Stackex: with its windows closed and nothing running, a downloaded
  update installs quietly and Stackex restarts in the background. The update question only appears while you're
  using Stackex (never in front of another app), "Later" is the default, and the Stackex menu offers "Restart to
  Update". Update steps are logged.
- The chat header matches Codex: ⋯, Share, Summary and Show tabs. Changes is still one keystroke away (⇧⌘G, or
  `/diff`) and in the tabs panel.
- A reply that starts a turn on its own, without a message from you, now gets a
  timestamp when it comes more than ten minutes after the previous reply, as in Codex.

## [0.2.2] - 2026-12-09

A safer home for Stackex's window, and a fix for narrow windows when Codex isn't installed.

### Changed

- Stackex's window now loads from its own `app://stackex` address instead of a file on disk, which gives it an
  origin of its own. Your layout, theme, bookmarks, pinned chats and other window settings move over automatically
  the first time you open this version.

### Fixed

- When Codex isn't installed, the "Stackex needs Codex" banner no longer covers buttons and search fields in narrow
  windows: the page moves down below it, and its buttons wrap instead of being cut off.

## [0.2.1] - 2026-12-07

Feedback to OpenAI, the Summary card's + menus, and a light mode that matches Codex.

### Added

- **Feedback to OpenAI**, as in Codex: a **Feedback** button on replies (Good response / Bad response) and
  **Help → Send Feedback to OpenAI…** open a **Share feedback** dialog. It sends your feedback through Codex itself,
  signed in as you, with an optional copy of Codex's diagnostic logs, or saves the diagnostics as a .zip instead.
  Nothing is sent until you press **Submit**.
- **Branch in new chat** under a reply's **More actions** menu starts a new chat from that point.
- The Summary card's **+** buttons: **Create an output** (document, presentation, spreadsheet or site) fills in the
  message box with the matching Codex skill, and **Attach files or connect apps** attaches files or opens Plugins.

### Fixed

- The Summary card sometimes stayed hidden at a window width right at its cut-off.

### Changed

- The sidebar, chat view, Summary card and approval menu match the current Codex app: sidebar colours (lighter while
  the window is active), text weights and row spacing; 14px chat text; long chat titles fade out at the end.
- When a chat is open in another app, the message box is replaced by a card with **Retry** and **Branch chat**, as in
  Codex. A chat can be branched (forked) even while it's view-only.
- The approval menu has a **Learn more** link and clearer one-line descriptions.
- The avatar shows the initials of your name (from your email), and nothing when signed out.
- The folder icon before a chat's title only shows for chats in a project, a worktree or on a remote host.
- Light mode matches Codex's: a lighter sidebar, the message box on soft shadows instead of a grey outline, paler
  blue message bubbles, a dimmed Send button while there's nothing to send, and near-white menus and dialogs.

### Removed

- Unused mock-up screens left in the source.

## [0.2.0] - 2026-12-04

A security and reliability release, based on an independent review of Stackex 0.1.6.

### Security

- Web pages in panels can no longer use your camera, microphone, location or notifications. Before, Electron allowed
  these without asking. Only Stackex itself may use the microphone, for voice conversations.
- A Stackex window can't be navigated to a website (for example by dropping a link on it), and pop-ups never open
  Stackex windows. Web links open in your browser.
- Full access, MCP servers that run a command, plugin installs, and making Codex run without asking by default now
  need your OK in a native macOS dialog. Stackex's own window can't answer that dialog, so a fault in the window
  can't turn these on by itself.
- Only files you actually drag in can be attached from a drop.
- Remote-host access tokens are now stored encrypted in your Keychain (existing ones are moved there automatically).
  Unencrypted `ws://` exec-server URLs are only allowed for this Mac (`localhost`). Use `wss://` for other machines.
- The installed app ignores developer and test switches, and Electron's "run as Node", `NODE_OPTIONS` and debugger
  switches are turned off. App files are checked for tampering when they load, and cookies are encrypted.
- Removed unused permission texts (camera, Bluetooth, audio capture) and the "allow arbitrary loads" network
  exception from the app's Info.plist. Developer tools are no longer in the View menu.

### Added

- **Scheduled tasks run even after you quit Stackex.** Stackex opens in the background at a task's time when it
  isn't running. Runs it still misses (for example while the Mac was off) are shown in Scheduled, with **Run now**,
  and you get a notification.
- **Settings → General → Codex** shows which Codex Stackex uses and lets you choose another one. The "Codex not
  found" banner has **Choose Codex…** too.
- **Settings → General → Ask before quitting** turns off the question Quit asks when scheduled tasks are on.
- The update prompt now lists what's new in the version it installs.

### Changed

- Quit asks about scheduled tasks only when you choose Quit (⌘Q), with two buttons and "Don't ask again". Restart,
  Shut Down and Log Out no longer get stuck on it.
- A newly created or re-enabled scheduled task waits for its next time instead of running right away when that
  time already passed today.
- Stackex tells Codex its real version (it used to say 0.1.0).

### Fixed

- Codex installed with npm, nvm, Homebrew or bun is now found when Stackex is opened from the Dock, and Codex can
  find `node`. Stackex reads your shell's PATH, including `~/.zshrc`.
- Settings, projects and schedules can no longer be lost if Stackex crashes or the disk fills up while saving. An
  unreadable settings file is kept aside instead of being replaced.
- If Codex crashes, Stackex shows "Codex stopped" and starts it again on your next request, instead of showing an
  error dialog.
- A request Codex never answers no longer leaves a window waiting forever (it times out with an explanation).
- Approvals and questions from a chat (for example a scheduled task) are no longer lost when no window is open,
  or when the chat is opened later or in another window.
- Each window now stops listening for display changes when it closes (a slow memory build-up in long sessions).

### Removed

- Leftover demo screens and sample images, and source map files in the app bundle.

## [0.1.9] - 2026-12-04

### Changed

- Faster chats: replies stream more smoothly, long replies no longer slow down as they grow, and long chats open
  without freezing (the newest messages appear first, older ones fill in right after).
- Switching chats and resizing the window are faster.

### Added

- Help → Report a Problem (and the log) now says whether the Codex engine runs natively on Apple silicon or
  through Rosetta, and what to reinstall if it's the slower Intel version.

## [0.1.8] - 2026-12-03

### Added

- **Help → Report a Problem**: describe what happened, and Stackex saves a report (versions plus a recent log with
  no messages, files or passwords) and opens an email draft to send it.
- **Help → Show Log Files.** Stackex keeps a small log of events and errors to help diagnose problems.

## [0.1.7] - 2026-12-02

### Added

- Runs natively on Apple silicon (M1 and later) as well as Intel Macs: one universal download.
- Each chat keeps its own panels (links, images, terminal, files) and layout. Home has its own.
- A message rail for jumping between your messages in long chats, and a Summary card with a chat's outputs and
  sources.

### Changed

- Chats open instantly: recent chats load in the background, and reopening one is immediate.
- The chat view matches the Codex app more closely.

### Security

- Updated packaging tools to fix known vulnerabilities in `tar` and `minimatch`.

## [0.1.6] - 2026-12-01

### Added

- A banner when Codex is missing or older than Stackex is tested with, saying what to do.
- Features that are still being tested are labelled **Beta**.

### Changed

- Stackex is signed with a Developer ID and notarized by Apple, so it opens on any Mac without warnings.

### Fixed

- First-run problems found on a clean Mac (no Codex, never signed in, Codex failing to start). Nothing you type is
  lost while Stackex gets ready.

## [0.1.5] - 2026-12-01

### Added

- **Remote hosts**: run chats on another machine over SSH or an exec-server URL (Beta).
- **Mini window**: a small always-on-top view of a chat (⇧⌘M).
- **Settings → Memory** and **Settings → Experimental**.

### Changed

- Faster startup: the terminal, Markdown and phone pairing load when first needed.
- Keyboard and VoiceOver: every control is named and reachable, and F6 moves between areas.

## [0.1.4] - 2026-12-01

### Added

- Your workspace (open chat, panels, web pages, terminal history) comes back after a restart.
- Chat folders, and pins that sync with the Codex app.
- **Settings → Configuration** edits Codex's `config.toml`.
- Scheduled tasks keep running with the window closed, and **Open at login** starts Stackex in the background.

## [0.1.3] - 2026-12-01

### Fixed

- Dragging the sidebar, chat or a panel to a window edge works again.

## [0.1.2] - 2026-12-01

### Fixed

- The new-tab page fits any panel width.

## [0.1.1] - 2026-12-01

### Fixed

- Controls in very narrow panels shrink or wrap instead of being cut off.

## [0.1.0] - 2026-12-01

First release.

### Added

- Chat with Codex: history, multiple chats, Markdown, plan mode, attachments, model and reasoning choice, and
  permission modes.
- A flexible workspace: move the sidebar and chat to any edge, and open links, images, the terminal (⌘J), changes
  (⇧⌘G) and files (⇧⌘E) in resizable panels.
- Edit and resend messages, undo a turn's file changes, fork chats, open a chat in a new window, worktrees, code
  review, slash commands, queued messages, cloud tasks, voice and phone pairing.
- Light mode, and automatic updates.

[Unreleased]: https://github.com/NeonPixelStudio/stackex-releases/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.3.0
[0.2.3]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.2.3
[0.2.2]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.2.2
[0.2.1]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.2.1
[0.2.0]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.2.0
[0.1.9]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.9
[0.1.8]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.8
[0.1.7]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.7
[0.1.6]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.6
[0.1.5]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.5
[0.1.4]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.4
[0.1.3]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.3
[0.1.2]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.2
[0.1.1]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.1
[0.1.0]: https://github.com/NeonPixelStudio/stackex-releases/releases/tag/v0.1.0
