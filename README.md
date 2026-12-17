<div align="center">

**English** | [한국어](docs/README_ko.md)

<img src="app-icon.svg" width="96" alt="Bonsai" />

# Bonsai

### Your git repository, drawn as a map of islands

The classic commit graph is still there, one switch away.

[![Release](https://img.shields.io/github/v/release/Bogoomi010/bonsai-releases?style=flat-square&color=8b5cf6)](../../releases/latest)
[![Installer](https://img.shields.io/badge/installer-2.6%20MB-2fbf7f?style=flat-square)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../releases/latest)

**[Download](../../releases/latest) | [Issues](../../issues)**

[Island map](#island-map) | [Classic history](#classic-history) | [Fewer clicks](#fewer-clicks) | [Always current](#always-current) | [Safe](#safe) | [Install](#install)

</div>

<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/map-dark.png" />
  <img src="docs/assets/map-light.png" width="920" alt="Bonsai island map: each branch is an island, each commit a hexagon tile" />
</picture>

<br /><br />

</div>

---

Every branch is an island and every commit is a tile. You see at a glance which branches exist, where they forked, what has been merged, and what you have not pushed yet. Stage, commit, pull, push and stash sit on the edges of the window, one click away.

## Island map

<div align="center">
<img src="docs/assets/explore.gif" width="880" alt="Zooming and panning the island map, hovering tiles to see commit cards" />
</div>

- **One branch, one island.** The oldest commits sit in the middle, the newest on the shore. A new commit adds a tile on the shore; the other islands stay where they are.
- **Bridges and merge lines.** A branch that forked off is joined to its parent by a dotted bridge. Merges are drawn as curved lines.
- **Unpushed and remote-only at a glance.** Commits you have not pushed are dashed, empty tiles. Islands with commits that only exist on the remote are pale.
- **Where you are.** The current branch has a bold purple outline. HEAD is a purple dot with a ring.
- **Move around.** Scroll to zoom. Drag the empty sea, or hold the middle button, to pan. Double-click the sea to see the whole map.
- **Look closer.** Hover a tile for a card with the message, hash, date and author. Click it to open the history of that island and the commit details. Double-click another branch's island to check it out.

### Drag a branch onto another to merge

<div align="center">
<img src="docs/assets/merge.gif" width="880" alt="Dragging the docs/onboarding island onto main and merging it" />
</div>

Pick up an island and drop it on another local branch. Bonsai offers to merge it (checking out the target first if it is not the current branch) and opens the merge dialog, where you can choose `--no-ff` or `--squash`. Drag from a single tile onto the current branch and you can cherry-pick just that commit.

### Make the map yours

<div align="center">
<img src="docs/assets/settings.gif" width="880" alt="Map settings panel: widening island spacing and hiding branch names" />
</div>

The button at the top right of the map opens the map settings:

| | |
|---|---|
| **Island spacing** | 1x to 3x. Islands keep their shape and move apart. |
| **Branch names** | Show or hide the island labels. |
| **Merge lines** | Show or hide the curved merge lines. |
| **Tile size** | 0.5x to 1.15x. |
| **Line width** | 0.5x to 3x, for bridges and merge lines. |

Your choices are remembered.

## Classic history

<div align="center">
<img src="docs/assets/switch.gif" width="880" alt="Switching between the island map and the classic history in Settings" />
</div>

Prefer a commit graph? Bonsai opens with the classic history view. Turn on **Island map** in ⚙ Settings to switch to the map, and turn it off to come back. Both views share the same buttons for changes, pull, push and stash.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/classic-dark.png" />
  <img src="docs/assets/classic-light.png" width="880" alt="Classic history view: commit graph with branches, remote branches and uncommitted changes" />
</picture>
</div>

## Fewer clicks

| To do this | In Bonsai |
|---|---|
| Stage files | Drag them from Unstaged to Staged, or check them and press **stage** |
| Stage only some lines | Pick the lines in the diff, press **stage** |
| Check many files | Hold the mouse on a checkbox and drag down |
| Commit | Type the message, press **commit**. The panel closes by itself |
| Merge a branch | Drag its island onto the branch that should receive it |
| Switch branch | Double-click its island, or double-click it in the branch map |
| Track a remote branch | Double-click the remote branch |
| Find a commit | `Ctrl+F`, then `Enter` and `Shift+Enter` to jump |
| Stash everything | One button, new files included |
| Anything on a commit | Right-click: checkout, merge, rebase, tag, branch, revert, cherry-pick, copy SHA |

## Always current

- Commits, pushes and edits made outside Bonsai show up on their own. There is no refresh button to press.
- Pull and push buttons show how many commits are waiting.
- Turn on auto fetch per repository (every 5, 10 or 30 minutes) and see new remote work without asking.
- The history loads 400 commits at a time as you scroll, so big histories open as fast as small ones.
- New Bonsai versions download in the background. A green button appears in the title bar; one click restarts you on the new version, settings kept.

## Safe

- Discard, delete, reset and rebase show the exact command before they run.
- No force push, no `reset --hard`.
- Bonsai uses the git and the credentials already on your PC. It never asks for a password.
- Every update is signed. A file with a wrong signature is not installed.

## Install

Windows 10 or later, 64-bit, with git on your `PATH`.

1. Open the [latest release](../../releases/latest).
2. Download `Bonsai_x.y.z_x64-setup.exe` (2.6 MB) and run it. It installs into your user folder, no administrator prompt.

The installer is not code signed yet. If SmartScreen stops it, choose **More info**, then **Run anyway**.

In ⚙ Settings you can also pick a layout, **Simple** (default, history or map only) or **Normal** (toolbar and branch map), and dark mode. The app speaks English, 한국어, 日本語 and 中文.

<sub>Screenshots and recordings: Bonsai v0.1.35 on Windows 11, with a demo repository.</sub>
