<p align="center">
  <img src="assets/urim-icon.svg" alt="Urim" width="128" height="128">
</p>

<h1 align="center">Urim app</h1>

<p align="center">
  Your agents, on your computer. Available for Mac.
</p>

<p align="center">
  <a href="https://github.com/samjoch/urim.ai/releases/latest/download/Urim.dmg"><b>Download for Mac</b></a>
  ·
  <a href="https://github.com/samjoch/urim.ai/releases">All releases</a>
  ·
  <a href="https://urim.ai">urim.ai</a>
</p>

---

The Urim app lives in your menu bar and hands each job to Claude Code,
on your machine, under your own Claude account. You see what runs, and
every result comes back to you in Urim.

## Install on Mac

1. **Install.** Open `Urim.dmg` and drag Urim to Applications. The Urim
   mark appears in your menu bar, with no Dock icon.
2. **Connect.** In Urim, open **Settings › Local runtimes** and click
   **Connect a Mac**. Paste the code into the Urim app.
3. **Let it work.** The mark turns solid once the Mac is waiting for
   work. When your Mac sleeps, jobs wait for it.

## Before you start

- macOS 13 Ventura or later
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/setup),
  installed and signed in
- [Node.js](https://nodejs.org), which starts Claude Code for each job
- An owner account in your Urim organisation

## What it can touch

Each job runs in Claude Code's sandbox, kept apart from your own work.

- Only its own folder for each job, deleted after a day.
- Only the websites the agent needs for that job.
- None of your own Claude setup: no personal connectors, servers or git
  settings.
- The connection code stays in your macOS Keychain. **Disconnect**
  removes it.

Every release is signed with a Developer ID and notarized by Apple.
