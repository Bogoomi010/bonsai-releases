<div align="center">

[English](../README.md) | **한국어**

<img src="../app-icon.png" width="96" alt="Headland" />

# Headland

### git 저장소를 섬 지도로 그려 주는 git 클라이언트

카툰 바다, 섬 지도, 익숙한 commit 그래프 중 마음에 드는 화면으로 봅니다.

[![Release](https://img.shields.io/github/v/release/Bogoomi010/headland-releases?style=flat-square&color=8b5cf6)](../../../releases/latest)
[![Installer](https://img.shields.io/badge/%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC-6.3%20MB-2fbf7f?style=flat-square)](../../../releases/latest)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../../releases/latest)

**[내려받기](../../../releases/latest) | [문의](../../../issues)**

[화면 세 가지](#화면-세-가지) | [카툰 바다](#카툰-바다) | [마을](#섬마다-자라는-마을) | [섬 지도](#섬-지도) | [기존 히스토리 화면](#기존-히스토리-화면) | [적은 클릭](#적은-클릭) | [늘 최신](#늘-최신) | [안전](#안전) | [설치](#설치)

</div>

<div align="center">

<br />

<img src="assets/sea-day.png" width="920" alt="Headland 카툰 바다: 비스듬히 내려다본 바다 위에 branch 마다 섬 하나, 섬마다 마을, 현재 branch 에는 금테와 HEAD 칸의 등대" />

<br /><br />

</div>

---

branch 하나가 섬 하나, commit 하나가 칸 하나이고, 섬 위에는 commit 을 만든 사람들의 마을이 자랍니다. 어떤 branch 가 있는지, 어디서 갈라졌는지, 무엇이 merge 됐는지, 아직 push 하지 않은 것이 무엇인지 한눈에 보입니다. stage, commit, pull, push, stash 는 창 가장자리에 있어 한 번에 누릅니다.

## 화면 세 가지

<div align="center">
<img src="assets/views.png" width="920" alt="같은 저장소를 카툰 바다, 섬 지도, 기존 히스토리 화면으로 본 모습" />
</div>

| 카툰 바다 | 섬 지도 | 기존 히스토리 화면 |
|---|---|---|
| 섬 지도를 살아 움직이는 카툰으로. 섬마다 마을이 자라고, 배, 비행기, 등대가 git 에서 일어나는 일을 보여 줍니다. | branch 는 섬, commit 은 칸. 차분하고 깔끔한 지도. | 익숙한 commit 그래프. branch 와 원격 branch 가 함께 보입니다. |

마음에 드는 화면을 고르면 됩니다. ⚙ 설정의 **섬 지도** 를 켜면 히스토리에서 지도로 가고, 지도는 카툰 바다로 열립니다. 지도 설정에서 **단순한 지도** 를 켜면 섬 지도가 됩니다. 세 화면 모두 변경사항, pull, push, stash 버튼은 같습니다.

<div align="center">
<img src="assets/isle-normal.png" width="880" alt="섬 지도를 켠 노멀 화면: 도구 줄, branch 목록, 버튼까지 섬 테마" />
</div>

섬 지도를 켜면 메뉴, 버튼, 창까지 앱 화면 전체가 섬 테마로 바뀝니다(v0.1.49부터, 심플과 노멀 화면 모두). 섬 지도를 끄면 원래 화면 그대로입니다.

## 카툰 바다

<div align="center">
<img src="assets/sea.gif" width="880" alt="움직이는 카툰 바다: merge 선을 따라 오가는 돛단배, 섬 둘레의 물거품, 도는 등대 불빛, 바다에 떠올랐다 가라앉는 크라켄" />
</div>

같은 지도를 비스듬히 내려다본 카툰 바다로 그립니다. 섬 모양과 자리는 그대로이고, git 상태를 보여 주는 모습만 바뀝니다.

| 바다에서 | git 에서 |
|---|---|
| **섬** | branch. 칸 색은 섬 지도의 branch 색 그대로입니다. |
| **마을** | 그 branch 에 commit 을 만든 사람들. commit 이 쌓일수록 커집니다. |
| **금테와 등대** | 현재 branch. 등대는 HEAD 칸에 서 있고 불빛이 돕니다. |
| **점선 모래 칸** | 아직 push 하지 않은 commit. |
| **안개** | 원격에만 있는 commit. |
| **노란 깃발** | 자기 섬 없이 그 칸을 가리키는 다른 branch. |
| **tag 깃발** | tag 가 붙은 commit. |
| **점선 뱃길** | branch 가 갈라져 나온 곳. |
| **돛단배** | 최근 merge. merge 선을 따라 오갑니다. |
| **화물선** | 실제로 merge 나 push 를 한 순간. |
| **우편 비행기** | fetch, pull. 받아 온 commit 을 새 칸에 떨어뜨립니다. |

바다에는 잔물결과 구름이 흘러가고, 구름은 지도 위에 떠 있어 지도를 옮기면 함께 움직입니다.

### 섬마다 자라는 마을

<div align="center">
<img src="assets/sea-town.png" width="880" alt="본섬을 확대한 모습: 집, 농지, 풍차, 시장, 분수, 감시탑이 있는 마을과 HEAD 칸의 등대" />
</div>

섬은 commit 이 쌓일수록 마을이 됩니다(v0.1.44부터).

- **집.** 그 branch 에 commit 을 만든 사람마다 집이 생깁니다. 그 섬에 만든 commit 이 많을수록 천막, 작은 집, 큰 집이 되고, 지붕 색은 작성자 이름에서 정해집니다.
- **시설.** 섬의 commit 이 10개면 우물, 25개면 제재소, 60개면 풍차와 시장과 교회가 들어서고, 밭은 농지로 모여 있습니다. 더 큰 섬에는 대장간, 마을회관, 분수, 도서관이 차례로 생기고, 1000개에 성, 1500개에 대성당이 섭니다.
- **움직임.** 풍차가 돌고 대장간과 집 굴뚝에서 연기가 납니다. 바다에는 고래, 돌고래, 갈매기, 바다거북, 크라켄이 가끔 지나갑니다.

<div align="center">
<img src="assets/sea-town.gif" width="800" alt="마을을 확대한 모습: 풍차가 돌고 굴뚝에서 연기가 남" />
</div>

마을은 무작위가 아니라 commit 기록에서 정해지므로 같은 저장소는 늘 같은 모습이고, 섬이 자라도 이미 놓인 집은 그 자리에 있습니다. 지도 설정의 **섬 장식** 을 끄면 마을과 바다 생물을 그리지 않습니다.

### commit, merge, fetch

<div align="center">
<img src="assets/sea-commit.gif" width="800" alt="새 commit: 바닷가에 물결 고리가 퍼지고 새 칸이 솟고 등대가 새 칸으로 건너뜀" />
</div>

**commit.** 바닷가에 물결 고리가 퍼지고 새 칸이 솟으며, 등대가 새 칸으로 건너뜁니다.

<div align="center">
<img src="assets/sea-merge.gif" width="800" alt="merge: 컨테이너를 실은 화물선이 받는 섬 앞바다에 멈추고, 컨테이너가 새 칸으로 날아가 쌓인 뒤 색종이와 깃발이 솟음" />
</div>

**merge.** 컨테이너를 실은 화물선이 merge 한 branch 의 섬에서 받는 섬 앞바다까지 건너와 멈춥니다. 새 칸이 솟으면 컨테이너가 하나씩 그 칸으로 날아가 쌓이고, 색종이와 들어온 섬 색의 깃발이 솟습니다(v0.1.42부터). **push** 하면 화물선이 현재 branch 의 섬에서 origin 쪽으로 떠납니다.

<div align="center">
<img src="assets/sea-fetch.gif" width="880" alt="fetch: 등대가 원격 쪽을 비추고 우편 비행기가 받아 온 commit 을 새 칸에 떨어뜨림" />
</div>

**fetch, pull.** 등대가 원격 쪽을 비추고, 우편 비행기가 받아 온 commit 을 새 칸 자리에 떨어뜨린 뒤 origin 쪽으로 돌아갑니다(v0.1.49부터).

### 켜기와 하늘 고르기

<div align="center">
<img src="assets/sea-settings.png" width="880" alt="카툰 바다를 켠 지도 설정 판: 하늘, 움직임 FPS, 층마다 스위치" />
</div>

v0.1.39부터 지도는 카툰 바다로 열립니다. 지도 오른쪽 위 단추로 지도 설정을 열면 아래를 고를 수 있고, **단순한 지도** 를 켜면 카툰 없이 그립니다.

| | |
|---|---|
| **하늘** | 낮, 노을, 밤. 앱 테마를 따라가지 않습니다. |
| **움직임 FPS** | 끔, 15, 30(기본), 60, 최대(모니터 주사율). 낮출수록 컴퓨터를 덜 쓰고, 높이면 풍차가 더 부드럽게 돕니다. |
| **층별 켜고 끄기** | 잔물결, 물거품, 구름, 섬 장식, tag 깃발, 등대 불빛, 돛단배, 비행기와 화물선, 칸 움직임 효과. 원하지 않는 것은 끕니다. |

**merge 선** 을 끄면 돛단배도 사라집니다. 고른 값은 기억해 둡니다.

<div align="center">
<table>
<tr>
<td><img src="assets/sea-sunset.png" width="430" alt="노을 하늘의 카툰 바다" /></td>
<td><img src="assets/sea-night.png" width="430" alt="밤하늘의 카툰 바다" /></td>
</tr>
<tr>
<td align="center">노을</td>
<td align="center">밤(물결 일부가 야광으로 빛납니다)</td>
</tr>
</table>
</div>

## 섬 지도

<div align="center">
<img src="assets/explore.gif" width="880" alt="섬 지도를 확대하고 옮기며 칸에 마우스를 올려 commit 카드를 보는 모습" />
</div>

- **branch 하나, 섬 하나.** 섬 가운데가 오래된 commit, 바닷가가 최근 commit 입니다. 새 commit 은 바닷가에 칸으로 붙고, 다른 섬들은 제자리에 있습니다. merge 한 뒤 지운 branch 의 commit 은 받은 섬의 칸이 됩니다.
- **해역.** 원격 branch 의 섬은 remote 마다 큰 해역(ORIGIN 처럼)에, 이름의 첫 마디가 같은 섬(feature/a, feature/b)은 작은 해역에 모여 놓입니다.
- **다리와 merge 선.** 갈라져 나온 branch 는 점선 다리로 이어지고, merge 는 휜 선으로 그려집니다.
- **push 안 한 것, 원격에만 있는 것이 바로 보임.** push 하지 않은 commit 은 점선 테두리의 빈 칸이고, 원격에만 있는 commit 의 섬은 흐립니다.
- **지금 있는 곳.** 현재 branch 의 섬에는 굵은 보라 테두리가, HEAD 칸에는 보라 점과 고리가 있습니다.
- **움직이기.** 휠로 확대, 축소합니다. 가운데 버튼(휠)을 누른 채 끌어 옮기고, 빈 바다를 더블클릭하면 지도 전체가 보입니다.
- **자세히 보기.** 칸에 마우스를 올리면 제목, 해시, 날짜, 작성자가 적힌 카드가 뜹니다. 칸을 누르면 먼저 그 섬(branch)이 골라져 그 섬의 기록이 열리고, 고른 섬의 칸을 누르면 그 commit 의 세부와 바뀐 파일이 열립니다. 다른 branch 의 섬을 더블클릭하면 그 branch 로 checkout 합니다.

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
| **branch 선** | 갈라져 나온 자리를 잇는 점선을 보이거나 숨깁니다. |
| **merge 선** | 휜 merge 선을 보이거나 숨깁니다. |
| **칸 크기** | 0.5배에서 1.15배. |
| **선 굵기** | 0.5배에서 3배. 다리와 merge 선에 적용됩니다. |
| **단순한 지도** | 카툰 바다 대신 단순한 섬 지도로 그립니다. [카툰 바다](#카툰-바다) 참고. |

고른 값은 기억해 둡니다.

## 기존 히스토리 화면

<div align="center">
<img src="assets/switch.gif" width="880" alt="설정에서 섬 지도와 기존 히스토리 화면을 오가는 모습" />
</div>

commit 그래프가 더 편하다면 그대로 쓰면 됩니다. Headland 는 기존 히스토리 화면으로 열리고, ⚙ 설정의 **섬 지도** 를 켜면 지도로, 끄면 다시 히스토리로 돌아옵니다. 두 화면 모두 변경사항, pull, push, stash 버튼은 같습니다.

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/classic-dark.png" />
  <img src="assets/classic-light.png" width="880" alt="기존 히스토리 화면: branch, 원격 branch, commit 하지 않은 변경이 보이는 commit 그래프" />
</picture>
</div>

## 적은 클릭

| 하려는 일 | Headland 에서 |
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

- Headland 밖에서 한 commit, push, 파일 수정이 저절로 반영됩니다. 누를 새로고침 버튼이 없습니다.
- pull, push 버튼에 기다리는 commit 수가 보입니다.
- 저장소마다 자동 fetch(5, 10, 30분마다)를 켜면 원격의 새 작업이 알아서 보입니다.
- 히스토리는 내리는 만큼 commit 을 400개씩 불러와서 긴 히스토리도 짧은 것만큼 빨리 열립니다.
- Headland 새 버전은 뒤에서 받아 둡니다. 제목줄에 녹색 버튼이 뜨고, 한 번 누르면 새 버전으로 다시 켜집니다. 설정은 그대로입니다.

## 안전

- 폐기, 삭제, reset, rebase 는 실행할 명령을 먼저 보여 줍니다.
- 강제 push 와 `reset --hard` 는 없습니다.
- PC 에 있는 git 과 자격 증명을 그대로 씁니다. git 이나 ssh 가 비밀번호나 passphrase 를 물으면 그 질문을 창으로 보여 주고, 입력한 값은 git 에 바로 넘길 뿐 저장하지 않습니다.
- 모든 업데이트는 서명되어 있고, 서명이 맞지 않는 파일은 설치하지 않습니다.

## 설치

Windows 10 이상, 64비트, git 이 `PATH` 에 잡혀 있어야 합니다.

1. [최신 릴리스](../../../releases/latest)를 엽니다.
2. `Headland_x.y.z_x64-setup.exe`(6.3 MB)를 받아 실행합니다. 사용자 폴더에 설치되어 관리자 권한 창이 뜨지 않습니다.

아직 코드 서명이 없어서 SmartScreen 이 막으면 **추가 정보**, **실행** 을 차례로 누르세요.

⚙ 설정에서 화면 배치도 고를 수 있습니다. **심플**(기본, 히스토리나 지도만)과 **노멀**(도구 막대와 branch 지도)이 있고, 다크 모드도 있습니다. **움직임** 을 끄면 여닫는 효과와 섬 지도의 움직임이 모두 멈추고, **절전 모드** 를 켜면 다른 창을 쓰는 동안만 멈춥니다(최소화한 동안은 늘 멈춥니다). 언어는 English, 한국어, 日本語, 中文 을 지원합니다.

v0.1.72 까지의 이름은 Bonsai 였습니다. Bonsai 를 쓰고 있었다면 저절로 Headland 로 업데이트되고 설정은 그대로입니다.

<sub>화면과 녹화: Windows 11, 시연용 저장소. 카툰 바다와 화면 세 가지는 Bonsai v0.1.49(merge, fetch 장면은 v0.1.50), 나머지는 Bonsai v0.1.35.</sub>
