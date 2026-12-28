# Dev_One-Click_Setting_Kit · macOS edition

[한국어](./README.md) · **English**

A practice kit for the Mac: **pick a button** to install, check, update or remove the tools used for learning to code and for development.
A button never runs anything by itself. Nothing happens until **you type a confirmation word in Terminal**.

> [!IMPORTANT]
> **This edition has not been tested on a real Mac yet.** The code was reviewed by reading it, and its behaviour was tested on Linux with a fake installer. Try it on a practice Mac before using it in a class or at work.

> [!NOTE]
> **The screens and Terminal messages are in Korean only.** This guide shows the exact Korean text of each button and each word you have to type, so you can copy and paste them.

![The kit's home screen: an install status box followed by buttons grouped into start, install, manage and help](./docs/images/01-home.png)

<sub>Figure 1. Home screen. The three screenshots were made by running the real kit code on Linux with a fake Homebrew and viewing it in a Windows browser. Fonts and shapes may differ slightly on a Mac.</sub>

---

## Contents

**For first-time users**

1. [What is this kit?](#1-what-is-this-kit)
2. [Main features](#2-main-features)
3. [What you need first](#3-what-you-need-first)
4. [Required programs](#4-required-programs)
5. [How to download](#5-how-to-download)
6. [Installation (preparing your Mac)](#6-installation-preparing-your-mac)
7. [Quick start](#7-quick-start)
8. [How to run it](#8-how-to-run-it)
9. [How to use it](#9-how-to-use-it)
10. [Settings](#10-settings)
11. [Problems and errors](#11-problems-and-errors)
12. [FAQ](#12-faq)

**For instructors, administrators and developers**

13. [Commands](#13-commands)
14. [How it works](#14-how-it-works)
15. [Workflow](#15-workflow)
16. [Architecture](#16-architecture)
17. [Security and data flow](#17-security-and-data-flow)
18. [Where the files are](#18-where-the-files-are)
19. [Test, build and share](#19-test-build-and-share)
20. [Update notes](#20-update-notes)
21. [Law, copyright, licence and commercial use](#21-law-copyright-licence-and-commercial-use)

### If a diagram shows up as code

The diagrams here are written in a text format called `mermaid`. Sites such as GitHub usually draw them as pictures; programs without support, such as a plain text editor, show the code. **That is fine.** Every diagram is followed by a table with the same information.

---

## 1. What is this kit?

The Mac has a program called [Homebrew](https://brew.sh/) that installs developer tools (think of it as an app store for developers). Normally you type its commands into Terminal (a window where you type instructions). This kit turns those commands into **buttons and numbers**.

| Who | What they can do |
|---|---|
| Students new to coding | Install the basic class tools with one button |
| Instructors | Check what is installed on a student's Mac and install by course level |
| Developers · administrators | Pick packages by number to install, update or remove |

**What this kit does not do**

- It does not install Homebrew or Python for you (you prepare them yourself, see [section 6](#6-installation-preparing-your-mac)).
- It does not sign you in, create accounts or take payments.
- It does not switch off or change your Mac's security settings.

---

## 2. Main features

| Menu | Button | What it does |
|---|---|---|
| 시작 (Start) | 설치 경로 점검 (Check install paths) | Looks for brew · git · node · npm · python3 · docker (changes nothing) |
| 설치 (Install) | 추천 설치 (Recommended) | Git, Python 3.13, Node.js 24, VS Code |
| 설치 | AI 코딩 (AI coding) | Recommended + Claude Code |
| 설치 | 중급 · 고급 · 전체 과정 (Intermediate · Advanced · Full course) | More tools at each level |
| 설치 | 모바일 · 웹 · 데스크톱 · 데이터·서버 (Mobile · Web · Desktop · Data/Server) | Bundles by field |
| 설치 | 번호로 선택 (Pick by number) | Any of the 31 packages |
| 설치 | 마크다운 (Markdown) | **Currently cannot install** ([why](#the-markdown-button-fails)) |
| 관리 (Manage) | 버전 확인 (Check versions) | Shows what is installed and its version (changes nothing) |
| 관리 | 선택 업데이트 (Update selected) | Updates only the numbers you pick |
| 관리 | 선택 제거 (Remove selected) | Removes only the numbers you pick |
| 관리 | 목록 전체 제거 · 항목별 승인 (Remove everything in the list, approve each) | Removes listed packages, **asking about each one** |
| 도움말 (Help) | 오류별 해결 방법 (Error help) | Prints a list of error tips in Terminal |

At the bottom of the screen, three folded sections open when clicked: **그림으로 따라 하기 · 4단계** (picture guide in 4 steps), **오류별 원인과 해결 방법** (error causes and fixes) and **이번 창의 최근 작업** (recent tasks in this window).

The exact contents of each bundle are listed in [section 13](#13-commands).

---

## 3. What you need first

### Computer

| Item | Details |
|---|---|
| Operating system | **macOS 15 (Sequoia) or later recommended.** This is Homebrew's officially supported level. Older versions may work but are unsupported |
| Chip | **Apple Silicon (M1 or later)** recommended. Intel Macs are in a lower Homebrew support tier, and support is planned to end in or after September 2027 |
| Free space | Depends heavily on what you choose. Leave plenty of room for large tools such as Android Studio, Flutter or Docker (the kit does not estimate size) |
| Internet | Needed to install and update |
| Permission | Installing Homebrew asks for an **administrator password**. On a school or company Mac, get permission first |

**Check your Mac:** Apple menu () at the top left → **About This Mac**. "Chip: Apple …" means Apple Silicon; "Processor: … Intel" means Intel. [Apple's guide](https://support.apple.com/en-us/116943)

### Required and optional

| Type | What | Without it |
|---|---|---|
| **Required** | Homebrew | Install, update, remove and version buttons stop with "Homebrew가 필요합니다" (Homebrew is needed) |
| **Required** | Python 3.9 or later | The kit itself will not start |
| Required | Terminal and a web browser | Already on every Mac. If the browser will not open, use the number menu in Terminal |
| Optional | A paid account for Claude Code | You can install Claude Code but cannot sign in |
| Optional | GitHub · Railway · Stripe accounts | Only the online features of those tools are unavailable |

---

## 4. Required programs

### Needed to start the kit (you prepare these)

| Program | In plain words | Cost | Official address |
|---|---|---|---|
| Homebrew | Installer manager for developer tools on Mac | Free | https://brew.sh/ |
| Python 3.9 or later | The language that runs this kit | Free | https://www.python.org/downloads/macos/ |

> Installing Homebrew also installs Apple's **Command Line Tools** if they are missing. These usually include Python 3, so the kit may start without a separate Python install (not yet checked on a real Mac). If you see "Python 3.9 이상이 필요합니다" (Python 3.9 or later is needed), install it from python.org.

### What the kit can install for you (all optional)

Costs below assume **personal learning**; see [section 21](#21-law-copyright-licence-and-commercial-use) for business use. The kit does not pin versions; it installs whatever Homebrew offers that day. The versions below were **checked on 2026-12-28**.

| No. | Package name | Version | In plain words | Cost · notes | Official address |
|---|---|---|---|---|---|
| 1 | `git` | 2.98.0 | Keeps the history of code changes | Free | https://git-scm.com |
| 2 | `python@3.13` | 3.13.18 | Python language | Free | https://www.python.org/ |
| 3 | `node@24` | 24.24.0 | Runs JavaScript | Free | https://nodejs.org/ |
| 4 | `visual-studio-code` | 1.151.1 | Code editor | Free (Microsoft terms) | https://code.visualstudio.com/ |
| 5 | `claude-code` | 2.1.352 | AI coding assistant in Terminal | **Paid account needed** | https://claude.com/product/claude-code |
| 6 | `git-lfs` | 3.8.1 | Handles large files | Free | https://git-lfs.com/ |
| 7 | `gh` | 2.108.0 | GitHub command tool | Free (account needed) | https://cli.github.com/ |
| 8 | `powershell` | 7.7.1 | Microsoft's command shell | Free | https://github.com/PowerShell/PowerShell |
| 9 | `pnpm` | 12.31.0 | Installs JavaScript parts | Free | https://pnpm.io/ |
| 10 | `bun` | 1.4.5 | Runs and installs JavaScript | Free | https://bun.com/ |
| 11 | `ollama` | 0.40.26 | Runs AI models on your own computer | Tool is free; **each model has its own terms** | https://ollama.com/ |
| 12 | `temurin@21` | 21.0.13.1 | Java runtime and tools | Free | https://adoptium.net/ |
| 13 | `go` | 1.27.5 | Go language | Free | https://go.dev/ |
| 14 | `rust` | 1.101.0 | Rust language | Free | https://www.rust-lang.org/ |
| 15 | `flutter` | 3.50.1 | Builds mobile and web apps | Free | https://flutter.dev/ |
| 16 | `railway` | 5.91.2 | Deploys to Railway servers | Tool free; **server use may be billed** | https://railway.com/ |
| 17 | `stripe-cli` | 1.57.0 | Tests Stripe payments | Tool free; payment service has fees | https://docs.stripe.com/stripe-cli |
| 18 | `ruby` | 4.0.10 | Ruby language | Free | https://www.ruby-lang.org/ |
| 19 | `php` | 8.6.1 | PHP language | Free | https://www.php.net/ |
| 20 | `android-studio` | 2026.2.3.7 | Android app development program | Free (SDK terms) | https://developer.android.com/studio/ |
| 21 | `android-platform-tools` | 37.0.3 | Commands for connecting phones | Free (SDK terms) | https://developer.android.com/tools/releases/platform-tools |
| 22 | `docker-desktop` | 4.103.0 | Containers (isolated run boxes) | Free for personal, education and small business; **paid for large organisations**. macOS 14 or later | https://www.docker.com/products/docker-desktop |
| 23 | `postgresql@17` | 17.12 | Database | Free | https://www.postgresql.org/ |
| 24 | `cmake` | 4.5.2 | C/C++ build tool | Free | https://www.cmake.org/ |
| 25 | `macdown` | 0.7.2 | Markdown editor | **Cannot install** (disabled in Homebrew) | https://macdown.uranusjr.com/ |
| 26 | `python@3.12` | 3.12.16 | Older Python | Free | https://www.python.org/ |
| 27 | `ruby@3.3` | 3.3.14 | Older Ruby | Free | https://www.ruby-lang.org/ |
| 28 | `temurin@17` | 17.0.21.1 | Java 17 | Free | https://adoptium.net/ |
| 29 | `temurin@11` | 11.0.33.1 | Java 11 | Free | https://adoptium.net/ |
| 30 | `python@3.14` | 3.14.11 | Another Python version | Free | https://www.python.org/ |
| 31 | `ruby@3.4` | 3.4.13 | Another Ruby version | Free | https://www.ruby-lang.org/ |

The numbers match the ones shown on the kit's **번호로 선택** (Pick by number) screen.

---

## 5. How to download

Get it from a GitHub **Release** (a published, numbered version).

1. Press **[Download the latest version (Dev_One-Click_Setting_Kit_MacOS.zip)](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/releases/latest/download/Dev_One-Click_Setting_Kit_MacOS.zip)**. If the link does not work, open the [Release page](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/releases/latest) and press the file of the same name under **Assets**.
2. In Finder (the blue face icon), open **Downloads** and **double-click the ZIP once** to unpack it. (Your browser may unpack it for you.)
3. Put the resulting `Dev_One-Click_Setting_Kit_MacOS` folder where you like, such as `Documents`, **as a whole folder**.
4. Check that the folder contains all of `시작.command`, `터미널.command`, `kit.py`, `dashboard.html` and `menu.json`. **Moving a single file on its own will not work.**

If you need the newest work that is not in a Release yet, use **Code → Download ZIP** on the repository (the folder name ends in `-main`) or `git clone` below.

```bash
git clone https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS.git
```

> Do not run a `.command` file from a source you do not know. A `.command` file runs commands on your Mac right away.

---

## 6. Installation (preparing your Mac)

The kit has no installer. **You keep the folder and double-click.** Do the preparation below once.

### 6-1. Open Terminal

Press `command (⌘)` + `space` → type `Terminal` → click it. ([Apple's guide](https://support.apple.com/en-us/guide/terminal/apd5265185d-f365-44cb-8b09-71a064a42125/mac))

### 6-2. Install Homebrew

First check whether you already have it. Paste this into Terminal and press Enter:

```bash
brew --version
```

If you see `Homebrew` followed by a version number, you have it: go to [6-3](#6-3-turn-off-homebrew-analytics-optional). If you see `command not found`, paste the install command from [brew.sh](https://brew.sh/):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- When it asks for your **administrator password**, type it and press Enter (nothing appears as you type; that is normal).
- When it finishes, **copy and run exactly** the commands shown under **`Next steps`**. If you skip this, Terminal cannot find `brew`.
- Success check: `brew --version` shows a version.

### 6-3. Turn off Homebrew analytics (optional)

Homebrew sends anonymous statistics such as installed package names and macOS version ([details](https://docs.brew.sh/Analytics)). To opt out:

```bash
brew analytics off
```

### 6-4. Check Python

```bash
python3 --version
```

`Python 3.9` or later is enough. Otherwise download the macOS installer from [python.org](https://www.python.org/downloads/macos/).

---

## 7. Quick start

```mermaid
flowchart TD
    A["1. Prepare: Homebrew and Python"] --> B["2. Double-click 시작.command"]
    B --> C["3. Press 설치 경로 점검"]
    C --> D["4. Press 추천 설치"]
    D --> E["5. Type 진행 in Terminal"]
    E --> F["6. Press 버전 확인 and type 진행"]
```

**Diagram A. First-time order** — after preparing, open the file, check, install and verify. You always type a word in Terminal before anything is installed.

| Step | Where | What | What you should see |
|---|---|---|---|
| 1 | Terminal | Preparation in [section 6](#6-installation-preparing-your-mac) | `brew --version` and `python3 --version` show versions |
| 2 | Finder | Double-click `시작.command` | A Terminal window and a browser page open |
| 3 | Browser | **설치 경로 점검** (Check install paths) | Top box shows `brew 있음 · git 있음 …` (있음 = found) |
| 4 | Browser | **추천 설치** (Recommended) | "터미널에서 대상과 명령을 확인하세요" (check the target in Terminal) |
| 5 | **Terminal** | Type `진행` and press Enter | Each item shows `완료` (done) or `설치됨` (already installed) |
| 6 | Browser → Terminal | **버전 확인** (Check versions) → `진행` | Versions of the installed tools |

> [!TIP]
> The first time you open `시작.command`, macOS may warn about an unidentified developer. See [section 11](#macos-shows-a-warning-when-opening-시작command).

---

## 8. How to run it

### Way A. With the screen (default)

1. Open the kit folder in Finder.
2. Double-click `시작.command`.
3. Terminal prints a line like `http://127.0.0.1:number / 종료 Control+C …` and the browser opens. **Keep the Terminal window open.** The real work and your confirmations happen there.

`127.0.0.1` means "this Mac itself". Other computers cannot connect to it.

### Way B. Number menu in Terminal

Double-click `터미널.command`. No browser: type a number to choose. Type `0` to quit.

### Way C. Run from Terminal (if double-click does not work)

In Terminal type `cd ` (cd and a space), **drag the kit folder** from Finder into the window, press Enter, then:

```bash
zsh 시작.command
```

For the number menu use `zsh 시작.command --terminal`.

### Quitting

While Terminal is waiting, press `control` + `C`; it prints `키트를 종료합니다.` (the kit is closing). **Closing the browser tab does not stop it.**

---

## 9. How to use it

### 9-1. Confirmation words (most important)

A browser button is only a **request**. The task starts after you type the exact Korean word in Terminal. Copy and paste it if you cannot type Korean.

| When | Type in Terminal | Meaning |
|---|---|---|
| Install · update · check versions | `진행` | proceed |
| Remove | `제거` | remove |
| GitHub settings backup (when removing gh) | `백업` | back up |
| Retry after a failed install | `재시도` | retry |

- At a question **before** a task starts, any other text or just Enter **cancels**, and nothing changes.
- At a question **during** a task (per-item `제거`, or `재시도`), Enter only skips that item. What was already done stays.
- **Read the package list** in Terminal before typing.

![Right after pressing Recommended: the buttons are greyed out and the status box asks you to check the target and command in Terminal](./docs/images/02-waiting.png)

<sub>Figure 2. After pressing a button. The screen is waiting; it moves only after you type `진행` in Terminal. Other buttons are disabled meanwhile.</sub>

### 9-2. Install

1. Press the install button you want.
2. Terminal shows the targets, for example `Homebrew 설치 git python@3.13 …`.
3. Type `진행`.
4. Items you already have are skipped as `설치됨`; only missing ones are installed. Some programs (such as Java) ask for your Mac password during installation.
5. When it finishes, the screen lists the result for each item.

![The screen after installing, showing 설치됨 (already installed) or 완료 (done) for each item](./docs/images/03-done.png)

<sub>Figure 3. Results after installing</sub>

**Pick by number:** Terminal lists numbers 1–31. Type several separated by **spaces**, such as `1 4 7`. An empty line cancels; a number out of range shows `표시된 번호만 입력하세요.` (enter only listed numbers).

### 9-3. Check the installed tools

Open a **new Terminal window**.

| Tool | Check command | Note |
|---|---|---|
| Git | `git --version` | |
| Python 3.13 | `python3.13 --version` | `python3` may be the Mac's own Python |
| Node.js 24 | `"$(brew --prefix node@24)/bin/node" --version` | To type just `node`, see [section 10](#10-settings) |
| VS Code | `code --version` | Also appears in Applications |
| Claude Code | `claude --version` | Sign-in needed on first run |
| Git LFS | `git lfs version` | Run `git lfs install` once before use |
| PowerShell | `pwsh --version` | |
| Java | `java -version` | |
| Flutter | `flutter --version` | `flutter doctor` shows further setup |
| Android tools | `adb --version` | |
| PostgreSQL 17 | `"$(brew --prefix postgresql@17)/bin/psql" --version` | Start the server: `brew services start postgresql@17` |

### 9-4. Update

**선택 업데이트** (Update selected) → type numbers → `진행`. **Only installed items** are updated; missing ones show `없음` (not found).

The kit runs Homebrew with **automatic list refresh turned off**. To reach the newest versions, run `brew update` once in Terminal before updating.

### 9-5. Remove

```mermaid
flowchart TD
    A["Remove selected or remove whole list"] --> B{"Is gh in the list"}
    B -->|"yes"| C["Type 진행, then gh settings check"]
    B -->|"no"| D["Type 제거"]
    C -->|"no settings, or typed 백업"| D
    C -->|"settings exist, no backup"| X["Everything stops"]
    D --> E{"2 or more picked"}
    E -->|"yes"| F["Type 제거 for each installed item"]
    E -->|"no"| G["Removed right away"]
```

**Diagram B. Questions asked when removing** — removal is hard to undo, so the kit asks several times. If the GitHub tool (gh) is included, its settings are backed up first.

| Order | Situation | What happens |
|---|---|---|
| 1 | `gh` is in the list (always true for **목록 전체 제거**, remove whole list) | `진행` → if a settings folder exists, type `백업`. If you do not, **the whole removal stops**. With no settings, it goes on |
| 2 | Always | The target list is shown; type `제거` |
| 3 | 2 or more picked | `제거` is asked again for each installed item. Enter alone skips it (`건너뜀`) |
| 4 | Only 1 picked | Removed without a further question |

> [!WARNING]
> **Tools you did not install with this kit can also be removed.** For example, a `git` you installed earlier with Homebrew will be deleted too. Read the list; if unsure, press Enter to skip.

The GitHub settings backup is saved to `~/Sodam-GH-Backups/date-time-id/`. The sign-in file `hosts.yml` is left out, but the copy is **plain text and other files may hold secrets**, so never send it to anyone.

### 9-6. Records

Results of install, update, remove and version checks are written to `~/Library/Logs/SodamDev/date-time.txt`. They contain the kind of task, package names and results. (`~` is your user folder. In Finder choose **Go** → **Go to Folder** and paste the path.)

---

## 10. Settings

There is **nothing you have to set, and no environment variable is needed.**

| Setting | How |
|---|---|
| Light or dark screen | ☀ / ☾ at the top right. It starts from your Mac's setting. Your choice may not be kept after restarting the kit (the port number in the address changes each time) |
| Language | Screens and Terminal messages are Korean only |

(Advanced) If `GH_CONFIG_DIR` or `XDG_CONFIG_HOME` is already set in the terminal that started the kit, the backup made before removing gh also checks that location. You do not need to set either one.

### Using `node` and `psql` by their short names (optional)

`node@24` and `postgresql@17` are installed in a way Terminal does not find automatically. To use `node` or `psql`, run only the line you need once, then open a **new Terminal**.

```bash
echo 'export PATH="$(brew --prefix node@24)/bin:$PATH"' >> ~/.zprofile
echo 'export PATH="$(brew --prefix postgresql@17)/bin:$PATH"' >> ~/.zprofile
```

`~/.zprofile` is a settings file Terminal reads when it starts. To undo, open it with `open -e ~/.zprofile` and delete the line.

---

## 11. Problems and errors

When an install or removal fails, the kit shows only a **general Korean message** (`터미널의 첫 오류와 대상 폴더를 확인하세요…`, "check the first error in Terminal"). The real cause is **Homebrew's English message** above it. Scroll up and find the first line starting with `Error:`.

### By symptom

| Symptom | Cause | Fix |
|---|---|---|
| `Python 3.9 이상이 필요합니다` | Python missing or too old | [6-4](#6-4-check-python) |
| `Homebrew가 필요합니다` | No Homebrew | [6-2](#6-2-install-homebrew) |
| `취소했습니다` (cancelled) | Confirmation word differed | Press the button again and type it exactly |
| Buttons do not respond | A task is running | Check whether Terminal is waiting for input |
| `연결을 확인할 수 없습니다` (cannot connect) | The kit has stopped | Open `시작.command` again |
| Browser does not open | Browser settings | Open the `http://127.0.0.1:…` address from Terminal on the same Mac, or use `터미널.command` |
| `중단 · 경로와 권한을 확인하세요` (stopped) | Control+C during a task, or a permission problem | The kit is still running. Check the cause and retry |
| `No available formula` · `No Cask` | Homebrew's list is old | Run `brew update` in Terminal, then retry |
| `No space left` | Disk full | Free up space and retry |
| `Permission denied` | Folder permission | Close other installers and retry. **Do not turn off security features** |
| `It seems there is already an App at …` | You installed that app yourself earlier | Simply keep using that app |
| `command not found` after installing | New Terminal needed, or a PATH issue | [9-3](#9-3-check-the-installed-tools), [section 10](#10-settings) |
| Check says `node 있음` but Terminal cannot find it | The kit knows where `node@24` is, Terminal does not | [section 10](#10-settings) |

### macOS shows a warning when opening 시작.command

**First make sure** the file comes from a source you trust, then follow Apple's method.

1. Double-click once, read the warning and close it.
2. Apple menu → **System Settings** → **Privacy & Security** → scroll down → **Open Anyway**.
3. Choose **Open** in the next warning.

([Apple: safely open apps on your Mac](https://support.apple.com/en-us/102445)) If a school or company Mac blocks it, ask the administrator.

### "You do not have permission to execute"

The way the ZIP was made may have dropped the run permission. Go into the folder as in [Way C](#way-c-run-from-terminal-if-double-click-does-not-work), then:

```bash
chmod +x 시작.command 터미널.command
```

### The Markdown button fails

Homebrew **disabled installing `macdown` from 2026-09-01** (it does not pass macOS security checks). This is not a fault in the kit; the button is still there. Instead, open a `.md` file in **VS Code** and press `command` + `shift` + `V` for a preview.

---

## 12. FAQ

<details><summary><b>Can I use it on Windows?</b></summary>

No. This kit is for macOS only. There is a separate kit for Windows.
</details>

<details><summary><b>Does installing cost money?</b></summary>

The kit is free. Among the tools, Claude Code needs a paid account, Docker Desktop is paid for larger organisations, and server services such as Railway may bill by usage.
</details>

<details><summary><b>Where does my information go?</b></summary>

The kit's code has no part that sends information over the internet. Homebrew and the installed programs use the internet on their own. See [section 17](#17-security-and-data-flow).
</details>

<details><summary><b>I pressed an install button by mistake.</b></summary>

If you have not typed `진행` in Terminal, nothing was installed. Just press Enter.
</details>

<details><summary><b>Installing takes very long.</b></summary>

Large tools (Android Studio, Flutter, Docker and so on) can take a long time. Moving text in Terminal is normal. To stop, press `control` + `C`. What is already installed stays.
</details>

<details><summary><b>Will pressing install again install things twice?</b></summary>

No. Items you already have are skipped as `설치됨`.
</details>

<details><summary><b>If I delete the kit, are the installed tools removed too?</b></summary>

No. Only the folder is deleted. Remove the tools with the kit's remove menu first.
</details>

---

## 13. Commands

What each button asks Homebrew to do. The source is `menu.json`. A name starting with `@` is an app-style package (cask) and runs as `brew install --cask name`. `*` means the list you pick by number.

| No. | Button | Command |
|---|---|---|
| 1 | 설치 경로 점검 | `doctor` (only looks for files) |
| 2 | 추천 설치 | `brew install git python@3.13 node@24 @visual-studio-code` |
| 3 | AI 코딩 | No. 2 + `@claude-code` |
| 4 | 중급 | No. 3 + `git-lfs gh powershell pnpm bun ollama` |
| 5 | 고급 | No. 4 + `@temurin@21 go rust @flutter railway stripe-cli` |
| 6 | 전체 과정 | No. 5 + `ruby php` |
| 7 | 번호로 선택 | `brew install *` |
| 8 | 모바일 | `brew install @android-studio @android-platform-tools @temurin@21 @flutter` |
| 9 | 웹 | `brew install git node@24 pnpm @visual-studio-code` |
| 10 | 데스크톱 | `brew install git cmake rust` |
| 11 | 데이터·서버 | `brew install python@3.13 postgresql@17 @docker-desktop` |
| 12 | 마크다운 | `brew install @macdown` (disabled) |
| 13 | 버전 확인 | `brew list` (read only) |
| 14 | 선택 업데이트 | `brew upgrade *` |
| 15 | 선택 제거 | `brew uninstall *` |
| 16 | 목록 전체 제거 · 항목별 승인 | `brew uninstall` over all 31 |
| 17 | 오류별 해결 방법 | Prints the tip list |

It does not matter where you run it from: `시작.command` first moves to its own folder.

---

## 14. How it works

1. `시작.command` finds Python 3.9 or later and runs `kit.py`. It looks in this order: `/opt/homebrew/bin/python3` → `/usr/local/bin/python3` → the python.org install → `/usr/bin/python3`.
2. `kit.py` reads `menu.json` and starts a small web server that opens only on this Mac.
3. The browser shows `dashboard.html` and asks for the state about every 2 seconds.
4. When you press a button the task goes into a **queue** and Terminal asks for the confirmation word.
5. If the word matches, it runs the `brew` command and records the result on screen and in a log file.

It does **one task at a time**.

```mermaid
stateDiagram-v2
    state "Idle" as S1
    state "Waiting for the word" as S2
    state "Running" as S3
    [*] --> S1
    S1 --> S2: button pressed
    S2 --> S1: cancelled
    S2 --> S3: word matches
    S3 --> S1: done or failed
```

**Diagram C. The kit's states** — while it waits for the word or runs a task, it accepts no other button.

| State | Screen | Next |
|---|---|---|
| Idle | Buttons enabled | Pressing a button leads to waiting |
| Waiting for the word | Buttons greyed | Match runs it, otherwise back to idle |
| Running | Buttons greyed, current item shown | Back to idle when done |

---

## 15. Workflow

The recommended flow in a class or on a new Mac.

```mermaid
flowchart LR
    W1["Check"] --> W2["Install"]
    W2 --> W3["Check versions"]
    W3 --> W4["Use and learn"]
    W4 --> W5["Update selected"]
    W5 --> W3
    W4 --> W6["Remove selected"]
```

**Diagram D. Recommended flow** — check versions after installing, then update or remove only when needed.

| Stage | Button | Purpose |
|---|---|---|
| Check | 설치 경로 점검 | See what is already there |
| Install | 추천 설치 and others | Only what you need |
| Check versions | 버전 확인 | Compare the result |
| Use and learn | — | Run the class |
| Update selected | 선택 업데이트 | Check versions again afterwards |
| Remove selected | 선택 제거 | Clean up after the class |

---

## 16. Architecture

```mermaid
flowchart TB
    U["User"]
    subgraph MAC["My Mac"]
        L["시작.command<br/>finds Python"]
        K["kit.py<br/>the kit itself"]
        M["menu.json<br/>menu list"]
        D["dashboard.html<br/>screen layout"]
        B["Web browser"]
        T["Terminal"]
        H["Homebrew"]
        G["Log and backup folders"]
    end
    N["Official download servers on the internet"]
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

**Diagram E. Parts** — you use the browser and Terminal together. The part that talks to the internet is Homebrew.

| Part | Role |
|---|---|
| `시작.command` / `터미널.command` | Launchers: the first opens the screen, the second the number menu |
| `kit.py` | Menu handling, confirmations, running `brew`, local server (Python standard library only) |
| `menu.json` | The 17 buttons and 31 packages |
| `dashboard.html` | The screen. Loads no outside fonts, pictures or scripts |
| Homebrew | Does the actual downloading and installing |
| Log and backup folders | `~/Library/Logs/SodamDev`, `~/Sodam-GH-Backups` |

---

## 17. Security and data flow

```mermaid
sequenceDiagram
    actor U as User
    participant B as Browser
    participant K as kit.py
    participant H as Homebrew
    participant N as Download servers
    U->>B: press Recommended
    B->>K: task number and one-time check value
    K->>U: show targets in Terminal
    U->>K: type 진행
    K->>H: brew list and brew install
    H->>N: download packages and statistics
    N-->>H: install files
    H-->>K: success or failure
    K->>K: save result to a log file
    K-->>B: state and result
```

**Diagram F. Data flow of one install** — the browser sends only a task number; your typing in Terminal decides whether it runs.

| Order | From → To | Content |
|---|---|---|
| 1 | User → Browser | Press a button |
| 2 | Browser → kit.py | Task number, one-time check value |
| 3 | kit.py → User | Target list in Terminal |
| 4 | User → kit.py | `진행` |
| 5 | kit.py → Homebrew | Read installed list, install command |
| 6 | Homebrew → Download servers | Download request and (unless turned off) anonymous statistics |
| 7 | Download servers → Homebrew | Install files |
| 8 | Homebrew → kit.py | Success or failure |
| 9 | kit.py | Save the result to a log file |
| 10 | kit.py → Browser | State and result |

### Protections built in (read in the code and tested on Linux)

- The server opens only on `127.0.0.1` (this Mac), on a random port each time.
- It refuses requests with a different host name (Host), requests coming from another site (Origin) and requests with a wrong one-time check value.
- The page is restricted from loading outside material (CSP) and is not stored by the browser (no-store).
- Every change needs a person to type a word in Terminal.
- Log files are created readable only by you.

### Limits you should know

- **Another program or user on the same Mac** that discovers the port could view the page (recent tasks and so on). Running an install still requires typing in Terminal. On a shared Mac, quit as soon as you finish.
- The kit does not check the safety of Homebrew or of the programs it installs.
- There is no place in the kit to enter passwords, tokens or API keys. Do not paste them anywhere in it.

---

## 18. Where the files are

```text
kit folder/
├─ 시작.command              ← double-click (screen mode)
├─ 터미널.command            ← double-click (number menu)
├─ kit.py                    ← the kit itself
├─ menu.json                 ← menu and package list
├─ dashboard.html            ← screen (do not open it directly)
├─ 사용안내.txt              ← one-page Korean notes
├─ 명령목록.txt              ← command per button (Korean)
├─ README.md                 ← Korean guide
├─ README.en.md              ← this guide
├─ LICENSE                   ← Apache License 2.0 text
├─ NOTICE                    ← copyright notice
├─ THIRD_PARTY_NOTICES.md    ← notices about installed programs
├─ .gitattributes            ← line-ending rule (needed to run on a Mac)
├─ .gitignore                ← what is never uploaded to GitHub
└─ docs/images/              ← the 3 screenshots
```

| Created on your Mac | Location |
|---|---|
| Installed command tools | Apple Silicon `/opt/homebrew`, Intel `/usr/local` |
| Installed apps | Applications folder (`/Applications`) |
| Task records | `~/Library/Logs/SodamDev/` |
| GitHub settings backups | `~/Sodam-GH-Backups/` |

---

## 19. Test, build and share

*(for developers and administrators)*

**Build:** none. The Python and HTML files run as they are. No outside Python packages are needed.

**Checks that change nothing** (inside the kit folder):

```bash
python3 -c 'import ast; ast.parse(open("kit.py", encoding="utf-8").read())' && echo OK
python3 -m json.tool menu.json > /dev/null && echo OK
zsh -n 시작.command && zsh -n 터미널.command && echo OK
```

**Smoke test:** `zsh 시작.command --terminal` → `1` (check install paths, read only) → Enter → `0`.

**What was checked while writing** (2026-12-28)

| Checked | Not checked |
|---|---|
| 41 items on Linux (WSL, Python 3.12) with a fake Homebrew: menu, confirmation words, cancel, install, update, remove, backup, local server defences | Running on a real Mac |
| `kit.py` parses as Python 3.9 | zsh execution of the `.command` files, real Homebrew installs, Gatekeeper warnings |
| All 31 packages exist in Homebrew (`macdown` is disabled) | Behaviour of each installed tool |

**Sharing:** there is nothing to build and no server to deploy to. The ZIP attached to a GitHub **Release** ([section 5](#5-how-to-download)) is the normal way to share it. If you make your own ZIP to hand over on a USB stick, make it **on a Mac** so the run permission is kept. From one level above the kit folder:

```bash
zip -r mac-dev-kit.zip "kit folder name" -x '*/.*'
```

`-x '*/.*'` leaves out hidden items starting with a dot (such as temporary folders of work tools). Keep **LF** line endings in the `.command` and `.py` files (Windows line endings stop them running on a Mac).

### Publishing changes to GitHub (CLI)

This is for maintainers with write access. Do not push straight to `main`; make a working branch and go through a PR (a request to merge). `gh` is GitHub's official command tool ([install](https://cli.github.com/)). You only need the sign-in on the first line once.

```bash
gh auth login
git switch -c docs/my-change
git add README.md README.en.md
git commit -m "docs: update README"
git push -u origin docs/my-change
gh pr create --fill
gh pr merge --merge
```

- A `.command` file newly added on Windows is stored without the run permission. Before committing, run `git update-index --chmod=+x 시작.command 터미널.command`.
- Before uploading, check `git status` and `git diff --staged` for passwords, keys and personal information.
- Making a repository public is hard to fully undo, because copies and search caches can remain.

### Making a Release (CLI)

Publish a new version after the change is merged into `main`. `v1.0.1` is an example; use the new number.

```bash
git switch main
git pull --ff-only
git archive --format=zip --prefix=Dev_One-Click_Setting_Kit_MacOS/ -o Dev_One-Click_Setting_Kit_MacOS.zip HEAD
gh release create v1.0.1 Dev_One-Click_Setting_Kit_MacOS.zip --target main --title "v1.0.1" --generate-notes
```

`git archive` keeps the run permission of the `.command` files inside the ZIP. Do not rename the attached file: the download link in [section 5](#5-how-to-download) points to this name.

**Changing it:** in `menu.json`, `actions` is `[group, button name, action]` and `packages` is the pick-by-number list. If you change them, update `명령목록.txt` and the READMEs too, and mark changed files as required by Apache 2.0.

---

## 20. Update notes

Git history starts with the first GitHub publication on 2026-12-28; no earlier change history exists. Published versions are under [Releases](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/releases) and every change is in the [commit history](https://github.com/sodam-ai/Dev_One-Click_Setting_Kit_MacOS/commits/main).

<details open><summary><b>v1.0.0 · 2026-12-28 · First Release</b></summary>

- Added the macOS program files (`kit.py`, `menu.json`, `dashboard.html`, `시작.command`, `터미널.command`). The code itself was not changed
- Added `README.md`, `README.en.md` and 3 screen pictures in `docs/images/`
- Corrected `NOTICE` and `THIRD_PARTY_NOTICES.md` to describe the macOS edition (text about the Windows kit had been mixed in)
- Corrected `사용안내.txt` and `명령목록.txt`, which described features this kit does not have
- Added `.gitattributes` (Mac line endings) and `.gitignore`, and recorded the run permission on the `.command` files
- `LICENSE` is unchanged
- Attached `Dev_One-Click_Setting_Kit_MacOS.zip` to the Release for download
</details>

<details><summary><b>Before that</b></summary>

No change history can be verified. Before the first publication, `사용안내.txt` said it was a "static review copy; check it on a separate Mac before a real class".
</details>

<details><summary><b>Known issues</b></summary>

- The Markdown button (`macdown`) cannot install
- A failed install shows only a general message instead of the cause
- The screen shows `작업 폴더 · 미선택` (working folder · none selected), but this kit has no folder selection (it does not affect use)
- Not yet tested on a real Mac
</details>

---

## 21. Law, copyright, licence and commercial use

> This section is **for reference and does not guarantee legal effect.** For important decisions (commercial distribution, company adoption and so on), please consult a lawyer.

### 21-1. Licence of this kit

**Apache License 2.0** (SPDX: `Apache-2.0`) · Copyright 2026 SoDam AI Studio
Full text: [LICENSE](./LICENSE) · Notice: [NOTICE](./NOTICE) · [Official page](https://www.apache.org/licenses/LICENSE-2.0)

Scope: the **code, documents and screenshots** in this folder. Outside programs installed by the kit are **not covered.**

| Can I…? | Answer | Condition |
|---|---|---|
| Use it personally or at a company | Yes | — |
| Use it for classes or commercially | Yes | — |
| Modify, copy, fork | Yes | Mark the files you changed |
| Redistribute, sell | Yes | Include `LICENSE`, keep copyright notices and `NOTICE` |
| Must I publish source code? | No | — |
| Patents | Contributors grant a patent licence | It ends if you start patent litigation over the kit |
| Use the name or logo "SoDam AI Studio" | Not granted | Only to say where it came from |
| Warranty | **None** ("as is") | Liability limited as far as law allows |

This does not remove liability that the law does not allow to be excluded. For example, [Article 7 of Korea's Act on the Regulation of Terms and Conditions](https://www.law.go.kr/법령/약관의규제에관한법률) voids terms that exclude liability for intent or gross negligence. How that applies to an open-source licence **needs expert review**.

### 21-2. Installed programs

The programs are **not included in this kit**; Homebrew downloads them from their official sources. **The person installing (or their organisation) agrees** to each program's licence and terms. The kit's Apache 2.0 does not apply to them.

| Take care with | Main condition | Source |
|---|---|---|
| Docker Desktop | Free for small businesses with fewer than 250 employees **and** less than US$10 million annual revenue, for personal use, education and non-commercial open source. Others (large companies, government and so on) need a paid subscription | https://docs.docker.com/subscription/desktop-license/ |
| Claude Code | Needs a paid account such as Pro, Max, Team, Enterprise or Console. Commercial terms apply to preinstalling Claude Code in your products or services; whether sharing a setup script counts **needs checking** | https://code.claude.com/docs/en/legal-and-compliance |
| VS Code | Microsoft's own licence terms (the source code is MIT, the shipped app is separate) | https://code.visualstudio.com/license |
| Android Studio · Platform-Tools | Accept the Android SDK terms; no redistribution of the SDK (the terms do not name these two tools, so the scope needs checking) | https://developer.android.com/studio/terms |
| Ollama and AI models | The tool is MIT; **each model has its own licence**, some restricting commercial use | https://ollama.com/ |
| Railway · Stripe | Service terms and fees | https://railway.com/ · https://stripe.com/ |

Most other tools are open source (MIT, Apache-2.0, BSD, GPL and so on). The full list with licence labels is in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

**In short:** being allowed to use the kit commercially and being allowed to use the tools it installs commercially are **separate questions**.

### 21-3. Personal information

- The kit does not collect personal information or send it anywhere (checked in the code).
- Task records and backups stay **on your Mac**. Backups may contain account names and secrets.
- Homebrew statistics and the privacy practice of each tool or service follow that company's policy.
- Instructors using it on a student's Mac should tell the student what will be installed and what removal affects, and get consent. Keep account details off shared screens.

### 21-4. Trademarks

macOS, Mac and Apple are trademarks of Apple Inc.; Homebrew and each tool name belong to their owners. This kit is an **independently made tool** with no affiliation with or endorsement by any of them. Names are used only to say what is installed.

---

[▲ Contents](#contents) · [한국어](./README.md)
