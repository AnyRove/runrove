<div align="center">

# Runrove

**One workbench for all your AI coding agents — run them on your computer, steer them from your phone.**

[English](README.md) · [简体中文](README.zh-CN.md)

[![Latest release](https://img.shields.io/github/v/release/AnyRove/runrove?label=latest&color=7c5cff)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/AnyRove/runrove/total?color=22c1c3)](../../releases)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Android%20%7C%20iPhone%20(web)-555)
![Price](https://img.shields.io/badge/preview-free-brightgreen)

[**Download**](../../releases/latest) · [Watch the 5‑minute intro](https://github.com/AnyRove/runrove/releases/download/v0.1.58/Runrove-intro.mp4) · [Quick start](#quick-start) · [Feedback](../../issues)

<img src="docs/images/tour.gif" alt="Runrove tour" width="820">

</div>

> **Preview.** Free to use for now. The provider may change or end free availability at any time. See [LICENSE](LICENSE) for the full terms.

## Why Runrove

AI coding has moved from autocomplete to agents: Claude Code, Codex, Kiro, Cursor… each one reads code, runs commands and edits files on its own. The more of them you use, the more friction you get:

- **Windows everywhere.** One terminal per agent, per project. You forget what you asked which one to do.
- **You leave, it stalls.** An agent waits for an approval while you are in a meeting or on the train.
- **Quota runs out mid‑task.** The work is half done and you can only wait.

Runrove puts every agent behind one workbench on your computer, and gives you the same workbench on your phone.

<div align="center"><img src="docs/images/how-it-works.jpg" alt="How Runrove works" width="820"></div>

**Your code stays on your machine.** Code, Git, terminals and agent accounts stay on your computer. Your computer only makes an outbound connection; the cloud relay pairs devices and forwards messages — it does not execute code. Your phone is a remote screen.

## Highlights

| | |
|---|---|
| 🧩 **One workbench, many agents** | Auto‑detects a dozen‑plus agents with version and sign‑in status. Plans, commands, diffs and approvals become clean cards instead of a wall of logs. |
| 📱 **Control from your phone** | Scan a code to pair. Watch progress, start sessions, dictate instructions, queue follow‑ups while an agent is still running. |
| ✅ **Approvals, human in the loop** | Risky operations stop and ask. Plan first, approve, then it edits. Dangerous commands always ask — even with "approve all" on. |
| 🔁 **Out of quota? Switch agents** | See which quota is used up and when it resets. Hand the task to another agent with an auto‑written handoff note — no model call, no quota spent. |
| 🖥️ **Remote desktop on your phone** | See the screen, tap, type, pinch to zoom. Your computer decides who may view or control, and always shows a stop button. |
| 🧾 **Delivery you can verify** | Every round ends with a delivery card: the instruction, changed files, checks that ran. "Done" is not "passed". |

## Features

### Multi‑agent workbench

Agents are discovered automatically; a missing one is one click to install, a signed‑out one is one click to sign in — also from your phone. Pick any model the agent offers, or type a custom model ID.

<div align="center"><img src="docs/images/workbench.jpg" alt="Multi-agent workbench" width="820"></div>

### Your phone is the remote

Pair with a one‑time code. The Android app and the iPhone web app both get push notifications. Start a session, talk instead of typing, add requirements while the agent is running. Chat history stays readable offline.

<div align="center"><img src="docs/images/phone.jpg" alt="Phone remote control" width="820"></div>

### Approval center

High‑risk operations pause until you tap Reject, Approve once or Always allow. "Plan first" mode lets an agent read and propose, and only touch files after you approve.

<div align="center"><img src="docs/images/approvals.jpg" alt="Approval center" width="820"></div>

### Remote desktop from your phone

For the moments an agent needs a click in a real window. Works per window, with clipboard sync and automatic reconnect. Permission is set on the computer only: off, view only, or view and control.

<div align="center"><img src="docs/images/remote-desktop.jpg" alt="Remote desktop on the phone" width="820"></div>

### Switch agents when quota runs out

<div align="center"><img src="docs/images/handoff.jpg" alt="Switch agents when quota runs out" width="820"></div>

### Delivery cards

<div align="center"><img src="docs/images/delivery.jpg" alt="Delivery card" width="820"></div>

### And more

<table>
<tr>
<td width="50%"><img src="docs/images/history.jpg" alt="Instruction history"><br><b>Instruction history & global search</b><br>Every session remembers what you asked. One search box across all agents' conversations.</td>
<td width="50%"><img src="docs/images/files.jpg" alt="Files on the phone"><br><b>Open what agents made, on your phone</b><br>Video, audio, PDF, images, browser screenshots. Chunked, resumable downloads; direct over LAN on the same Wi‑Fi.</td>
</tr>
<tr>
<td><img src="docs/images/catalog.jpg" alt="Skills and MCP catalog"><br><b>Skills & MCP catalog</b><br>Browse official Skills and remote MCP servers, preview, install into your agents in one click. One MCP setup can be shared across agents.</td>
<td><img src="docs/images/tray.jpg" alt="Tray control center"><br><b>System‑level notifications</b><br>The menu‑bar tray is a control center: running, failed, waiting for approval — one click to jump there.</td>
</tr>
<tr>
<td><img src="docs/images/away.jpg" alt="Stay online when away"><br><b>Away from the desk, still online</b><br>Launch at login, keep‑awake, run with the lid closed, a task board, and background updates on both computer and phone.</td>
<td valign="top"><br><b>Also in the box</b><br>
• Several computers in one phone; computers can drive each other<br>
• Sessions started elsewhere (terminal, agent apps) mirrored to your phone<br>
• Cross‑agent read‑only review with real Git diffs<br>
• Notes & to‑dos synced between computer and phone, with reminders<br>
• Unified Memory / Rules / Skills, shareable with a team<br>
• Team projects with on‑request access</td>
</tr>
</table>

## Supported agents

Claude Code · Codex · Kiro · Cursor · Gemini CLI · GitHub Copilot CLI · Kimi Code · Qwen Code · OpenCode · Qoder CLI · CodeBuddy · Aider · Amp

Integration depth differs by agent: some use the agent's official programmatic interface, others go through a CLI compatibility layer with fewer structured cards. Runrove shows the level next to each agent. You sign in to every agent **with your own account**, on your own computer.

## Download

Get the latest build from [**Releases**](../../releases/latest).

> A fresh build is being prepared — installers will be back on the Releases page shortly.

| Platform | File |
|----------|------|
| macOS · Apple Silicon | `Runrove-<version>-arm64.dmg` |
| macOS · Intel | `Runrove-<version>-x64.dmg` |
| Windows | `Runrove-Setup-<version>.exe` |
| Android | `Runrove-<version>.apk` |
| iPhone | No install needed — pair from **Devices** and add the web app to your Home Screen |

## Quick start

1. **Install on your computer** — download the macOS or Windows build above and open it.
2. **Connect your agents** — install and sign in to a coding agent (Claude Code, Codex, Kiro, Kimi, Copilot…) on that computer **with your own account**. Your code and agent accounts stay on your machine.
3. **Pair your phone** — open **Devices** in Runrove and use the QR code or one‑time code to connect your phone (install the `.apk`, or add it as a web app on iPhone).

That's it: start a session on the computer, put the phone in your pocket, and approve from wherever you are.

## Install notes

**macOS** — the app is ad‑hoc signed. On first launch macOS may say it "cannot be opened because the developer cannot be verified." Right‑click the app in Applications and choose **Open**, or run once:

```
xattr -dr com.apple.quarantine /Applications/Runrove.app
```

**Windows** — SmartScreen may warn on first run. Choose **More info → Run anyway**.

**Android** — allow installing from your browser or file manager, then open the `.apk`.

## Verify your download

Each release ships a `SHA256SUMS.txt`. Check a file against it, e.g. on macOS:

```
shasum -a 256 -c SHA256SUMS.txt
```

## FAQ

**Does my code go to the cloud?** No. Agents run on your computer with your own accounts. The relay only pairs devices and forwards messages between your computer and your phone.

**Do I need to open a port or set up a VPN?** No. The computer makes an outbound connection only.

**Is it an IDE?** No. Runrove does not replace your editor; it manages the agents that work next to it.

**Is it free?** Yes during the preview. See [LICENSE](LICENSE).

**Is the intro video in English?** Not yet — narration and on‑screen text are Chinese for now. The screenshots above come from it.

## Feedback

Send feedback from inside Runrove (replies show in the app), or [open an issue](../../issues) in this repository.
