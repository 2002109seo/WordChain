# 👑 끗마릳기 — C++ 기반 컴퓨터 대전형 끝말잇기 게임

<p align="center">
  <img src="https://img.shields.io/badge/C++17-00599C?style=flat&logo=c%2B%2B&logoColor=white"/>
  <img src="https://img.shields.io/badge/SFML%203-8CC445?style=flat&logo=sfml&logoColor=white"/>
  <img src="https://img.shields.io/badge/Win32%20API-0078D6?style=flat&logo=windows&logoColor=white"/>
  <img src="https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat&logo=visualstudio&logoColor=white"/>
</p>

<p align="center">
  C++17 + SFML 기반 컴퓨터 대전형 한글 끝말잇기 게임<br/>
  두음법칙 · 세 가지 규칙 옵션 · 난이도별 컴퓨터 AI · 점수와 난이도별 랭킹을 제공합니다.
</p>

<p align="center">
  <img src="docs/screenshots/redesign/02_word_chain.png" width="640"/>
</p>

---

## 📌 프로젝트 개요

사람과 컴퓨터가 번갈아 단어를 잇는 한글 끝말잇기 게임입니다. 약 25만 개의 한국어 단어 사전을 UTF-8로 읽어 첫 음절 인덱스로 빠르게 검색하고, 입력 단어를 규칙에 따라 검증합니다.

두음법칙(력→역, 년→연, 록→녹)을 항상 적용하고, **한방단어 허용 / 우리말만 / 쿵쿵따(정확히 세 음절)** 옵션을 사람·컴퓨터·시작 단어에 똑같이 적용합니다. 컴퓨터는 쉬움·보통·어려움 난이도에 따라 단어 선택 기준이 달라지며, 컴퓨터가 단어를 잇지 못하면 +1,000점을 받고 다음 라운드가 이어집니다.

게임 코어(사전 · 규칙 · AI · 진행 · 기록)와 화면(SFML UI, 콘솔 UI)을 분리해 6명이 담당 모듈을 나누어 개발했습니다.

---

## ⚙️ 주요 기능

### 한글 처리 · 규칙 검사 — Utf8Util · RuleChecker (담당 파트)

| 기능 | 설명 |
|------|------|
| **UTF-8 한글 처리** | UTF-8 문자열을 `char32_t` 코드 포인트로 변환해 음절 단위로 처리, 한글 판정, 음절 분리 (`Utf8Util`) |
| **입력 검증 순서** | 빈 입력 → UTF-8 → 한글 여부 → 길이 → 사전 등록 → 세 글자 → 우리말 → 중복 → 끝말 연결 → 한방단어 |
| **오류 코드 반환** | `bool` 대신 `ValidationCode`(Empty, NotInDictionary, AlreadyUsed, WrongStart, MustBeThreeSyllables, OneShotNotAllowed 등)를 반환해 UI가 정확한 안내 문구 표시 |
| **두음법칙** | 한글 완성형 음절을 초성·중성·종성으로 계산해 초성만 바꾸는 방식으로 허용 시작 음절 계산 (`allowedStarts`) |
| **한방단어 판정** | 한방단어 금지 시 상대가 이을 수 있는 단어가 있는지 확인 (`hasReply`) |
| **옵션 적용** | 우리말만 · 쿵쿵따 · 한방단어 설정에 따라 단어 허용 여부 판정 (`wordAllowed`) |
| **순수 검사 설계** | 게임 상태를 바꾸거나 출력하지 않고 검사 결과만 반환 → 사람 입력·컴퓨터 AI·시작 단어에서 공통 사용 |

### 그 외 기능

| 기능 | 설명 |
|------|------|
| **사전** | 단어 사전 로드 · 정제, 첫 음절 인덱스 검색 |
| **컴퓨터 AI** | 쉬움(짧고 답이 많은 단어) · 보통 · 어려움(이어갈 답이 적은 전략 단어), 시작 단어 캐시 |
| **게임 진행 · 점수** | 턴마다 기회 3번, 정답 점수 100 + 기회 보너스 + 음절 수 × 20, 컴퓨터 KO +1,000점 후 연속 라운드 |
| **기록 · 랭킹** | 난이도별 랭킹 탭, 점수 내림차순 · 공동 등수 |
| **UI** | SFML 화면 전환, 한글 조합 중 Enter 한 번 제출, 결과 효과, 일시정지(ESC), 프로필 |

---

## 🔄 시스템 구조

```
SfmlMain
  └─ SfmlApplication (UI · 입력 · 화면 전환)
       └─ GameManager (게임 진행과 상태 변경)
            ├─ RuleChecker (입력 규칙 판정)        ★ 담당
            │    └─ Dictionary + Utf8Util          ★ Utf8Util 담당
            ├─ ComputerAI (컴퓨터 단어 선택)
            │    └─ Dictionary + RuleChecker
            ├─ ScorePolicy (점수 계산)
            └─ RecordManager (결과 저장 · 난이도별 랭킹)
```

---

## 🎬 시연 영상

[![시연 영상](https://img.youtube.com/vi/K-E_xOW_nXM/0.jpg)](https://youtu.be/K-E_xOW_nXM)

> 클릭하면 영상으로 이동합니다.

---

## 📁 프로젝트 구조

```
WordChain/
├── RuleChecker.h/.cpp      # ★ 입력 규칙 검증 · 두음법칙 · 한방단어 (담당)
├── Settings.h              # 세 가지 규칙 옵션
├── Dictionary.h/.cpp       # 사전 로드 · 첫 음절 인덱스
├── Utf8Util.h/.cpp         # ★ UTF-8 · 한글 음절 처리 (담당)
├── ComputerAI.h/.cpp       # 컴퓨터 단어 선택
├── GameManager.h/.cpp      # 턴 · 기회 · 라운드 진행
├── GameTypes.h · ScorePolicy.h
├── RecordManager.h/.cpp · RecordTypes.h · ProfileManager.h/.cpp
├── SfmlApplication.h/.cpp · SfmlMain.cpp · NativeTextInput.h/.cpp   # SFML UI
├── ConsoleUI.h/.cpp · Application.h/.cpp · main.cpp                 # 콘솔 UI
├── data/                   # 단어 사전 · 랭킹 · 프로필 · 로고
├── tests/                  # 기능 테스트
├── third_party/SFML-3.0.2  # SFML 헤더 · 라이브러리
├── prototype.sln           # SFML 버전
└── wordchain_console.vcxproj
```

---

## 🛠️ 기술 스택

| 분류 | 기술 |
|------|------|
| **언어** | C++17 |
| **그래픽 · UI** | SFML 3.0.2, Win32 API (한글 IME 입력) |
| **문자 처리** | UTF-8 ↔ `char32_t` 코드 포인트 변환, 한글 음절 분해 |
| **IDE** | Visual Studio 2022 (v143, x64) |

---

## ▶️ 실행 방법

- `prototype.sln`을 Visual Studio 2022에서 **x64 / Release**로 빌드 후 실행합니다.
- 콘솔 버전은 `wordchain_console.vcxproj`를 빌드합니다.
- 빌드 후 `play.vbs` 또는 `play.cmd`로 실행할 수 있습니다.

---

## 👥 팀 구성 (1팀, 6인)

| 이름 | 역할 | 담당 모듈 |
|------|------|-----------|
| 문성찬 | 팀장 | `GameManager` — 턴 · 점수 · 승패 |
| 이성민 | 부팀장 | `RecordManager` — 저장 · 랭킹 |
| 조영준 | 팀원 | `SfmlApplication` · `ProfileManager` · `main` — 화면 · 입력 · 프로필 · 통합 |
| **장서진** | **팀원** | **`Utf8Util` · `RuleChecker` — 한글 처리 · 규칙 검사 (입력 검증 순서, 두음법칙, 세 가지 옵션, 한방단어 판정)** |
| 김채연 | 팀원 | `ComputerAI` — 후보 탐색 · 난이도 |
| 노원종 | 팀원 | `Dictionary` — 사전 · 인덱스 |
