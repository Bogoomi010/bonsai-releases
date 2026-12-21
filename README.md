<div align="center">

**English** | [한국어](docs/README_ko.md)

<img src="app-icon.svg" width="96" alt="Bonsai" />

# Bonsai

### Your git repository, drawn as a map of islands

See it as a cartoon sea, a clean island map, or the classic commit graph.

[![Release](https://img.shields.io/github/v/release/Bogoomi010/bonsai-releases?style=flat-square&color=8b5cf6)](../../releases/latest)
[![Installer](https://img.shields.io/badge/installer-2.6%20MB-2fbf7f?style=flat-square)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../releases/latest)

**[Download](../../releases/latest) | [Issues](../../issues)**

[Three views](#three-views) | [Cartoon sea](#cartoon-sea) | [Island map](#island-map) | [Classic history](#classic-history) | [Fewer clicks](#fewer-clicks) | [Always current](#always-current) | [Safe](#safe) | [Install](#install)

</div>

<div align="center">

<br />

<img src="docs/assets/sea-day.png" width="920" alt="Bonsai cartoon sea: each branch is an island in a cartoon sea, the current branch has a gold rim and a lighthouse on HEAD" />

<br /><br />

</div>

---

Every branch is an island and every commit is a tile. You see at a glance which branches exist, where they forked, what has been merged, and what you have not pushed yet. Stage, commit, pull, push and stash sit on the edges of the window, one click away.

## Three views

<div align="center">
<img src="docs/assets/views.png" width="920" alt="The same repository in the three views: cartoon sea, island map and classic history" />
</div>

| Cartoon sea | Island map | Classic history |
|---|---|---|
| The island map as a living cartoon: boats, planes, clouds and a lighthouse show what git is doing. | Branches as islands and commits as tiles, flat and quiet. | The commit graph you already know, with branches and remote branches. |

Pick the one you like. Turn on **Island map** in ⚙ Settings to leave the classic history; the map opens as the cartoon sea. Turn on **Plain map** in the map settings for the clean island map. All three share the same buttons for changes, pull, push and stash.

## Cartoon sea

<div align="center">
<img src="docs/assets/sea.gif" width="880" alt="Cartoon sea in motion: sailboats crossing merge lines, drifting clouds, surf around the islands and a turning lighthouse beam" />
</div>

The same map, drawn as a cartoon sea. Islands keep their shape and their place; what changes is how git state is shown.

| On the sea | In git |
|---|---|
| **Island** | A branch. Tiles keep the branch color of the island map. |
| **Gold rim and lighthouse** | The current branch. The lighthouse stands on the HEAD tile and its beam turns. |
| **Dashed sand tile** | A commit you have not pushed. |
| **Fog** | Commits that exist only on the remote. |
| **Yellow flag** | Another branch that points at that tile and has no island of its own. |
| **Dotted sea lane** | Where a branch forked off. |
| **Sailboat** | A recent merge, sailing along its merge line. |
| **Cargo ship** | The moment you merge or push. |
| **Plane** | A fetch or pull, flying in from the origin side. |

Trees, houses and mountains dot the islands, and ripples and clouds drift across the sea.

### Commit, merge, fetch

<div align="center">
<img src="docs/assets/sea-commit.gif" width="800" alt="A new commit: a ripple on the shore, the new tile rises and the lighthouse hops onto it" />
</div>

**Commit.** A ripple spreads on the shore, the new tile rises, and the lighthouse hops onto it.

<div align="center">
<img src="docs/assets/sea-merge.gif" width="800" alt="A merge: a cargo ship crosses from the docs/onboarding island to main, a container lands as the new tile and confetti bursts" />
</div>

**Merge.** A cargo ship carries containers from the merged branch to the receiving island. One container lands as the merge commit. On **push**, a cargo ship leaves your current island for the origin.

<div align="center">
<img src="docs/assets/sea-fetch.gif" width="880" alt="A fetch: a plane flies in from the top right and drops parachute crates onto the island with new remote commits" />
</div>

**Fetch.** A plane flies in from the origin side and drops parachute crates where new remote commits arrived. They land as foggy tiles.

### Turn it on, pick a sky

<div align="center">
<img src="docs/assets/sea-settings.png" width="880" alt="Map settings panel with Cartoon sea turned on: sky, motion FPS and a switch for each layer" />
</div>

Since v0.1.39 the map opens as the cartoon sea; turn on **Plain map** in the map settings to draw it without. Open the map settings (the button at the top right of the map) to choose:

| | |
|---|---|
| **Sky** | Day, Sunset or Night. It does not follow the app theme. |
| **Motion FPS** | 15, 30, 60 (default) or Max (your monitor's refresh rate). |
| **Layers** | Ripples, Surf, Clouds, Island decorations, Lighthouse beam, Sailboats, Planes and cargo ships, Tile effects. Turn off any you do not want. |

Turning off **Merge lines** also removes the sailboats. Your choices are remembered.

<div align="center">
<table>
<tr>
<td><img src="docs/assets/sea-sunset.png" width="430" alt="Cartoon sea with the sunset sky" /></td>
<td><img src="docs/assets/sea-night.png" width="430" alt="Cartoon sea with the night sky" /></td>
</tr>
<tr>
<td align="center">Sunset</td>
<td align="center">Night</td>
</tr>
</table>
</div>

## Island map

<div align="center">
<img src="docs/assets/explore.gif" width="880" alt="Zooming and panning the island map, hovering tiles to see commit cards" />
</div>

- **One branch, one island.** The oldest commits sit in the middle, the newest on the shore. A new commit adds a tile on the shore; the other islands stay where they are.
- **Bridges and merge lines.** A branch that forked off is joined to its parent by a dotted bridge. Merges are drawn as curved lines.
- **Unpushed and remote-only at a glance.** Commits you have not pushed are dashed, empty tiles. Islands with commits that only exist on the remote are pale.
- **Where you are.** The current branch has a bold purple outline. HEAD is a purple dot with a ring.
- **Move around.** Scroll to zoom. Hold the middle button (wheel) and drag to pan. Double-click the sea to see the whole map.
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
| **Plain map** | Draws the clean island map instead of the cartoon sea. See [Cartoon sea](#cartoon-sea). |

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

In ⚙ Settings you can also pick a layout, **Simple** (default, history or map only) or **Normal** (toolbar and branch map), and dark mode. Turn on **Pause motion when not focused** to stop the animations while you work in other windows (since v0.1.41; they always stop while the window is minimized). The app speaks English, 한국어, 日本語 and 中文.

<sub>Screenshots and recordings on Windows 11, with a demo repository. Cartoon sea and the three views: Bonsai v0.1.37. Others: Bonsai v0.1.35.</sub>
