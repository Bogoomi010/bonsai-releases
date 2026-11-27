<div align="center">

**English** | [한국어](docs/README_ko.md)

<img src="app-icon.svg" width="96" alt="Bonsai" />

# Bonsai

### A git client that opens in under a second and stays out of your way

[![Release](https://img.shields.io/github/v/release/Bogoomi010/bonsai-releases?style=flat-square&color=8b5cf6)](../../releases/latest)
[![Installer](https://img.shields.io/badge/installer-2.5%20MB-2fbf7f?style=flat-square)](../../releases/latest)
[![Startup](https://img.shields.io/badge/launch%20to%20graph-0.9%20s-2fbf7f?style=flat-square)](#fast)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../releases/latest)

**[Download](../../releases/latest) | [Issues](../../issues)**

[Fast](#fast) | [Fewer clicks](#fewer-clicks) | [Always current](#always-current) | [Safe](#safe) | [Install](#install)

</div>

<div align="center">

<br />

<img src="docs/assets/hero.png" width="920" alt="Bonsai: commit graph with branches, tags and uncommitted changes" />

<br /><br />

</div>

---

The history graph fills the window. What you do every day, stage, commit, pull, push, stash, sits on its edges, one click away. Everything else is a right-click away.

## Fast

| | |
|---|---|
| 📦 **2.5 MB installer** | Downloads in a blink. Installs into your user folder, no administrator prompt. |
| ⚡ **0.9 s to the graph** | From double-clicking the icon to a drawn graph of a repository with 742 commits and 120 refs. |
| 📜 **Endless scroll** | Commits load 400 at a time as you scroll, so big histories open as fast as small ones. |
| 🪶 **Small window** | Starts at 960x515, enough to see the graph without covering your editor. Pin it on top with one click. |

Measured with the release build on a Windows 11 PC, average of 4 cold starts.

## Fewer clicks

| To do this | In Bonsai |
|---|---|
| Stage files | Drag them from Unstaged to Staged, or check them and press **stage** |
| Stage only some lines | Pick the lines in the diff, press **stage** |
| Check many files | Hold the mouse on a checkbox and drag down |
| Commit | Type the message, press **commit**. The panel closes by itself |
| Switch branch | Double-click it in the branch map |
| Track a remote branch | Double-click the remote branch |
| Find a commit | `Ctrl+F`, then `Enter` and `Shift+Enter` to jump |
| Stash everything | One button, new files included |
| Anything on a commit | Right-click: checkout, merge, rebase, tag, branch, revert, cherry-pick, copy SHA |

## Always current

- Commits, pushes and edits made outside Bonsai show up on their own. There is no refresh button to press.
- Pull and push buttons show how many commits are waiting. Unpushed and unpulled commits look different in the graph.
- Turn on auto fetch per repository (every 5, 10 or 30 minutes) and see new remote work without asking.
- New Bonsai versions download in the background. A green button appears in the title bar; one click restarts you on the new version, settings kept.

## Safe

- Discard, delete, reset and rebase show the exact command before they run.
- No force push, no `reset --hard`.
- Bonsai uses the git and the credentials already on your PC. It never asks for a password.
- Every update is signed. A file with a wrong signature is not installed.

## Install

Windows 10 or later, 64-bit, with git on your `PATH`.

1. Open the [latest release](../../releases/latest).
2. Download `Bonsai_x.y.z_x64-setup.exe` and run it.

The installer is not code signed yet. If SmartScreen stops it, choose **More info**, then **Run anyway**.

Two layouts are built in: **Simple** (default, graph only) and **Normal** (toolbar and branch map). Switch in ⚙ Settings. The app speaks English, 한국어, 日本語 and 中文.

---
