<div align="center">

[English](../README.md) | **한국어**

<img src="../app-icon.svg" width="96" alt="Bonsai" />

# Bonsai

### 히스토리를 그림으로 보여 주는 git 클라이언트

[![Release](https://img.shields.io/github/v/release/Bogoomi010/bonsai-releases?style=flat-square&color=8b5cf6)](../../../releases/latest)
[![Tauri](https://img.shields.io/badge/Tauri-2-24C8D8?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Rust](https://img.shields.io/badge/Rust-backend-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D4?style=flat-square&logo=windows&logoColor=white)](../../../releases/latest)

**[내려받기](../../../releases/latest) | [이슈](../../../issues)**

[왜](#왜) | [기능](#기능) | [두 가지 화면](#두-가지-화면) | [설치](#설치) | [업데이트](#업데이트) | [구성](#구성)

</div>

> [!NOTE]
> Bonsai 는 PC 에 깔린 git 을 그대로, git 이 이미 가진 자격 증명으로만 실행합니다. 비밀번호를 묻지 않고, 강제 push 버튼도 없습니다.

<div align="center">

<br />

<img src="assets/hero.png" width="920" alt="Bonsai: branch, tag, 아직 commit 안 한 변경이 보이는 commit 그래프" />

<br /><br />

</div>

---

대부분의 git 클라이언트는 버튼 수십 개가 작은 commit 목록을 둘러싼 모양입니다. Bonsai 는 반대로 합니다. 히스토리 그래프가 창을 채우고, 매일 하는 일(stage, commit, pull, push, stash)만 위아래 테두리에 둡니다.

이름은 분재에서 왔습니다. 큰 git 클라이언트에서 잘 안 쓰는 가지를 쳐 내고 남은 것을 다듬었다는 뜻입니다.

## 왜

| | |
|---|---|
| 🌳 **히스토리가 먼저** | branch 마다 다른 색, merge 는 곡선으로 합쳐지고 현재 branch 는 숨을 쉽니다. push 안 한 commit 과 pull 안 한 commit 은 모양이 다릅니다. |
| ✂️ **부분 stage** | hunk 하나, 또는 고른 줄만 stage 합니다. git 의 원본 바이트로 패치를 만들어 CP949, CRLF 파일도 그대로 맞습니다. |
| 🖱️ **끌어서 stage** | 파일을 Unstaged 와 Staged 사이로 끌어 옮깁니다. 체크박스를 누른 채 내리면 한꺼번에 체크됩니다. |
| 🔒 **조심스럽게** | 폐기, 삭제, reset, rebase 는 실행할 명령을 먼저 보여 줍니다. `--force` 와 `reset --hard` 는 없습니다. |
| ⚡ **실시간** | Bonsai 밖에서 한 commit, push, 파일 수정이 저절로 반영됩니다. |
| 🌐 **4개 언어** | English, 한국어, 日本語, 中文. git 용어는 모든 언어에서 영어 그대로입니다. |

## 기능

| 구역 | 내용 |
|---|---|
| 그래프 | branch 별 줄 색, 포커스 모드(조상과 자손만), merge 메시지로 지운 branch 이름 되살리기, 400개씩 불러오기 |
| branch 지도 | 로컬, 원격, tag 를 폴더 트리로, 앞서고 뒤처진 commit 수, 추적 칩, 우클릭으로 checkout, merge, rebase, 이름 변경, 삭제 |
| 변경 | Unstaged 와 Staged 카드를 나란히, hunk 와 줄 단위 stage, 그림, HTML, PDF 미리보기, 통합 또는 나란히 diff |
| commit 메뉴 | checkout, merge, rebase, tag, 새 branch, reset(soft 또는 mixed), revert, cherry-pick, SHA 복사 |
| 검색 | Ctrl+F 로 메시지, 작성자, 해시, 파일 경로 |
| 원격 | fetch, pull, branch 를 고르는 push, 자동 fetch, 진행 표시와 읽기 쉬운 오류 안내 |
| 무시 목록 | 앱 안에서 `.gitignore` 편집, 규칙마다 걸리는 파일 수, 경로 시험 |
| 모양 | 다크와 라이트 테마, 내 배경 그림, 창 항상 위에 고정 |

## 두 가지 화면

| 화면 | 이럴 때 |
|---|---|
| **심플** (기본) | 그래프가 창 전체이고 조작은 위아래 테두리에만 있습니다. 작은 창으로 시작합니다. |
| **노멀** | 익숙한 도구 막대와 왼쪽 branch 지도가 있는 화면입니다. |

⚙ 설정에서 언제든 바꿀 수 있고, 열린 저장소는 그대로입니다.

## 설치

Windows 10 이상, 64비트.

1. [최신 릴리스](../../../releases/latest)를 엽니다.
2. `Bonsai_x.y.z_x64-setup.exe` 를 받아 실행합니다.

사용자 폴더에 설치되어 관리자 권한이 필요 없습니다. 아직 코드 서명이 없어서 SmartScreen 이 막으면 **추가 정보**, **실행** 을 차례로 누르세요.

git 이 설치되어 있고 `PATH` 에 잡혀 있어야 합니다.

## 업데이트

Bonsai 는 켤 때마다 이 페이지를 확인합니다. 새 버전이 나와 있으면 뒤에서 받아 두고, 제목줄에 녹색 다운로드 버튼을 띄웁니다. 누르면 새 버전으로 다시 켜지고 설정은 그대로입니다.

모든 업데이트는 서명되어 있고, 서명이 맞지 않는 파일은 설치하지 않습니다.

## 구성

| 층 | 사용 |
|---|---|
| 앱 | [Tauri 2](https://tauri.app) (Rust) |
| 화면 | [React 19](https://react.dev) + TypeScript |
| 스타일 | [Tailwind CSS 4](https://tailwindcss.com) |
| 번들러 | [Vite](https://vite.dev) |
| 업데이트 | [tauri-plugin-updater](https://v2.tauri.app/plugin/updater/) |

소스 코드는 비공개입니다. 이 레포는 릴리스만 올리는 곳입니다.

---
