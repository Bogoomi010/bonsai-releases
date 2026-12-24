<div align="center">

**English** | [한국어](docs/README_ko.md)

<img src="app-icon.png" width="96" alt="Headland" />

# Headland

### Your git repository, drawn as a map of islands

See it as a cartoon sea, a clean island map, or the classic commit graph.

[![Release](https://img.shields.io/github/v/release/Bogoomi010/headland-releases?style=flat-square&color=8b5cf6)](../../releases/latest)
[![Installer](https://img.shields.io/badge/installer-6.3%20MB-2fbf7f?style=flat-square)](../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../releases/latest)

**[Download](../../releases/latest) | [Issues](../../issues)**

[Three views](#three-views) | [Cartoon sea](#cartoon-sea) | [Villages](#a-village-on-every-island) | [Island map](#island-map) | [Classic history](#classic-history) | [Fewer clicks](#fewer-clicks) | [Always current](#always-current) | [Safe](#safe) | [Install](#install)

</div>

<div align="center">

<br />

<img src="docs/assets/sea-day.png" width="920" alt="Headland cartoon sea: a tilted view of a sea where each branch is an island with its own village, the current branch has a gold rim and a lighthouse on HEAD" />

<br /><br />

</div>

---

Every branch is an island, every commit is a tile, and a village of the people who made those commits grows on top. You see at a glance which branches exist, where they forked, what has been merged, and what you have not pushed yet. Stage, commit, pull, push and stash sit on the edges of the window, one click away.

## Three views

<div align="center">
<img src="docs/assets/views.png" width="920" alt="The same repository in the three views: cartoon sea, island map and classic history" />
</div>

| Cartoon sea | Island map | Classic history |
|---|---|---|
| The island map as a living cartoon: a village grows on every island, and boats, planes and a lighthouse show what git is doing. | Branches as islands and commits as tiles, flat and quiet. | The commit graph you already know, with branches and remote branches. |

Pick the one you like. Turn on **Island map** in ⚙ Settings to leave the classic history; the map opens as the cartoon sea. Turn on **Plain map** in the map settings for the clean island map. All three share the same buttons for changes, pull, push and stash.

<div align="center">
<img src="docs/assets/isle-normal.png" width="880" alt="The Normal layout with the island map on: toolbar, branch list and buttons in the island theme" />
</div>

With the island map on, the whole app takes the island theme: menus, buttons and dialogs too (since v0.1.49, in both the Simple and the Normal layout). Turn the island map off and the app looks as it did before.

## Cartoon sea

<div align="center">
<img src="docs/assets/sea.gif" width="880" alt="Cartoon sea in motion: sailboats crossing merge lines, surf around the islands, a turning lighthouse beam and a kraken surfacing and sinking" />
</div>

The same map, drawn as a cartoon sea seen from above at an angle. Islands keep their shape and their place; what changes is how git state is shown.

| On the sea | In git |
|---|---|
| **Island** | A branch. Tiles keep the branch color of the island map. |
| **Village** | The people who made commits on that branch. It grows as commits pile up. |
| **Gold rim and lighthouse** | The current branch. The lighthouse stands on the HEAD tile and its beam turns. |
| **Dashed sand tile** | A commit you have not pushed. |
| **Fog** | Commits that exist only on the remote. |
| **Yellow flag** | Another branch that points at that tile and has no island of its own. |
| **Tag flag** | A commit with a tag. |
| **Dotted sea lane** | Where a branch forked off. |
| **Sailboat** | A recent merge, sailing along its merge line. |
| **Cargo ship** | The moment you merge or push. |
| **Mail plane** | A fetch or pull. It drops the commits it brought onto their new tiles. |

Ripples and clouds drift across the sea. The clouds float over the map, so they move with it when you pan.

### A village on every island

<div align="center">
<img src="docs/assets/sea-town.png" width="880" alt="The main island up close: a village with houses, farmland, a windmill, a market, a fountain and a watchtower, and the lighthouse on HEAD" />
</div>

An island turns into a village as its commits pile up (since v0.1.44).

- **Houses.** Everyone who made a commit on the branch gets a house. The more commits they made on that island, the bigger it is: a tent, a small house, then a large house. The roof color comes from the author's name.
- **Buildings.** An island gets a well at 10 commits, a lumber mill at 25, and a windmill, a market and a church at 60. Fields gather into farmland. Larger islands add a blacksmith, a town hall, a fountain and a library one by one, then a castle at 1000 commits and a cathedral at 1500.
- **Motion.** The windmill turns and smoke rises from the blacksmith and from chimneys. Now and then a whale, dolphins, seagulls, a sea turtle or a kraken passes by.

<div align="center">
<img src="docs/assets/sea-town.gif" width="800" alt="The village up close: the windmill turning and smoke rising from chimneys" />
</div>

The village is not random. It is worked out from the commit history, so the same repository always looks the same, and houses that are already there stay put as the island grows. Turn off **Island decorations** in the map settings to draw neither the villages nor the sea creatures.

### Commit, merge, fetch

<div align="center">
<img src="docs/assets/sea-commit.gif" width="800" alt="A new commit: a ripple on the shore, the new tile rises and the lighthouse hops onto it" />
</div>

**Commit.** A ripple spreads on the shore, the new tile rises, and the lighthouse hops onto it.

<div align="center">
<img src="docs/assets/sea-merge.gif" width="800" alt="A merge: a cargo ship loaded with containers stops off the receiving island, the containers fly onto the new tile, then confetti and a flag pop up" />
</div>

**Merge.** A cargo ship loaded with containers crosses from the merged branch and stops just off the receiving island. When the new tile rises, the containers fly onto it one by one, then confetti and a flag in the color of the merged island pop up (since v0.1.42). On **push**, a cargo ship leaves your current island for the origin.

<div align="center">
<img src="docs/assets/sea-fetch.gif" width="880" alt="A fetch: the lighthouse lights up the remote side and a mail plane drops the fetched commits onto their new tiles" />
</div>

**Fetch, pull.** The lighthouse lights up the remote side, and a mail plane drops the commits it brought where their new tiles go, then heads back toward the origin (since v0.1.49).

### Turn it on, pick a sky

<div align="center">
<img src="docs/assets/sea-settings.png" width="880" alt="Map settings panel with Cartoon sea turned on: sky, motion FPS and a switch for each layer" />
</div>

Since v0.1.39 the map opens as the cartoon sea; turn on **Plain map** in the map settings to draw it without. Open the map settings (the button at the top right of the map) to choose:

| | |
|---|---|
| **Sky** | Day, Sunset or Night. It does not follow the app theme. |
| **Motion FPS** | Off, 15, 30 (default), 60 or Max (your monitor's refresh rate). Lower uses less of your computer; higher makes the windmill turn more smoothly. |
| **Layers** | Ripples, Surf, Clouds, Island decorations, tag flags, Lighthouse beam, Sailboats, Planes and cargo ships, Tile effects. Turn off any you do not want. |

Turning off **Merge lines** also removes the sailboats. Your choices are remembered.

<div align="center">
<table>
<tr>
<td><img src="docs/assets/sea-sunset.png" width="430" alt="Cartoon sea with the sunset sky" /></td>
<td><img src="docs/assets/sea-night.png" width="430" alt="Cartoon sea with the night sky" /></td>
</tr>
<tr>
<td align="center">Sunset</td>
<td align="center">Night (some ripples glow)</td>
</tr>
</table>
</div>

## Island map

<div align="center">
<img src="docs/assets/explore.gif" width="880" alt="Zooming and panning the island map, hovering tiles to see commit cards" />
</div>

- **One branch, one island.** The oldest commits sit in the middle, the newest on the shore. A new commit adds a tile on the shore; the other islands stay where they are. Commits from a branch you merged and then deleted become tiles of the island that received them.
- **Seas.** Islands of remote branches gather in one large sea per remote (such as ORIGIN). Islands whose names share a first part (feature/a, feature/b) gather in a smaller sea.
- **Bridges and merge lines.** A branch that forked off is joined to its parent by a dotted bridge. Merges are drawn as curved lines.
- **Unpushed and remote-only at a glance.** Commits you have not pushed are dashed, empty tiles. Islands with commits that only exist on the remote are pale.
- **Where you are.** The current branch has a bold purple outline. HEAD is a purple dot with a ring.
- **Move around.** Scroll to zoom. Hold the middle button (wheel) and drag to pan. Double-click the sea to see the whole map.
- **Look closer.** Hover a tile for a card with the message, hash, date and author. Click a tile to select its island (branch) and open that island's history; click a tile of the selected island to open that commit's details and changed files. Double-click another branch's island to check it out.

### Drag a branch onto another to merge

<div align="center">
<img src="docs/assets/merge.gif" width="880" alt="Dragging the docs/onboarding island onto main and merging it" />
</div>

Pick up an island and drop it on another local branch. Headland offers to merge it (checking out the target first if it is not the current branch) and opens the merge dialog, where you can choose `--no-ff` or `--squash`. Drag from a single tile onto the current branch and you can cherry-pick just that commit.

### Make the map yours

<div align="center">
<img src="docs/assets/settings.gif" width="880" alt="Map settings panel: widening island spacing and hiding branch names" />
</div>

The button at the top right of the map opens the map settings:

| | |
|---|---|
| **Island spacing** | 1x to 3x. Islands keep their shape and move apart. |
| **Branch names** | Show or hide the island labels. |
| **Branch lines** | Show or hide the dotted lines to where branches forked off. |
| **Merge lines** | Show or hide the curved merge lines. |
| **Tile size** | 0.5x to 1.15x. |
| **Line width** | 0.5x to 3x, for bridges and merge lines. |
| **Plain map** | Draws the clean island map instead of the cartoon sea. See [Cartoon sea](#cartoon-sea). |

Your choices are remembered.

## Classic history

<div align="center">
<img src="docs/assets/switch.gif" width="880" alt="Switching between the island map and the classic history in Settings" />
</div>

Prefer a commit graph? Headland opens with the classic history view. Turn on **Island map** in ⚙ Settings to switch to the map, and turn it off to come back. Both views share the same buttons for changes, pull, push and stash.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/classic-dark.png" />
  <img src="docs/assets/classic-light.png" width="880" alt="Classic history view: commit graph with branches, remote branches and uncommitted changes" />
</picture>
</div>

## Fewer clicks

| To do this | In Headland |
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

- Commits, pushes and edits made outside Headland show up on their own. There is no refresh button to press.
- Pull and push buttons show how many commits are waiting.
- Turn on auto fetch per repository (every 5, 10 or 30 minutes) and see new remote work without asking.
- The history loads 400 commits at a time as you scroll, so big histories open as fast as small ones.
- New Headland versions download in the background. A green button appears in the title bar; one click restarts you on the new version, settings kept.

## Safe

- Discard, delete, reset and rebase show the exact command before they run.
- No force push, no `reset --hard`.
- Headland uses the git and the credentials already on your PC. When git or ssh asks for a password or passphrase, Headland shows the question, passes your answer straight to git and does not save it.
- Every update is signed. A file with a wrong signature is not installed.

## Install

Windows 10 or later, 64-bit, with git on your `PATH`.

1. Open the [latest release](../../releases/latest).
2. Download `Headland_x.y.z_x64-setup.exe` (6.3 MB) and run it. It installs into your user folder, no administrator prompt.

The installer is not code signed yet. If SmartScreen stops it, choose **More info**, then **Run anyway**.

In ⚙ Settings you can also pick a layout, **Simple** (default, history or map only) or **Normal** (toolbar and branch map), and dark mode. Turn off **Motion** to stop the opening and closing effects and all motion on the island map, or turn on **Power saving mode** to stop them only while you work in other windows (they always stop while the window is minimized). The app speaks English, 한국어, 日本語 and 中文.

Headland was called Bonsai up to v0.1.72. If you have Bonsai, it updates to Headland by itself and keeps your settings.

<sub>Screenshots and recordings on Windows 11, with a demo repository. Cartoon sea and the three views: Bonsai v0.1.49 (merge and fetch scenes: v0.1.50). Others: Bonsai v0.1.35.</sub>
