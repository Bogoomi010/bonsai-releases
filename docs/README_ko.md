<div align="center">

[English](../README.md) | **한국어**

<img src="../app-icon.svg" width="96" alt="Bonsai" />

# Bonsai

### 1초 안에 열리고, 손이 덜 가는 git 클라이언트

[![Release](https://img.shields.io/github/v/release/Bogoomi010/bonsai-releases?style=flat-square&color=8b5cf6)](../../../releases/latest)
[![Installer](https://img.shields.io/badge/%EC%84%A4%EC%B9%98%20%ED%8C%8C%EC%9D%BC-2.5%20MB-2fbf7f?style=flat-square)](../../../releases/latest)
[![Startup](https://img.shields.io/badge/%EC%8B%A4%ED%96%89%EB%B6%80%ED%84%B0%20%EA%B7%B8%EB%9E%98%ED%94%84%EA%B9%8C%EC%A7%80-0.9%EC%B4%88-2fbf7f?style=flat-square)](#빠름)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../../releases/latest)

**[내려받기](../../../releases/latest) | [이슈](../../../issues)**

[빠름](#빠름) | [적은 클릭](#적은-클릭) | [늘 최신](#늘-최신) | [안전](#안전) | [설치](#설치)

</div>

<div align="center">

<br />

<img src="assets/hero.png" width="920" alt="Bonsai: branch, tag, 아직 commit 안 한 변경이 보이는 commit 그래프" />

<br /><br />

</div>

---

히스토리 그래프가 창을 채웁니다. 매일 하는 일(stage, commit, pull, push, stash)은 테두리에 있어 한 번 누르면 되고, 나머지는 우클릭 한 번이면 됩니다.

## 빠름

| | |
|---|---|
| 📦 **설치 파일 2.5 MB** | 금방 받습니다. 사용자 폴더에 설치되어 관리자 권한 창이 뜨지 않습니다. |
| ⚡ **0.9초 만에 그래프** | 아이콘을 더블클릭해서 commit 742개, ref 120개인 저장소의 그래프가 그려지기까지. |
| 📜 **내리는 만큼 불러오기** | commit 을 400개씩 불러와서 긴 히스토리도 짧은 것만큼 빨리 열립니다. |
| 🪶 **작은 창** | 960x515 로 시작해서 편집기를 가리지 않고 그래프를 봅니다. 한 번 눌러 항상 위에 고정할 수 있습니다. |

배포본으로, Windows 11 PC 에서 처음 실행 4번의 평균입니다.

## 적은 클릭

| 하려는 일 | Bonsai 에서 |
|---|---|
| 파일 stage | Unstaged 에서 Staged 로 끌어 놓기, 또는 체크하고 **stage** |
| 일부 줄만 stage | diff 에서 줄을 고르고 **stage** |
| 여러 파일 체크 | 체크박스를 누른 채 아래로 끌기 |
| commit | 메시지를 쓰고 **commit**. 창은 저절로 닫힘 |
| branch 전환 | branch 지도에서 더블클릭 |
| 원격 branch 추적 | 원격 branch 를 더블클릭 |
| commit 찾기 | `Ctrl+F`, `Enter` 와 `Shift+Enter` 로 이동 |
| 전부 stash | 버튼 하나, 새 파일까지 |
| commit 에 하는 모든 일 | 우클릭: checkout, merge, rebase, tag, branch, revert, cherry-pick, SHA 복사 |

## 늘 최신

- Bonsai 밖에서 한 commit, push, 파일 수정이 저절로 반영됩니다. 누를 새로고침 버튼이 없습니다.
- pull, push 버튼에 기다리는 commit 수가 보이고, 그래프에서도 push 안 한 commit 과 pull 안 한 commit 은 모양이 다릅니다.
- 저장소마다 자동 fetch(5, 10, 30분마다)를 켜면 원격의 새 작업이 알아서 보입니다.
- Bonsai 새 버전은 뒤에서 받아 둡니다. 제목줄에 녹색 버튼이 뜨고, 한 번 누르면 새 버전으로 다시 켜집니다. 설정은 그대로입니다.

## 안전

- 폐기, 삭제, reset, rebase 는 실행할 명령을 먼저 보여 줍니다.
- 강제 push 와 `reset --hard` 는 없습니다.
- PC 에 있는 git 과 자격 증명을 그대로 씁니다. 비밀번호를 묻지 않습니다.
- 모든 업데이트는 서명되어 있고, 서명이 맞지 않는 파일은 설치하지 않습니다.

## 설치

Windows 10 이상, 64비트, git 이 `PATH` 에 잡혀 있어야 합니다.

1. [최신 릴리스](../../../releases/latest)를 엽니다.
2. `Bonsai_x.y.z_x64-setup.exe` 를 받아 실행합니다.

아직 코드 서명이 없어서 SmartScreen 이 막으면 **추가 정보**, **실행** 을 차례로 누르세요.

화면은 두 가지입니다. **심플**(기본, 그래프만)과 **노멀**(도구 막대와 branch 지도)이고 ⚙ 설정에서 바꿉니다. 언어는 English, 한국어, 日本語, 中文 을 지원합니다.

---
