# Security policy

## Supported versions

Only the [latest release](https://github.com/NeonPixelStudio/stackex-releases/releases/latest) of Stackex gets
security fixes. Stackex updates itself, so please keep automatic updates on.

## Reporting a vulnerability

Please report security problems privately, not in a public issue:

- In Stackex, choose **Help → Report a Problem…** and start the description with "Security". It prepares an email
  to the developer with the app and macOS versions.
- Or use GitHub's [private vulnerability reporting](https://github.com/NeonPixelStudio/stackex-releases/security/advisories/new)
  for this repository.

Include what you found, how to reproduce it, and which Stackex and macOS versions you used. You'll get a reply within
a few days. Fixes ship as a new release, and the [changelog](CHANGELOG.md) lists them under **Security**.

## How Stackex is protected

- Signed with a Developer ID, notarized by Apple, and built with the hardened runtime.
- Windows are sandboxed with context isolation. The window can only ask the app for specific, checked actions.
  Codex runs with the sandbox and approval settings you choose.
- Full access, MCP servers that run commands, and plugin installs need your OK in a native macOS dialog.
- Web pages in panels run in their own session, can't use the camera, microphone or location, and can't open
  windows.
- Tokens are stored encrypted in the Keychain. Logs never contain messages, files, passwords or tokens.
