# Dev_One-Click_Setting_Kit · macOS 판

**한국어** · [English](./README.en.md)

Mac에서 코딩 공부와 개발에 필요한 도구를 **버튼으로 골라** 설치·확인·업데이트·제거하는 실습용 키트입니다.
버튼을 눌러도 바로 실행되지 않고, **터미널에 확인 단어를 직접 입력해야** 진행됩니다.

> [!IMPORTANT]
> **아직 실제 Mac에서 시험하지 않은 판입니다.** 코드는 읽어서 확인했고, Linux에서 가짜 설치 프로그램으로 동작을 시험했습니다. 강의나 실무에 쓰기 전에 연습용 Mac에서 먼저 확인하세요.

![키트의 첫 화면. 설치 상태 안내 아래에 시작, 설치, 관리, 도움말 버튼이 모여 있습니다](./docs/images/01-home.png)

<sub>그림 1. 첫 화면. 위 그림 3장은 실제 키트 코드를 Linux에서 실행하고 가짜 Homebrew를 연결해 Windows 브라우저로 찍은 것입니다. Mac에서는 글꼴과 모양이 조금 다를 수 있습니다.</sub>

---

## 목차

**처음 쓰는 분**

1. [이 키트는 무엇인가요](#1-이-키트는-무엇인가요)
2. [주요 기능](#2-주요-기능)
3. [사전 준비물](#3-사전-준비물)
4. [필요 프로그램](#4-필요-프로그램)
5. [다운로드 방법](#5-다운로드-방법)
6. [설치 방법 (준비하기)](#6-설치-방법-준비하기)
7. [빠른 시작](#7-빠른-시작)
8. [실행 방법](#8-실행-방법)
9. [사용 방법](#9-사용-방법)
10. [설정 방법](#10-설정-방법)
11. [문제와 오류 대처](#11-문제와-오류-대처)
12. [자주 묻는 질문](#12-자주-묻는-질문)

**강사 · 관리자 · 개발자**

13. [명령어](#13-명령어)
14. [작동 방법](#14-작동-방법)
15. [워크플로우](#15-워크플로우)
16. [아키텍처](#16-아키텍처)
17. [보안과 데이터 흐름](#17-보안과-데이터-흐름)
18. [파일과 문서 위치](#18-파일과-문서-위치)
19. [테스트 · 빌드 · 배포](#19-테스트--빌드--배포)
20. [업데이트 내용](#20-업데이트-내용)
21. [법률 · 저작권 · 라이선스 · 상업적 이용](#21-법률--저작권--라이선스--상업적-이용)

### 그림(다이어그램)이 코드로 보일 때

이 문서의 흐름도는 `mermaid`라는 글자 그림 방식으로 적혀 있습니다. GitHub 같은 곳에서는 보통 그림으로 바뀌어 보이고, 메모장처럼 지원하지 않는 프로그램에서는 영어 코드가 그대로 보입니다. **코드가 보여도 괜찮습니다.** 모든 그림 바로 아래에 같은 내용을 표로 적어 두었습니다.

---

## 1. 이 키트는 무엇인가요

Mac에는 개발 도구를 설치해 주는 [Homebrew](https://brew.sh/)라는 프로그램이 있습니다(앱 스토어의 개발자용 버전이라고 생각하면 됩니다). 원래는 터미널(글자로 명령을 입력하는 창)에 명령어를 직접 쳐야 하는데, 이 키트는 그 명령을 **버튼과 번호**로 바꿔 줍니다.

| 쓰는 사람 | 할 수 있는 일 |
|---|---|
| 코딩이 처음인 수강생 | 버튼 하나로 수업에 필요한 기본 도구 설치 |
| 강사 | 학생 Mac의 설치 상태 점검, 수업 과정별 설치 |
| 개발자 · 관리자 | 필요한 패키지만 번호로 골라 설치·업데이트·제거 |

**이 키트가 하지 않는 일**

- Homebrew나 Python을 대신 설치하지 않습니다 (준비물이며 [6장](#6-설치-방법-준비하기)에서 직접 준비합니다).
- 로그인·회원가입·결제를 하지 않습니다.
- Mac의 보안 설정을 끄거나 바꾸지 않습니다.

---

## 2. 주요 기능

| 메뉴 | 버튼 | 무엇을 하나요 |
|---|---|---|
| 시작 | 설치 경로 점검 | brew · git · node · npm · python3 · docker가 있는지 확인 (아무것도 바꾸지 않음) |
| 설치 | 추천 설치 | Git, Python 3.13, Node.js 24, VS Code |
| 설치 | AI 코딩 | 추천 설치 + Claude Code |
| 설치 | 중급 · 고급 · 전체 과정 | 단계가 올라갈수록 도구 추가 |
| 설치 | 모바일 · 웹 · 데스크톱 · 데이터·서버 | 분야별 묶음 |
| 설치 | 번호로 선택 | 31개 중 원하는 것만 |
| 설치 | 마크다운 | **지금은 설치되지 않습니다** ([이유](#마크다운-버튼이-실패해요)) |
| 관리 | 버전 확인 | 설치 여부와 버전 보기 (바꾸지 않음) |
| 관리 | 선택 업데이트 | 번호로 고른 것만 업데이트 |
| 관리 | 선택 제거 | 번호로 고른 것만 제거 |
| 관리 | 목록 전체 제거 · 항목별 승인 | 목록에 있는 것을 **하나씩 물어보며** 제거 |
| 도움말 | 오류별 해결 방법 | 터미널에 오류 안내 목록 표시 |

화면 아래에는 **그림으로 따라 하기 · 4단계**, **오류별 원인과 해결 방법**, **이번 창의 최근 작업**이 접혀 있습니다. 눌러서 펼칩니다.

각 묶음에 어떤 프로그램이 들어 있는지는 [13장 명령어](#13-명령어)에 그대로 적혀 있습니다.

---

## 3. 사전 준비물

### 컴퓨터

| 항목 | 내용 |
|---|---|
| 운영체제 | **macOS 15(Sequoia) 이상 권장.** Homebrew가 공식 지원하는 기준입니다. 더 낮은 버전은 동작할 수 있지만 지원되지 않습니다 |
| 칩 | **Apple Silicon(M1 이후)** 권장. Intel Mac은 Homebrew에서 낮은 지원 등급이며 2027년 9월 이후 지원이 중단될 예정입니다 |
| 저장 공간 | 고른 도구에 따라 크게 다릅니다. Android Studio·Flutter·Docker처럼 큰 도구를 고르면 여유를 넉넉히 두세요 (키트가 용량을 미리 계산하지 않습니다) |
| 인터넷 | 설치·업데이트할 때 필요 |
| 계정 권한 | Homebrew를 설치할 때 **관리자 암호**가 필요합니다. 학교·회사 Mac은 담당자 허락을 먼저 받으세요 |

**내 Mac 확인하기**: 화면 왼쪽 위 사과() 메뉴 → **이 Mac에 관하여**. "칩"이 `Apple …`이면 Apple Silicon, "프로세서"에 `Intel`이 있으면 Intel입니다. [Apple 안내](https://support.apple.com/en-us/116943)

### 필수와 선택

| 구분 | 무엇 | 없으면 생기는 일 |
|---|---|---|
| **필수** | Homebrew | 설치·업데이트·제거·버전 확인 버튼이 "Homebrew가 필요합니다"로 멈춥니다 |
| **필수** | Python 3.9 이상 | 키트 자체가 켜지지 않습니다 |
| 필수 | 터미널, 웹 브라우저 | Mac에 이미 있습니다. 브라우저가 안 열리면 터미널 번호 메뉴로 씁니다 |
| 선택 | Claude Code를 쓸 유료 계정 | Claude Code를 설치해도 로그인할 수 없습니다 |
| 선택 | GitHub · Railway · Stripe 계정 | 해당 도구의 온라인 기능만 쓸 수 없습니다 |

---

## 4. 필요 프로그램

### 키트를 켜기 위해 필요한 것 (직접 준비)

| 프로그램 | 쉬운 설명 | 비용 | 공식 주소 |
|---|---|---|---|
| Homebrew | Mac용 개발 도구 설치 관리자 | 무료 | https://brew.sh/ |
| Python 3.9 이상 | 이 키트를 움직이는 언어 | 무료 | https://www.python.org/downloads/macos/ |

> Homebrew를 설치하면 Apple의 **명령어 도구(Command Line Tools)** 가 없는 경우 함께 설치됩니다. 여기에는 보통 Python 3도 들어 있어, 따로 설치하지 않아도 켜질 수 있습니다(실제 Mac에서 확인 전). "Python 3.9 이상이 필요합니다"가 뜨면 python.org에서 설치하세요.

### 키트가 설치해 줄 수 있는 것 (모두 선택)

비용은 **개인 학습 기준**이며, 업무용·상업용 조건은 [21장](#21-법률--저작권--라이선스--상업적-이용)에서 확인하세요. 키트는 버전을 고정하지 않고 Homebrew가 그날 제공하는 것을 설치합니다. 아래 버전은 **2026-12-28에 확인한 값**입니다.

| 번호 | 패키지 이름 | 버전 | 쉬운 설명 | 비용 · 주의 | 공식 주소 |
|---|---|---|---|---|---|
| 1 | `git` | 2.98.0 | 코드 변경 기록 관리 | 무료 | https://git-scm.com |
| 2 | `python@3.13` | 3.13.18 | Python 언어 | 무료 | https://www.python.org/ |
| 3 | `node@24` | 24.24.0 | JavaScript 실행기 | 무료 | https://nodejs.org/ |
| 4 | `visual-studio-code` | 1.151.1 | 코드 편집기 | 무료 (Microsoft 사용 조건) | https://code.visualstudio.com/ |
| 5 | `claude-code` | 2.1.352 | 터미널에서 쓰는 AI 코딩 도우미 | **유료 계정 필요** | https://claude.com/product/claude-code |
| 6 | `git-lfs` | 3.8.1 | 큰 파일 관리 | 무료 | https://git-lfs.com/ |
| 7 | `gh` | 2.108.0 | GitHub 명령 도구 | 무료 (계정 필요) | https://cli.github.com/ |
| 8 | `powershell` | 7.7.1 | Microsoft의 명령 창 | 무료 | https://github.com/PowerShell/PowerShell |
| 9 | `pnpm` | 12.31.0 | JavaScript 부품 설치 도구 | 무료 | https://pnpm.io/ |
| 10 | `bun` | 1.4.5 | JavaScript 실행·설치 도구 | 무료 | https://bun.com/ |
| 11 | `ollama` | 0.40.26 | 내 컴퓨터에서 AI 모델 실행 | 도구는 무료, **모델마다 조건이 다름** | https://ollama.com/ |
| 12 | `temurin@21` | 21.0.13.1 | Java 실행·개발 도구 | 무료 | https://adoptium.net/ |
| 13 | `go` | 1.27.5 | Go 언어 | 무료 | https://go.dev/ |
| 14 | `rust` | 1.101.0 | Rust 언어 | 무료 | https://www.rust-lang.org/ |
| 15 | `flutter` | 3.50.1 | 모바일·웹 앱 만들기 도구 | 무료 | https://flutter.dev/ |
| 16 | `railway` | 5.91.2 | Railway 서버 배포 도구 | 도구 무료, **서버 이용은 요금 발생 가능** | https://railway.com/ |
| 17 | `stripe-cli` | 1.57.0 | Stripe 결제 시험 도구 | 도구 무료, 결제 서비스는 수수료 | https://docs.stripe.com/stripe-cli |
| 18 | `ruby` | 4.0.10 | Ruby 언어 | 무료 | https://www.ruby-lang.org/ |
| 19 | `php` | 8.6.1 | PHP 언어 | 무료 | https://www.php.net/ |
| 20 | `android-studio` | 2026.2.3.7 | Android 앱 개발 프로그램 | 무료 (SDK 약관 동의) | https://developer.android.com/studio/ |
| 21 | `android-platform-tools` | 37.0.3 | 휴대폰 연결 명령 도구 | 무료 (SDK 약관 동의) | https://developer.android.com/tools/releases/platform-tools |
| 22 | `docker-desktop` | 4.103.0 | 컨테이너(격리된 실행 상자) 도구 | 개인·교육·소규모 무료, **큰 조직은 유료**. macOS 14 이상 | https://www.docker.com/products/docker-desktop |
| 23 | `postgresql@17` | 17.12 | 데이터베이스 | 무료 | https://www.postgresql.org/ |
| 24 | `cmake` | 4.5.2 | C/C++ 빌드 도구 | 무료 | https://www.cmake.org/ |
| 25 | `macdown` | 0.7.2 | 마크다운 편집기 | **설치 불가** (Homebrew에서 중지됨) | https://macdown.uranusjr.com/ |
| 26 | `python@3.12` | 3.12.16 | 이전 버전 Python | 무료 | https://www.python.org/ |
| 27 | `ruby@3.3` | 3.3.14 | 이전 버전 Ruby | 무료 | https://www.ruby-lang.org/ |
| 28 | `temurin@17` | 17.0.21.1 | Java 17 | 무료 | https://adoptium.net/ |
| 29 | `temurin@11` | 11.0.33.1 | Java 11 | 무료 | https://adoptium.net/ |
| 30 | `python@3.14` | 3.14.11 | 다른 버전 Python | 무료 | https://www.python.org/ |
| 31 | `ruby@3.4` | 3.4.13 | 다른 버전 Ruby | 무료 | https://www.ruby-lang.org/ |

번호는 키트의 **번호로 선택** 화면에 나오는 번호와 같습니다.

---

## 5. 다운로드 방법

GitHub의 **Release**(버전을 붙여 내놓은 배포판)에서 받습니다.

1. **[최신 판 내려받기 (Dev_One-Click_Setting_Kit_MacOS.zip)](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/releases/latest/download/Dev_One-Click_Setting_Kit_MacOS.zip)**를 누릅니다. 링크가 안 되면 [Release 페이지](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/releases/latest)의 **Assets** 아래에서 같은 이름의 파일을 누릅니다.
2. Finder(파란 얼굴 아이콘)의 **다운로드** 폴더에서 ZIP 파일을 **더블클릭해 한 번만** 풉니다. (브라우저가 자동으로 풀어 주기도 합니다)
3. 생긴 `Dev_One-Click_Setting_Kit_MacOS` 폴더를 `문서(Documents)` 같은 원하는 곳에 **폴더째** 둡니다.
4. 폴더 안에 `시작.command`, `터미널.command`, `kit.py`, `dashboard.html`, `menu.json`이 모두 있는지 확인합니다. **파일 하나만 옮기면 열리지 않습니다.**

아직 Release에 담기지 않은 최신 작업 내용이 필요하면 저장소의 **Code → Download ZIP**(폴더 이름 끝에 `-main`이 붙음)이나 아래 `git clone`을 씁니다.

```bash
git clone https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS.git
```

> 출처를 모르는 곳에서 받은 `.command` 파일은 실행하지 마세요. `.command` 파일은 Mac에서 바로 명령을 실행합니다.

---

## 6. 설치 방법 (준비하기)

키트는 설치 파일이 따로 없습니다. **폴더를 두고 더블클릭해서 쓰는 방식**입니다. 처음 한 번만 아래 준비를 합니다.

### 6-1. 터미널 열기

키보드에서 `command(⌘)` + `스페이스` → `터미널` 입력 → 나타난 터미널을 클릭합니다. ([Apple 안내](https://support.apple.com/ko-kr/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac))

### 6-2. Homebrew 설치

이미 있는지 먼저 확인합니다. 터미널에 아래를 붙여 넣고 Enter:

```bash
brew --version
```

`Homebrew` 뒤에 버전 번호가 나오면 이미 있으니 [6-3](#6-3-homebrew-통계-보내기-끄기-선택)으로 갑니다. `command not found`가 나오면 [brew.sh](https://brew.sh/)에 있는 설치 명령을 붙여 넣습니다.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- 중간에 **관리자 암호**를 물으면 입력하고 Enter (입력해도 글자가 보이지 않는 것이 정상입니다).
- 끝나면 화면의 **`Next steps`** 아래에 나오는 명령을 **그대로 복사해** 실행합니다. 이 단계를 건너뛰면 터미널에서 `brew`를 찾지 못합니다.
- 정상 확인: `brew --version`에 버전이 나옵니다.

### 6-3. Homebrew 통계 보내기 끄기 (선택)

Homebrew는 설치한 패키지 이름, macOS 버전 같은 익명 통계를 보냅니다([설명](https://docs.brew.sh/Analytics)). 원하지 않으면:

```bash
brew analytics off
```

### 6-4. Python 확인

```bash
python3 --version
```

`Python 3.9` 이상이면 됩니다. 아니면 [python.org](https://www.python.org/downloads/macos/)에서 macOS용 설치 파일을 받아 설치합니다.

---

## 7. 빠른 시작

```mermaid
flowchart TD
    A["1. 준비: Homebrew · Python"] --> B["2. 시작.command 더블클릭"]
    B --> C["3. 설치 경로 점검 누르기"]
    C --> D["4. 추천 설치 누르기"]
    D --> E["5. 터미널에 진행 입력"]
    E --> F["6. 버전 확인 누르고 진행 입력"]
```

**그림 A. 처음 쓸 때의 순서** — 준비를 마친 뒤 파일을 열고, 점검하고, 설치하고, 확인합니다. 설치 전에는 반드시 터미널에 단어를 입력합니다.

| 단계 | 어디에서 | 무엇을 | 정상이면 |
|---|---|---|---|
| 1 | 터미널 | [6장](#6-설치-방법-준비하기) 준비 | `brew --version`, `python3 --version`에 버전 표시 |
| 2 | Finder | `시작.command` 더블클릭 | 터미널 창과 브라우저 화면이 열림 |
| 3 | 브라우저 | **설치 경로 점검** | 화면 위에 `brew 있음 · git 있음 …` 표시 |
| 4 | 브라우저 | **추천 설치** | 화면에 "터미널에서 대상과 명령을 확인하세요" |
| 5 | **터미널** | `진행` 입력 후 Enter | 각 항목에 `완료` 또는 `설치됨` |
| 6 | 브라우저 → 터미널 | **버전 확인** → `진행` | 설치한 도구의 버전 표시 |

> [!TIP]
> `시작.command`를 처음 열 때 "확인되지 않은 개발자" 같은 경고가 뜰 수 있습니다. [11장](#시작command를-열-때-경고가-떠요)을 보세요.

---

## 8. 실행 방법

### 방법 A. 화면으로 쓰기 (기본)

1. Finder에서 키트 폴더를 엽니다.
2. `시작.command`를 더블클릭합니다.
3. 터미널에 `http://127.0.0.1:숫자 / 종료 Control+C …` 줄이 나오고 브라우저가 열립니다. **터미널 창은 닫지 마세요.** 실제 작업과 확인 입력은 터미널에서 합니다.

`127.0.0.1`은 "이 Mac 자신"을 뜻하는 주소입니다. 다른 컴퓨터에서는 접속할 수 없습니다.

### 방법 B. 터미널 번호 메뉴

`터미널.command`를 더블클릭합니다. 브라우저 없이 번호를 입력해 고릅니다. `0`을 입력하면 끝납니다.

### 방법 C. 터미널에서 직접 실행 (더블클릭이 안 될 때)

터미널에 `cd `(cd와 띄어쓰기)를 입력한 뒤, Finder의 키트 폴더를 터미널 창으로 **끌어다 놓고** Enter. 이어서:

```bash
zsh 시작.command
```

번호 메뉴로 열려면 `zsh 시작.command --terminal`.

### 끝낼 때

터미널이 대기 중일 때 `control` + `C`를 누르면 `키트를 종료합니다.`가 나옵니다. **브라우저 탭을 닫는 것만으로는 끝나지 않습니다.**

---

## 9. 사용 방법

### 9-1. 확인 단어 (가장 중요)

브라우저 버튼은 **"이 작업을 하겠다"는 신청**일 뿐입니다. 실제 실행은 터미널에서 정확한 한글 단어를 입력해야 시작됩니다.

| 언제 | 터미널에 입력할 단어 |
|---|---|
| 설치 · 업데이트 · 버전 확인 | `진행` |
| 제거 | `제거` |
| GitHub 설정 백업 (gh 제거 때) | `백업` |
| 설치 실패 후 한 번 더 | `재시도` |

- 작업을 **시작하기 전** 질문에서 다른 글자를 입력하거나 그냥 Enter를 누르면 **취소**되고 아무것도 바뀌지 않습니다.
- 작업 **도중** 질문(항목별 `제거`, `재시도`)에서 Enter를 누르면 그 항목만 넘어갑니다. 앞서 끝난 일은 그대로 남습니다.
- 입력 전에 터미널에 나온 **패키지 목록을 꼭 읽으세요.**

![추천 설치를 누른 직후. 버튼이 흐려지고 안내 칸에 터미널에서 대상과 명령을 확인하라고 표시됩니다](./docs/images/02-waiting.png)

<sub>그림 2. 버튼을 누른 뒤. 화면은 기다리는 중이며, 터미널에 `진행`을 입력해야 움직입니다. 그동안 다른 버튼은 눌리지 않습니다.</sub>

### 9-2. 설치

1. 원하는 설치 버튼을 누릅니다.
2. 터미널에 `Homebrew 설치 git python@3.13 …`처럼 대상이 나옵니다.
3. `진행`을 입력합니다.
4. 이미 있는 것은 `설치됨`으로 건너뛰고, 없는 것만 설치합니다. 설치 중 Mac 암호를 묻는 프로그램(Java 등)이 있습니다.
5. 끝나면 화면에 항목별 결과가 나옵니다.

![설치가 끝난 화면. 항목마다 설치됨 또는 완료가 표시됩니다](./docs/images/03-done.png)

<sub>그림 3. 설치 뒤 결과 표시</sub>

**번호로 선택**: 터미널에 1~31 번호 목록이 나옵니다. `1 4 7`처럼 **띄어쓰기로** 여러 개를 입력합니다. 빈칸은 취소, 범위를 벗어난 번호는 `표시된 번호만 입력하세요.`가 나옵니다.

### 9-3. 설치한 도구 확인하기

**새 터미널 창**을 열고 확인합니다.

| 도구 | 확인 명령 | 메모 |
|---|---|---|
| Git | `git --version` | |
| Python 3.13 | `python3.13 --version` | `python3`는 Mac 기본 Python일 수 있습니다 |
| Node.js 24 | `"$(brew --prefix node@24)/bin/node" --version` | 그냥 `node`로 쓰려면 [10장](#10-설정-방법) |
| VS Code | `code --version` | 응용 프로그램 폴더에도 생깁니다 |
| Claude Code | `claude --version` | 처음 실행 때 로그인 필요 |
| Git LFS | `git lfs version` | 사용 전에 `git lfs install`을 한 번 실행 |
| PowerShell | `pwsh --version` | |
| Java | `java -version` | |
| Flutter | `flutter --version` | `flutter doctor`로 추가 준비 확인 |
| Android 도구 | `adb --version` | |
| PostgreSQL 17 | `"$(brew --prefix postgresql@17)/bin/psql" --version` | 서버 켜기: `brew services start postgresql@17` |

### 9-4. 업데이트

**선택 업데이트** → 번호 입력 → `진행`. **설치되어 있는 것만** 업데이트하고 없는 것은 `없음`으로 표시합니다.

키트는 Homebrew의 **목록 자동 새로 받기를 끈 채** 실행합니다. 최신 버전까지 올리려면 업데이트 전에 터미널에서 `brew update`를 한 번 실행하세요.

### 9-5. 제거

```mermaid
flowchart TD
    A["선택 제거 또는 전체 제거"] --> B{"gh가 목록에 있나"}
    B -->|"있음"| C["진행 입력 후 gh 설정 확인"]
    B -->|"없음"| D["제거 입력"]
    C -->|"설정 없음 또는 백업 입력"| D
    C -->|"설정이 있는데 백업 안 함"| X["전체 중단"]
    D --> E{"2개 이상 골랐나"}
    E -->|"예"| F["설치된 항목마다 제거 입력"]
    E -->|"아니오"| G["바로 제거"]
```

**그림 B. 제거할 때 묻는 순서** — 제거는 되돌리기 어렵기 때문에 여러 번 묻습니다. GitHub 도구(gh)가 포함되면 설정을 먼저 백업합니다.

| 순서 | 상황 | 일어나는 일 |
|---|---|---|
| 1 | 목록에 `gh`가 있음 (**목록 전체 제거**는 항상 해당) | `진행` → 설정 폴더가 있으면 `백업` 입력. 입력하지 않으면 **전체 제거가 중단**됩니다. 설정이 없으면 바로 다음 단계 |
| 2 | 모든 경우 | 대상 목록을 보여 주고 `제거` 입력 |
| 3 | 2개 이상 고름 | 설치된 항목마다 다시 `제거`. Enter만 누르면 그 항목은 `건너뜀` |
| 4 | 1개만 고름 | 추가로 묻지 않고 제거 |

> [!WARNING]
> **키트로 설치하지 않았던 도구도 제거 대상**입니다. 예를 들어 원래 쓰던 `git`이 Homebrew로 설치돼 있었다면 함께 지워집니다. 목록을 꼭 읽고, 모르겠으면 Enter로 건너뛰세요.

GitHub 설정 백업은 `~/Sodam-GH-Backups/날짜-시각-구분값/`에 저장됩니다. 로그인 파일 `hosts.yml`은 빼고 복사하지만, **다른 파일에도 비밀값이 있을 수 있는 평문**이므로 남에게 보내지 마세요.

### 9-6. 기록

설치·업데이트·제거·버전 확인의 결과는 `~/Library/Logs/SodamDev/날짜-시각.txt`에 남습니다. 패키지 이름과 결과만 적힙니다. (`~`는 내 사용자 폴더입니다. Finder에서 **이동** → **폴더로 이동**에 붙여 넣으면 열립니다.)

---

## 10. 설정 방법

키트는 **따로 설정할 것이 없고 환경 변수도 필요 없습니다.**

| 설정 | 방법 |
|---|---|
| 화면 밝기 | 오른쪽 위 ☀ / ☾. 처음에는 Mac의 밝음·어두움 설정을 따릅니다. 고른 값은 키트를 다시 켜면 유지되지 않을 수 있습니다 (켤 때마다 주소의 포트 번호가 바뀌기 때문) |
| 언어 | 화면과 터미널 안내는 한국어만 지원합니다 |

(고급) 키트를 켠 터미널에 `GH_CONFIG_DIR`나 `XDG_CONFIG_HOME` 환경 변수가 이미 지정돼 있으면, gh를 제거하기 전의 백업이 그 위치도 함께 확인합니다. 새로 지정할 필요는 없습니다.

### `node`, `postgresql`을 짧은 이름으로 쓰기 (선택)

`node@24`와 `postgresql@17`은 설치해도 터미널이 자동으로 찾지 않는 방식입니다. 짧은 이름(`node`, `psql`)으로 쓰려면 터미널에서 필요한 줄만 한 번 실행하고 **새 터미널**을 엽니다.

```bash
echo 'export PATH="$(brew --prefix node@24)/bin:$PATH"' >> ~/.zprofile
echo 'export PATH="$(brew --prefix postgresql@17)/bin:$PATH"' >> ~/.zprofile
```

`~/.zprofile`은 터미널이 켜질 때 읽는 설정 파일입니다. 되돌리려면 `open -e ~/.zprofile`로 열어 그 줄을 지웁니다.

---

## 11. 문제와 오류 대처

설치·제거가 실패하면 키트는 `터미널의 첫 오류와 대상 폴더를 확인하세요…`라는 **일반 안내만** 보여 줍니다. 진짜 원인은 그 위에 있는 **Homebrew의 영어 메시지**입니다. 터미널을 위로 올려 `Error:`로 시작하는 첫 줄을 찾으세요.

### 증상별 해결

| 증상 | 원인 | 해결 |
|---|---|---|
| `Python 3.9 이상이 필요합니다` | Python이 없거나 낮음 | [6-4](#6-4-python-확인) |
| `Homebrew가 필요합니다` | Homebrew 없음 | [6-2](#6-2-homebrew-설치) |
| `취소했습니다` | 확인 단어가 다름 | 버튼을 다시 누르고 정확히 입력 |
| 버튼이 안 눌림 | 작업 중 | 터미널이 입력을 기다리는지 확인 |
| `연결을 확인할 수 없습니다` | 키트가 종료됨 | `시작.command`를 다시 열기 |
| 브라우저가 안 열림 | 브라우저 설정 | 터미널의 `http://127.0.0.1:…` 주소를 같은 Mac에서 열거나 `터미널.command` 사용 |
| `중단 · 경로와 권한을 확인하세요` | 작업 중 Control+C 또는 권한 문제 | 키트는 켜져 있습니다. 원인 확인 후 다시 시도 |
| `No available formula` · `No Cask` | Homebrew 목록이 오래됨 | 터미널에서 `brew update` 후 다시 |
| `No space left` | 저장 공간 부족 | 공간 확보 후 다시 |
| `Permission denied` | 폴더 권한 | 다른 설치 창을 닫고 다시. **보안 기능을 끄지 마세요** |
| `It seems there is already an App at …` | 같은 앱을 직접 설치한 적이 있음 | 그 앱을 그대로 쓰면 됩니다 |
| 설치 후 `command not found` | 새 터미널이 필요하거나 PATH 문제 | [9-3](#9-3-설치한-도구-확인하기), [10장](#10-설정-방법) |
| 점검에는 `node 있음`인데 터미널에서는 없음 | 키트는 `node@24` 위치를 직접 알고 있지만 터미널은 모름 | [10장](#10-설정-방법) |

### `시작.command`를 열 때 경고가 떠요

출처를 신뢰할 수 있는 파일인지 **먼저 확인**한 뒤, Apple이 안내하는 방법을 씁니다.

1. 한 번 더블클릭해 경고를 확인하고 닫습니다.
2.  메뉴 → **시스템 설정** → **개인정보 보호 및 보안** → 아래로 내려 **그래도 열기**.
3. 다시 나오는 경고에서 **열기**.

([Apple 안내: Mac에서 앱 안전하게 열기](https://support.apple.com/ko-kr/102445)) 학교·회사 Mac에서 막혀 있으면 담당자에게 문의하세요.

### "권한이 없어 실행할 수 없습니다"

ZIP을 만든 과정에서 실행 권한이 빠졌을 수 있습니다. [방법 C](#방법-c-터미널에서-직접-실행-더블클릭이-안-될-때)로 폴더에 들어간 뒤:

```bash
chmod +x 시작.command 터미널.command
```

### 마크다운 버튼이 실패해요

Homebrew가 `macdown`을 **2026-09-01부터 설치 중지**했습니다(macOS 보안 검사 미통과). 키트 문제는 아니며 버튼은 아직 남아 있습니다. 대신 **VS Code**에서 `.md` 파일을 열고 `command` + `shift` + `V`를 누르면 미리보기가 나옵니다.

---

## 12. 자주 묻는 질문

<details><summary><b>Windows에서 쓸 수 있나요?</b></summary>

아니요. 이 키트는 macOS 전용입니다. Windows용은 별도의 키트입니다.
</details>

<details><summary><b>설치하면 돈이 드나요?</b></summary>

키트는 무료입니다. 설치되는 도구 중 Claude Code는 유료 계정이 필요하고, Docker Desktop은 조직 규모에 따라 유료이며, Railway 등 서버 서비스는 사용량에 따라 요금이 생길 수 있습니다.
</details>

<details><summary><b>제 정보가 어디로 보내지나요?</b></summary>

키트 코드에는 인터넷으로 정보를 보내는 부분이 없습니다. 다만 Homebrew와 설치한 프로그램은 각자 인터넷을 사용합니다. [17장](#17-보안과-데이터-흐름)을 보세요.
</details>

<details><summary><b>실수로 설치 버튼을 눌렀어요.</b></summary>

터미널에서 `진행`을 입력하지 않았다면 아무것도 설치되지 않았습니다. 그냥 Enter를 누르세요.
</details>

<details><summary><b>설치가 너무 오래 걸려요.</b></summary>

큰 도구(Android Studio, Flutter, Docker 등)는 오래 걸릴 수 있습니다. 터미널에 글자가 움직이면 정상입니다. 멈추려면 `control` + `C`를 누릅니다. 이미 설치된 것은 남습니다.
</details>

<details><summary><b>다시 설치 버튼을 누르면 두 번 설치되나요?</b></summary>

아니요. 이미 있는 것은 `설치됨`으로 건너뜁니다.
</details>

<details><summary><b>키트를 지우면 설치한 도구도 사라지나요?</b></summary>

아니요. 폴더만 지워집니다. 도구는 먼저 키트의 제거 메뉴로 지우세요.
</details>

---

## 13. 명령어

각 버튼이 Homebrew에 시키는 일입니다. 원본은 `menu.json`입니다. `@`로 시작하는 이름은 앱 형태 패키지(cask)이며, 실행 때는 `brew install --cask 이름` 형태가 됩니다. `*`는 번호로 고른 목록입니다.

| 번호 | 버튼 | 명령 |
|---|---|---|
| 1 | 설치 경로 점검 | `doctor` (파일 위치만 확인) |
| 2 | 추천 설치 | `brew install git python@3.13 node@24 @visual-studio-code` |
| 3 | AI 코딩 | 2번 + `@claude-code` |
| 4 | 중급 | 3번 + `git-lfs gh powershell pnpm bun ollama` |
| 5 | 고급 | 4번 + `@temurin@21 go rust @flutter railway stripe-cli` |
| 6 | 전체 과정 | 5번 + `ruby php` |
| 7 | 번호로 선택 | `brew install *` |
| 8 | 모바일 | `brew install @android-studio @android-platform-tools @temurin@21 @flutter` |
| 9 | 웹 | `brew install git node@24 pnpm @visual-studio-code` |
| 10 | 데스크톱 | `brew install git cmake rust` |
| 11 | 데이터·서버 | `brew install python@3.13 postgresql@17 @docker-desktop` |
| 12 | 마크다운 | `brew install @macdown` (설치 중지됨) |
| 13 | 버전 확인 | `brew list` (읽기만) |
| 14 | 선택 업데이트 | `brew upgrade *` |
| 15 | 선택 제거 | `brew uninstall *` |
| 16 | 목록 전체 제거 · 항목별 승인 | 31개 전부를 대상으로 `brew uninstall` |
| 17 | 오류별 해결 방법 | 안내 목록 출력 |

실행 위치는 상관없습니다. `시작.command`가 자기 폴더로 이동한 뒤 실행합니다.

---

## 14. 작동 방법

1. `시작.command`가 Python 3.9 이상을 찾아 `kit.py`를 실행합니다. 찾는 순서는 `/opt/homebrew/bin/python3` → `/usr/local/bin/python3` → python.org 설치본 → `/usr/bin/python3`입니다.
2. `kit.py`가 `menu.json`을 읽고, 이 Mac 안에서만 열리는 작은 웹 서버를 켭니다.
3. 브라우저가 `dashboard.html` 화면을 보여 주고 약 2초마다 상태를 물어봅니다.
4. 버튼을 누르면 작업이 **대기열**에 들어가고, 터미널이 확인 단어를 묻습니다.
5. 단어가 맞으면 `brew` 명령을 실행하고 결과를 화면과 기록 파일에 남깁니다.

작업은 **한 번에 하나**만 합니다.

```mermaid
stateDiagram-v2
    state "대기" as S1
    state "확인 단어 기다림" as S2
    state "실행 중" as S3
    [*] --> S1
    S1 --> S2: 버튼 누름
    S2 --> S1: 취소
    S2 --> S3: 단어 일치
    S3 --> S1: 완료 또는 실패
```

**그림 C. 키트의 상태 변화** — 확인 단어를 기다리거나 실행 중일 때는 다른 버튼을 받지 않습니다.

| 상태 | 화면 | 다음 |
|---|---|---|
| 대기 | 버튼 누를 수 있음 | 버튼을 누르면 확인 기다림 |
| 확인 단어 기다림 | 버튼 흐림 | 맞으면 실행, 아니면 대기 |
| 실행 중 | 버튼 흐림, 진행 항목 표시 | 끝나면 대기 |

---

## 15. 워크플로우

수업이나 새 Mac에서의 권장 흐름입니다.

```mermaid
flowchart LR
    W1["점검"] --> W2["설치"]
    W2 --> W3["버전 확인"]
    W3 --> W4["사용 · 학습"]
    W4 --> W5["선택 업데이트"]
    W5 --> W3
    W4 --> W6["선택 제거"]
```

**그림 D. 권장 작업 흐름** — 설치한 뒤에는 버전을 확인하고, 필요할 때만 업데이트하거나 제거합니다.

| 단계 | 버튼 | 목적 |
|---|---|---|
| 점검 | 설치 경로 점검 | 무엇이 이미 있는지 파악 |
| 설치 | 추천 설치 등 | 필요한 것만 |
| 버전 확인 | 버전 확인 | 결과 대조 |
| 사용 · 학습 | — | 수업 진행 |
| 선택 업데이트 | 선택 업데이트 | 업데이트 뒤 다시 버전 확인 |
| 선택 제거 | 선택 제거 | 수업 후 정리 |

---

## 16. 아키텍처

```mermaid
flowchart TB
    U["사용자"]
    subgraph MAC["내 Mac"]
        L["시작.command<br/>Python 찾기"]
        K["kit.py<br/>키트 본체"]
        M["menu.json<br/>메뉴 목록"]
        D["dashboard.html<br/>화면 모양"]
        B["웹 브라우저"]
        T["터미널"]
        H["Homebrew"]
        G["기록과 백업 폴더"]
    end
    N["인터넷의 공식 배포 서버"]
    U --> B
    U --> T
    L --> K
    M --> K
    D --> K
    B <--> K
    T <--> K
    K --> H
    K --> G
    H <--> N
```

**그림 E. 구성 요소** — 사용자는 브라우저와 터미널을 함께 씁니다. 인터넷과 통신하는 것은 Homebrew입니다.

| 구성 요소 | 역할 |
|---|---|
| `시작.command` / `터미널.command` | 실행 파일. 앞의 것은 화면 모드, 뒤의 것은 번호 메뉴 |
| `kit.py` | 메뉴 처리, 확인 입력, `brew` 실행, 로컬 서버 (Python 표준 기능만 사용) |
| `menu.json` | 버튼 17개와 패키지 31개 목록 |
| `dashboard.html` | 화면. 외부 글꼴·그림·스크립트를 불러오지 않음 |
| Homebrew | 실제 내려받기와 설치 |
| 기록·백업 폴더 | `~/Library/Logs/SodamDev`, `~/Sodam-GH-Backups` |

---

## 17. 보안과 데이터 흐름

```mermaid
sequenceDiagram
    actor U as 사용자
    participant B as 브라우저
    participant K as kit.py
    participant H as Homebrew
    participant N as 배포 서버
    U->>B: 추천 설치 누름
    B->>K: 작업 번호와 일회용 확인값
    K->>U: 터미널에 대상 표시
    U->>K: 진행 입력
    K->>H: brew list 와 brew install
    H->>N: 패키지 내려받기와 통계
    N-->>H: 설치 파일
    H-->>K: 성공 또는 실패
    K->>K: 결과를 기록 파일에 저장
    K-->>B: 상태와 결과
```

**그림 F. 설치 한 번의 데이터 흐름** — 브라우저에서는 작업 번호만 보내고, 실행 여부는 터미널 입력이 결정합니다.

| 순서 | 보내는 쪽 → 받는 쪽 | 내용 |
|---|---|---|
| 1 | 사용자 → 브라우저 | 버튼 누름 |
| 2 | 브라우저 → kit.py | 작업 번호, 일회용 확인값 |
| 3 | kit.py → 사용자 | 터미널에 대상 목록 |
| 4 | 사용자 → kit.py | `진행` |
| 5 | kit.py → Homebrew | 설치 목록 읽기, 설치 명령 |
| 6 | Homebrew → 배포 서버 | 내려받기 요청, (끄지 않았다면) 익명 통계 |
| 7 | 배포 서버 → Homebrew | 설치 파일 |
| 8 | Homebrew → kit.py | 성공 또는 실패 |
| 9 | kit.py | 결과를 기록 파일에 저장 |
| 10 | kit.py → 브라우저 | 상태와 결과 |

### 들어 있는 보호 장치 (코드 확인 · Linux 시험)

- 서버는 `127.0.0.1`(내 Mac)에서만 열리고 포트 번호는 매번 무작위입니다.
- 다른 주소 이름(Host)으로 온 요청과 다른 사이트(Origin)에서 온 요청, 일회용 확인값이 틀린 요청은 거절합니다.
- 화면은 외부 자료를 불러올 수 없도록 제한(CSP)하고, 브라우저에 저장하지 않게(no-store) 합니다.
- 모든 변경 작업은 터미널에서 사람이 단어를 입력해야 합니다.
- 기록 파일은 본인만 읽을 수 있게 만듭니다.

### 알아야 할 한계

- 같은 Mac에서 실행 중인 **다른 프로그램이나 다른 사용자**가 포트를 알아내면 화면 내용(최근 작업 등)을 볼 수 있습니다. 설치를 실행하려면 터미널 입력이 여전히 필요합니다. 여럿이 함께 쓰는 Mac에서는 작업 후 바로 종료하세요.
- 키트는 Homebrew와 설치 프로그램의 안전성을 검사하지 않습니다.
- 로그인 암호·토큰·API 키를 키트에 입력하는 곳은 없습니다. 어디에도 붙여 넣지 마세요.

---

## 18. 파일과 문서 위치

```text
키트 폴더/
├─ 시작.command              ← 더블클릭 (화면 모드)
├─ 터미널.command            ← 더블클릭 (번호 메뉴)
├─ kit.py                    ← 키트 본체
├─ menu.json                 ← 메뉴와 패키지 목록
├─ dashboard.html            ← 화면 (직접 열지 마세요)
├─ 사용안내.txt              ← 한 장짜리 간단 안내
├─ 명령목록.txt              ← 버튼별 명령
├─ README.md                 ← 이 문서 (한국어)
├─ README.en.md              ← 영어 문서
├─ LICENSE                   ← Apache License 2.0 원문
├─ NOTICE                    ← 저작권 고지
├─ THIRD_PARTY_NOTICES.md    ← 설치되는 외부 프로그램 고지
├─ .gitattributes            ← 줄바꿈 규칙 (Mac 실행에 필요)
├─ .gitignore                ← GitHub에 올리지 않을 목록
└─ docs/images/              ← 문서의 화면 그림 3장
```

| 내 Mac에 생기는 것 | 위치 |
|---|---|
| 설치된 명령 도구 | Apple Silicon `/opt/homebrew`, Intel `/usr/local` |
| 설치된 앱 | 응용 프로그램 폴더 (`/Applications`) |
| 작업 기록 | `~/Library/Logs/SodamDev/` |
| GitHub 설정 백업 | `~/Sodam-GH-Backups/` |

---

## 19. 테스트 · 빌드 · 배포

*(개발자·관리자용)*

**빌드**: 없습니다. Python과 HTML 파일을 그대로 실행합니다. 외부 Python 패키지가 필요 없습니다.

**바꾸지 않고 확인하기** (키트 폴더에서):

```bash
python3 -c 'import ast; ast.parse(open("kit.py", encoding="utf-8").read())' && echo OK
python3 -m json.tool menu.json > /dev/null && echo OK
zsh -n 시작.command && zsh -n 터미널.command && echo OK
```

**동작 확인**: `zsh 시작.command --terminal` → `1`(설치 경로 점검, 읽기만) → Enter → `0`.

**작성 시 확인한 범위** (2026-12-28)

| 확인함 | 확인하지 못함 |
|---|---|
| Linux(WSL, Python 3.12)에서 가짜 Homebrew로 메뉴·확인 단어·취소·설치·업데이트·제거·백업·로컬 서버 방어 41개 항목 | 실제 Mac에서의 실행 |
| `kit.py`가 Python 3.9 문법으로 해석됨 | `.command` 파일의 zsh 실행, 실제 Homebrew 설치, Gatekeeper 경고 |
| 31개 패키지가 Homebrew에 존재 (`macdown`은 설치 중지) | 설치된 각 도구의 동작 |

**배포**: 빌드하거나 올릴 서버가 없습니다. GitHub **Release**에 첨부한 ZIP([5장](#5-다운로드-방법))이 기본 배포 방법입니다. USB 등으로 직접 전달할 ZIP을 만들 때는 실행 권한이 유지되도록 **Mac에서** 만드는 것을 권합니다. 키트 폴더의 한 단계 위에서:

```bash
zip -r mac-dev-kit.zip "키트 폴더 이름" -x '*/.*'
```

`-x '*/.*'`는 점(.)으로 시작하는 숨김 파일(작업 도구의 임시 폴더 등)을 빼는 옵션입니다. `.command`와 `.py` 파일의 줄바꿈은 **LF**를 유지해야 합니다(Windows 줄바꿈으로 바뀌면 Mac에서 실행되지 않습니다).

### GitHub에 반영하기 (CLI)

저장소에 쓰기 권한이 있는 관리자용입니다. `main`에 바로 올리지 않고, 작업 가지(branch)를 만들어 PR(반영 요청)을 거칩니다. `gh`는 GitHub의 공식 명령 도구입니다([설치](https://cli.github.com/)). 첫 줄의 로그인은 한 번만 하면 됩니다.

```bash
gh auth login
git switch -c docs/my-change
git add README.md README.en.md
git commit -m "docs: update README"
git push -u origin docs/my-change
gh pr create --fill
gh pr merge --merge
```

- Windows에서 `.command` 파일을 새로 추가하면 실행 권한이 기록되지 않습니다. 커밋 전에 `git update-index --chmod=+x 시작.command 터미널.command`를 실행하세요.
- 올리기 전에 `git status`와 `git diff --staged`로 비밀번호·키·개인정보가 없는지 확인하세요.
- 저장소를 공개로 바꾸면 복제본과 검색 캐시가 남을 수 있어 완전히 되돌리기 어렵습니다.

### Release 만들기 (CLI)

변경을 `main`에 병합한 뒤 새 버전을 냅니다. `v1.0.1`은 예시이니 새 번호로 바꿔 쓰세요.

```bash
git switch main
git pull --ff-only
git archive --format=zip --prefix=Dev_One-Click_Setting_Kit_MacOS/ -o Dev_One-Click_Setting_Kit_MacOS.zip HEAD
gh release create v1.0.1 Dev_One-Click_Setting_Kit_MacOS.zip --target main --title "v1.0.1" --generate-notes
```

`git archive`는 `.command` 파일의 실행 권한을 ZIP에 그대로 담습니다. 첨부 파일 이름은 바꾸지 마세요. [5장](#5-다운로드-방법)의 내려받기 링크가 이 이름을 가리킵니다.

**수정할 때**: `menu.json`의 `actions`는 `[분류, 버튼 이름, 동작]`, `packages`는 번호 선택 목록입니다. 바꾸면 `명령목록.txt`와 README도 함께 고치고, Apache 2.0에 따라 수정한 파일에 변경 사실을 표시하세요.

---

## 20. 업데이트 내용

Git 기록은 2026-12-28 GitHub 첫 게시부터 있고, 그전의 변경 이력은 남아 있지 않습니다. 배포판은 [Releases](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/releases), 자세한 변경은 [커밋 기록](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/commits/main)에서 볼 수 있습니다.

<details open><summary><b>v1.0.0 · 2026-12-28 · 첫 Release</b></summary>

- macOS 판 프로그램 파일(`kit.py`, `menu.json`, `dashboard.html`, `시작.command`, `터미널.command`) 등록. 코드 내용은 바꾸지 않음
- `README.md`, `README.en.md`, `docs/images/` 화면 3장 추가
- `NOTICE`, `THIRD_PARTY_NOTICES.md`를 macOS 판 내용으로 교정 (Windows 키트 설명이 섞여 있었음)
- `사용안내.txt`, `명령목록.txt`에서 이 키트에 없는 기능 설명을 바로잡음
- `.gitattributes`(Mac용 줄바꿈), `.gitignore` 추가, `.command` 파일에 실행 권한 기록
- `LICENSE`는 변경 없음
- Release에 내려받기용 `Dev_One-Click_Setting_Kit_MacOS.zip` 첨부
</details>

<details><summary><b>그 이전</b></summary>

확인할 수 있는 변경 이력이 없습니다. 첫 게시 전의 `사용안내.txt`에는 "정적 검토본입니다. 실제 강의 전 별도 Mac에서 먼저 확인하세요."라고 적혀 있었습니다.
</details>

<details><summary><b>알려진 문제</b></summary>

- 마크다운 버튼(`macdown`) 설치 불가
- 설치 실패 시 원인별 안내 대신 일반 안내만 표시
- 화면에 `작업 폴더 · 미선택`이 보이지만 이 키트에는 폴더 선택 기능이 없음 (사용에는 영향 없음)
- 실제 Mac 시험 전
</details>

---

## 21. 법률 · 저작권 · 라이선스 · 상업적 이용

> 아래 내용은 **참고용이며 법적 효력을 보장하지 않습니다.** 중요한 결정(상업 배포, 회사 도입 등)은 변호사 확인을 권합니다.

### 21-1. 이 키트의 라이선스

**Apache License 2.0** (SPDX: `Apache-2.0`) · Copyright 2026 SoDam AI Studio
원문: [LICENSE](./LICENSE) · 고지: [NOTICE](./NOTICE) · [공식 페이지](https://www.apache.org/licenses/LICENSE-2.0)

적용 범위: 이 폴더의 **코드, 문서, 화면 그림**. 키트가 설치하는 외부 프로그램은 **포함되지 않습니다.**

| 할 수 있나요? | 답 | 조건 |
|---|---|---|
| 개인·회사에서 사용 | 가능 | — |
| 수업·상업 목적 사용 | 가능 | — |
| 수정 · 복제 · 포크 | 가능 | 수정한 파일에 바꿨다는 표시 |
| 재배포 · 판매 | 가능 | `LICENSE` 동봉, 저작권 표시와 `NOTICE` 유지 |
| 소스코드 공개 의무 | 없음 | — |
| 특허 | 기여자의 특허 사용 허락 포함 | 이 키트를 두고 특허 소송을 걸면 그 허락이 끝남 |
| "SoDam AI Studio" 이름·로고 사용 | 허락 안 됨 | 출처를 밝히는 정도만 |
| 보증 | **없음** ("있는 그대로") | 법이 허용하는 범위에서 책임 제한 |

법령상 배제할 수 없는 책임까지 없어지는 것은 아닙니다. 예를 들어 대한민국 [약관의 규제에 관한 법률 제7조](https://www.law.go.kr/법령/약관의규제에관한법률)는 고의·중대한 과실 책임을 배제하는 약관 조항을 무효로 합니다. 오픈소스 라이선스에 이 법이 어떻게 적용되는지는 **전문가 확인이 필요**합니다.

### 21-2. 설치되는 프로그램

프로그램 자체는 **이 키트에 들어 있지 않으며**, Homebrew가 공식 배포처에서 받습니다. 각 프로그램의 라이선스·약관에 **설치하는 사람(또는 소속 조직)이 동의**하게 됩니다. 키트의 Apache 2.0은 이 프로그램들에 적용되지 않습니다.

| 주의가 필요한 것 | 핵심 조건 | 원문 |
|---|---|---|
| Docker Desktop | 직원 250명 미만 **그리고** 연 매출 1,000만 달러 미만인 소기업, 개인, 교육, 비상업 오픈소스는 무료. 그 밖(큰 회사, 정부 등)은 유료 구독 | https://docs.docker.com/subscription/desktop-license/ |
| Claude Code | Pro·Max·Team·Enterprise·Console 등 유료 계정 필요. 제품·서비스에 Claude Code를 미리 설치해 제공하는 경우 상업 약관이 적용됨. 설치 스크립트 배포가 여기에 해당하는지는 **확인 필요** | https://code.claude.com/docs/en/legal-and-compliance |
| VS Code | Microsoft의 별도 사용 조건 (소스코드는 MIT, 배포 앱은 별도) | https://code.visualstudio.com/license |
| Android Studio · Platform-Tools | Android SDK 약관 동의, SDK 재배포 금지 (약관이 두 도구를 이름으로 지정하지는 않아 범위는 확인 필요) | https://developer.android.com/studio/terms |
| Ollama와 AI 모델 | 도구는 MIT, **모델마다 라이선스가 다르며** 상업적 이용 제한이 있는 모델도 있음 | https://ollama.com/ |
| Railway · Stripe | 서비스 약관과 요금 | https://railway.com/ · https://stripe.com/ |

그 밖의 도구는 대부분 오픈소스(MIT, Apache-2.0, BSD, GPL 등)입니다. 전체 목록과 라이선스 표시는 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)에 있습니다.

**요약**: 키트를 상업적으로 써도 되는 것과, 키트로 설치한 도구를 상업적으로 써도 되는 것은 **별개**입니다.

### 21-3. 개인정보

- 키트는 개인정보를 수집하거나 외부로 보내지 않습니다(코드 확인).
- 작업 기록과 백업은 **내 Mac에만** 저장됩니다. 백업에는 계정 이름·비밀값이 있을 수 있습니다.
- Homebrew 통계와 각 도구·서비스의 개인정보 처리는 각 회사의 정책을 따릅니다.
- 강사가 학생 Mac에서 사용할 때는 학생에게 설치 대상과 제거 영향을 알리고 동의를 받으세요. 화면 공유 중에는 계정 정보가 보이지 않게 하세요.

### 21-4. 상표

macOS, Mac, Apple은 Apple Inc.의, Homebrew와 각 도구 이름은 해당 소유자의 상표입니다. 이 키트는 **독립적으로 만든 도구**이며 어느 회사와도 제휴·후원 관계가 없습니다. 이름은 무엇을 설치하는지 알려 주기 위해서만 사용합니다.

---

[▲ 목차로](#목차) · [English](./README.en.md)
