<div align="center">

**English** | [한국어](docs/README_ko.md)

<img src="app-icon.svg" width="96" alt="Bonsai" />

# Bonsai

### A git client that draws your history as a picture

[![Release](https://img.shields.io/github/v/release/Bogoomi010/bonsai-releases?style=flat-square&color=8b5cf6)](../../releases/latest)
[![Tauri](https://img.shields.io/badge/Tauri-2-24C8D8?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Rust](https://img.shields.io/badge/Rust-backend-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../releases/latest)

**[Download](../../releases/latest) | [Issues](../../issues)**

[Why](#why) | [Features](#features) | [Two layouts](#two-layouts) | [Install](#install) | [Updates](#updates) | [Stack](#stack)

</div>

> [!NOTE]
> Bonsai only runs the git already on your PC, with the credentials git already has. It never asks for a password and has no force push button.

<div align="center">

<br />

<img src="docs/assets/hero.png" width="920" alt="Bonsai: commit graph with branches, tags and uncommitted changes" />

<br /><br />

</div>

---

Most git clients are a toolbar of fifty buttons around a small list of commits. Bonsai turns that around: the history graph fills the window, and the few things you do every day (stage, commit, pull, push, stash) sit on its top and bottom edges.

The name comes from the tree: take a big git client, trim away what you rarely use, and shape what is left.

## Why

| | |
|---|---|
| 🌳 **History first** | Branches get their own colors, merges curve back in, and the current branch breathes. Unpushed and unpulled commits are drawn differently. |
| ✂️ **Partial stage** | Stage a single hunk or just the lines you pick. Works on CP949 and CRLF files because the patch is built from git's own bytes. |
| 🖱️ **Drag to stage** | Drag files between Unstaged and Staged. Paint checkboxes by dragging down a list. |
| 🔒 **Careful by default** | Discard, delete, reset and rebase show the exact command first. No `--force`, no `reset --hard`. |
| ⚡ **Live** | Commits, pushes and edits made outside Bonsai show up on their own. |
| 🌐 **4 languages** | English, 한국어, 日本語, 中文. git terms stay in English everywhere. |

## Features

| Area | What you get |
|---|---|
| Graph | Lane colors per branch, focus mode (ancestors and descendants only), restored names of deleted branches from merge messages, 400 commits at a time |
| Branch map | Local, remote and tag trees with folders, ahead and behind counts, tracking chips, right-click menus for checkout, merge, rebase, rename, delete |
| Changes | Side by side Unstaged and Staged cards, hunk and line staging, image, HTML and PDF previews, unified or split diff |
| Commit menu | Checkout, merge, rebase onto, tag, new branch, reset (soft or mixed), revert, cherry-pick, copy SHA |
| Search | Ctrl+F over messages, authors, hashes, or file paths |
| Remotes | fetch, pull, push with a branch picker, optional auto fetch, progress and readable error hints |
| Ignore list | Edit `.gitignore` inside the app, see what each rule matches, test a path |
| Look | Dark and light themes, your own background picture, pin the window on top |

## Two layouts

| Layout | For |
|---|---|
| **Simple** (default) | The graph is the whole window. Controls live on the top and bottom edges. Starts as a small window. |
| **Normal** | A classic toolbar and a branch map on the left, like the clients you know. |

Switch anytime from ⚙ Settings. Open repositories stay open.

## Install

Windows 10 or later, 64-bit.

1. Open the [latest release](../../releases/latest).
2. Download `Bonsai_x.y.z_x64-setup.exe` and run it.

Bonsai installs into your user folder, so it needs no administrator rights. The installer is not code signed yet: if SmartScreen stops it, choose **More info** and then **Run anyway**.

git must be installed and on your `PATH`.

## Updates

Bonsai checks this page each time it starts. When a new version is out, it downloads it in the background and a green download button appears in the title bar. Click it and Bonsai restarts on the new version. Your settings are kept.

Every update is signed, and Bonsai refuses a file whose signature does not match.

## Stack

| Layer | Used |
|---|---|
| Shell | [Tauri 2](https://tauri.app) (Rust) |
| UI | [React 19](https://react.dev) + TypeScript |
| Styling | [Tailwind CSS 4](https://tailwindcss.com) |
| Bundler | [Vite](https://vite.dev) |
| Updates | [tauri-plugin-updater](https://v2.tauri.app/plugin/updater/) |

The source code is private. This repository only hosts releases.

---
