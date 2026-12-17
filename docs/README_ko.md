<div align="center">

[English](../README.md) | **한국어**

<img src="../app-icon.svg" width="96" alt="Bonsai" />

# Bonsai

### git 저장소를 섬 지도로 그려 주는 git 클라이언트

익숙한 commit 그래프 화면도 그대로 있고, 스위치 하나로 오갑니다.

[![Release](https://img.shields.io/github/v/release/Bogoomi010/bonsai-releases?style=flat-square&color=8b5cf6)](../../../releases/latest)
[![Installer](https://img.shields.io/badge/%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC-2.6%20MB-2fbf7f?style=flat-square)](../../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../../releases/latest)

**[내려받기](../../../releases/latest) | [문의](../../../issues)**

[섬 지도](#섬-지도) | [기존 히스토리 화면](#기존-히스토리-화면) | [적은 클릭](#적은-클릭) | [늘 최신](#늘-최신) | [안전](#안전) | [설치](#설치)

</div>

<div align="center">

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/map-dark.png" />
  <img src="assets/map-light.png" width="920" alt="Bonsai 섬 지도: branch 하나가 섬 하나, commit 하나가 육각형 칸 하나" />
</picture>

<br /><br />

</div>

---

branch 하나가 섬 하나, commit 하나가 칸 하나입니다. 어떤 branch 가 있는지, 어디서 갈라졌는지, 무엇이 merge 됐는지, 아직 push 하지 않은 것이 무엇인지 한눈에 보입니다. stage, commit, pull, push, stash 는 창 가장자리에 있어 한 번에 누릅니다.

## 섬 지도

<div align="center">
<img src="assets/explore.gif" width="880" alt="섬 지도를 확대하고 옮기며 칸에 마우스를 올려 commit 카드를 보는 모습" />
</div>

- **branch 하나, 섬 하나.** 섬 가운데가 오래된 commit, 바닷가가 최근 commit 입니다. 새 commit 은 바닷가에 칸으로 붙고, 다른 섬들은 제자리에 있습니다.
- **다리와 merge 선.** 갈라져 나온 branch 는 점선 다리로 이어지고, merge 는 휜 선으로 그려집니다.
- **push 안 한 것, 원격에만 있는 것이 바로 보임.** push 하지 않은 commit 은 점선 테두리의 빈 칸이고, 원격에만 있는 commit 의 섬은 흐립니다.
- **지금 있는 곳.** 현재 branch 의 섬에는 굵은 보라 테두리가, HEAD 칸에는 보라 점과 고리가 있습니다.
- **움직이기.** 휠로 확대, 축소합니다. 빈 바다를 끌거나 가운데 버튼을 누른 채 끌어 옮기고, 빈 바다를 더블클릭하면 지도 전체가 보입니다.
- **자세히 보기.** 칸에 마우스를 올리면 제목, 해시, 날짜, 작성자가 적힌 카드가 뜹니다. 칸을 누르면 그 섬의 기록과 commit 세부가 열리고, 다른 branch 의 섬을 더블클릭하면 그 branch 로 checkout 합니다.

### 섬을 끌어다 놓아 merge

<div align="center">
<img src="assets/merge.gif" width="880" alt="docs/onboarding 섬을 main 섬에 끌어다 놓아 merge 하는 모습" />
</div>

섬을 끌어 다른 로컬 branch 의 섬에 놓으면 merge 를 고르는 메뉴가 뜹니다(받는 branch 가 현재 branch 가 아니면 먼저 checkout). merge 창에서 `--no-ff`, `--squash` 를 고를 수 있습니다. 칸 하나에서 끌기 시작해 현재 branch 에 놓으면 그 commit 만 cherry-pick 할 수도 있습니다.

### 지도 꾸미기

<div align="center">
<img src="assets/settings.gif" width="880" alt="지도 설정 판에서 섬 간격을 넓히고 branch 이름을 끄는 모습" />
</div>

지도 오른쪽 위 단추로 지도 설정을 엽니다.

| | |
|---|---|
| **섬 간격** | 1배에서 3배. 섬 모양은 그대로 두고 서로 멀어집니다. |
| **branch 이름** | 섬 이름표를 보이거나 숨깁니다. |
| **merge 선** | 휜 merge 선을 보이거나 숨깁니다. |
| **칸 크기** | 0.5배에서 1.15배. |
| **선 굵기** | 0.5배에서 3배. 다리와 merge 선에 적용됩니다. |

고른 값은 기억해 둡니다.

## 기존 히스토리 화면

<div align="center">
<img src="assets/switch.gif" width="880" alt="설정에서 섬 지도와 기존 히스토리 화면을 오가는 모습" />
</div>

commit 그래프가 더 편하다면 그대로 쓰면 됩니다. Bonsai 는 기존 히스토리 화면으로 열리고, ⚙ 설정의 **섬 지도** 를 켜면 지도로, 끄면 다시 히스토리로 돌아옵니다. 두 화면 모두 변경사항, pull, push, stash 버튼은 같습니다.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/classic-dark.png" />
  <img src="assets/classic-light.png" width="880" alt="기존 히스토리 화면: branch, 원격 branch, commit 하지 않은 변경이 보이는 commit 그래프" />
</picture>
</div>

## 적은 클릭

| 하려는 일 | Bonsai 에서 |
|---|---|
| 파일 stage | Unstaged 에서 Staged 로 끌어 놓기, 또는 체크하고 **stage** |
| 일부 줄만 stage | diff 에서 줄을 고르고 **stage** |
| 여러 파일 체크 | 체크박스를 누른 채 아래로 끌기 |
| commit | 메시지를 쓰고 **commit**. 창은 저절로 닫힘 |
| branch merge | 그 섬을 받을 branch 의 섬에 끌어다 놓기 |
| branch 전환 | 그 섬을 더블클릭, 또는 branch 지도에서 더블클릭 |
| 원격 branch 추적 | 원격 branch 를 더블클릭 |
| commit 찾기 | `Ctrl+F`, `Enter` 와 `Shift+Enter` 로 이동 |
| 전부 stash | 버튼 하나, 새 파일까지 |
| commit 에 하는 모든 일 | 우클릭: checkout, merge, rebase, tag, branch, revert, cherry-pick, SHA 복사 |

## 늘 최신

- Bonsai 밖에서 한 commit, push, 파일 수정이 저절로 반영됩니다. 누를 새로고침 버튼이 없습니다.
- pull, push 버튼에 기다리는 commit 수가 보입니다.
- 저장소마다 자동 fetch(5, 10, 30분마다)를 켜면 원격의 새 작업이 알아서 보입니다.
- 히스토리는 내리는 만큼 commit 을 400개씩 불러와서 긴 히스토리도 짧은 것만큼 빨리 열립니다.
- Bonsai 새 버전은 뒤에서 받아 둡니다. 제목줄에 녹색 버튼이 뜨고, 한 번 누르면 새 버전으로 다시 켜집니다. 설정은 그대로입니다.

## 안전

- 폐기, 삭제, reset, rebase 는 실행할 명령을 먼저 보여 줍니다.
- 강제 push 와 `reset --hard` 는 없습니다.
- PC 에 있는 git 과 자격 증명을 그대로 씁니다. 비밀번호를 묻지 않습니다.
- 모든 업데이트는 서명되어 있고, 서명이 맞지 않는 파일은 설치하지 않습니다.

## 설치

Windows 10 이상, 64비트, git 이 `PATH` 에 잡혀 있어야 합니다.

1. [최신 릴리스](../../../releases/latest)를 엽니다.
2. `Bonsai_x.y.z_x64-setup.exe`(2.6 MB)를 받아 실행합니다. 사용자 폴더에 설치되어 관리자 권한 창이 뜨지 않습니다.

아직 코드 서명이 없어서 SmartScreen 이 막으면 **추가 정보**, **실행** 을 차례로 누르세요.

⚙ 설정에서 화면 배치도 고를 수 있습니다. **심플**(기본, 히스토리나 지도만)과 **노멀**(도구 막대와 branch 지도)이 있고, 다크 모드도 있습니다. 언어는 English, 한국어, 日本語, 中文 을 지원합니다.

<sub>화면과 녹화: Windows 11 에서 Bonsai v0.1.35, 시연용 저장소.</sub>
