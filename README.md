# Stackex

[![Latest release](https://img.shields.io/github/v/release/NeonPixelStudio/stackex-releases?label=latest&sort=semver)](https://github.com/NeonPixelStudio/stackex-releases/releases/latest)
[![macOS 13+](https://img.shields.io/badge/macOS-13%2B-lightgrey)](#requirements)
[![Apple silicon and Intel](https://img.shields.io/badge/Apple%20silicon%20%2B%20Intel-universal-lightgrey)](#requirements)

**Stackex is a flexible desktop app for working with Codex on your Mac.** Chat with Codex and arrange your
workspace the way you like: move the sidebar and chat to any edge, and keep web pages, images, a terminal, your
project's files and its git changes open in panels beside the conversation.

Stackex is an independent app by Neon Pixel Studio. It is not made by, endorsed by or affiliated with OpenAI. It
works with the Codex app or CLI you already have, signed in with your own ChatGPT account.

This repository holds the downloads, release notes and issue tracker. The source code is private.

- [Download](#install) · [What's new](CHANGELOG.md) · [Report a problem](#report-a-problem) · [Security](SECURITY.md)

## Features

- **Chat with Codex:** multiple chats, history, Markdown and code, plan mode, attachments (files, images, sketches),
  model and reasoning choice, and edit and resend.
- **Your layout:** drag the sidebar, chat and panels to any edge. Each chat remembers its own panels.
- **Panels:** web pages (with a comment tool that sends a screenshot to the chat), images, a terminal (⌘J), files
  (⇧⌘E) and git changes (⇧⌘G) with commit, push and pull requests.
- **Safe by default:** choose per chat whether Codex asks before acting, works freely inside the project, or has
  full access. Full access needs your OK in a macOS dialog.
- **More:** worktrees, code review, scheduled tasks, chat folders, a mini always-on-top window (⇧⌘M), remote hosts
  over SSH (Beta), cloud tasks, voice, light and dark mode, and VoiceOver support.

## Requirements

- A Mac with **macOS 13 Ventura or later**, Apple silicon (M1 and later) or Intel. One download runs natively on both.
- **Codex:** the ChatGPT desktop app (which includes Codex), the Codex app, or the Codex CLI.
- A **ChatGPT account** to sign in to Codex. What you can use (models, cloud tasks, voice) depends on your plan.

## Install

1. Download **Stackex-x.y.z.dmg** from the [latest release](https://github.com/NeonPixelStudio/stackex-releases/releases/latest).
2. Open it and drag **Stackex** to **Applications**.
3. Open Stackex and sign in from the profile menu (bottom left). Codex opens your browser to sign in with ChatGPT.

Stackex is signed with a Developer ID and notarized by Apple, so it opens without security warnings.

If Stackex says it can't find Codex, install the ChatGPT desktop app or the Codex CLI, then click **Check again**.
If your Codex is somewhere unusual, click **Choose Codex…**, or go to **Settings → General → Codex**.

## Updates

Stackex checks for updates when it starts and every few hours. It downloads them in the background and then asks
you to restart, showing what's new in that version. If you choose **Later**, the update installs the next time you
quit. To check right away, choose **Stackex → Check for Updates…**.

Every version's changes are in the [changelog](CHANGELOG.md) and on the [releases page](https://github.com/NeonPixelStudio/stackex-releases/releases).

## Approval modes

The approval menu under the message box sets how much Codex may do without asking, per chat:

- **Ask for approval** (the default): Codex can read files freely, and asks before it changes files or goes online.
- **Approve for me**: Codex works freely inside the chat's project folder, and asks before anything outside it.
- **Full access**: no sandbox. Codex can change any file on your Mac and use the internet without asking. Stackex
  asks you to confirm this in a macOS dialog first.

Codex enforces these with its own sandbox. Chats without a project work in a private scratch folder.

## Your data and privacy

- Your chats are handled by Codex and stored where Codex keeps them (`~/.codex`), the same as in the Codex app.
  Stackex never sees your ChatGPT password: sign-in happens in your browser.
- Stackex keeps its own settings, layout and a small log in `~/Library/Application Support/Stackex`. The log holds
  events and errors only: no messages, file contents, passwords or tokens.
- Remote-host access tokens are stored encrypted in your Keychain.
- Stackex sends nothing anywhere by itself. A problem report is only sent if you send the email it prepares.

## Scheduled tasks

Scheduled tasks (in **Scheduled**) run while Stackex is open, including with its window closed. If you quit
Stackex, a small background helper opens it at each task's time. That helper is
`~/Library/LaunchAgents/com.neonpixelstudio.stackex.schedules.plist`, and it only exists while at least one task is
switched on. Runs Stackex still misses, for example while the Mac was off, are shown in Scheduled with
**Run now**.

## Report a problem

- **In Stackex:** choose **Help → Report a Problem…**. Describe what happened, and Stackex saves a report (versions
  and a recent log, without messages or passwords) and opens an email draft with it. This is the best way to report a
  problem, and it stays private.
- **On GitHub:** [open an issue](https://github.com/NeonPixelStudio/stackex-releases/issues/new/choose) for bugs and
  feature ideas. Issues are public, so don't include anything private.
- **Security problems:** see [SECURITY.md](SECURITY.md). Please don't report them in a public issue.

## Uninstall

1. Quit Stackex and drag it from Applications to the Trash.
2. Optionally remove its settings and log: `~/Library/Application Support/Stackex`.
3. If you used scheduled tasks, also remove `~/Library/LaunchAgents/com.neonpixelstudio.stackex.schedules.plist`.

Your Codex chats stay in Codex.

## License

Copyright © 2026 Neon Pixel Studio. All rights reserved. Stackex is free to download and use. Codex and ChatGPT are
trademarks of OpenAI.
