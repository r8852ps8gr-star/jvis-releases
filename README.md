# JVIS — a desktop workspace for Claude Code

**JVIS records what you do in Claude Code (what, why and how) project by project, on its own.** Each ticket gets its own Claude Code session, branch and worktree, so the work stays separate. JVIS also turns that record into views you can manage from: status, schedule, risks and a weekly report.

Free to download and use. For people who already use Claude Code. Mac (Apple Silicon) and Windows 10 / 11 (x64, preview). English and 한국어.

**[⬇ Download the latest release](https://github.com/r8852ps8gr-star/jvis-releases/releases/latest)** · [한국어](#한국어)

![Asking PMJV in the middle, the as-is / to-be process it drew on the whiteboard on the right](docs/img/pmjv-whiteboard.jpeg)

<sub>Ask PMJV (middle). It reads the ticket's records and draws the as-is and to-be process on the whiteboard (right): what is new and where each path stops.</sub>


## What it does

- **A person always gives the final approval.** Claude does the work, but every step that matters (a design choice, a test sign-off, a deploy) waits for you to approve it.
- **Records without asking.** Claude Code hooks save each request, tool call, changed file, commit and deploy under the project (ticket) they belong to. The next session starts from that record, not from scratch.
- **One session per ticket.** `jvis open <ticket>` starts Claude Code with the ticket's requirement, state and past decisions, on its own branch and worktree.
- **PM View.** Progress, schedule, due risks, cost and a weekly report for every open ticket, built from the record.
- **PMJV and the whiteboard.** A Claude session above the ticket sessions. It reads every ticket's record and draws on a whiteboard while you talk: as-is and to-be process flows (what is new, where each path stops), comparisons and charts. It does not edit code itself.
- **Voice mode (Mac only).** PMJV's face floats in a corner of the screen, over whatever app you are in. Ask out loud and it answers out loud, in a voice built into the app, and opens the whiteboard when you press the face. Speech is recognized and the voice is made on your Mac: no sound leaves it, only the text of your question goes to Claude. "Hear only my voice" lets you enroll your voice so other voices in the room are not taken as questions. Not available on Windows yet.
- **Your Claude, your machine.** The app and engine never call a model on their own. Models run only in the Claude Code sessions you open, on your own Claude subscription. Data stays in a local folder (SQLite plus Markdown per project).
- **Connect.** Git repositories, GitHub and Bitbucket Server (PRs), Jira and Confluence, and read-only collection from databases and HTTP APIs, each as a card. Tokens go into the OS keychain.
- **Salesforce (optional).** Add a Salesforce org card and you get org retrieve, Org Diff (your commit compared with each org), staged deploys and a SOQL Collector. Without a card these screens stay hidden.
- **`jvis` CLI.** `jvis ls`, `jvis state`, `jvis week` and more, from the terminal or from inside a session.

<sub>Every screenshot comes from a demo workspace with a made-up company and tickets.</sub>

![PM View with demo tickets](docs/img/pm-view.jpeg)

![A project chat in the middle with PMJV pinned beside it, and the ticket panel on the right](docs/img/session-pmjv.jpeg)

<sub>Chat in a project (ticket) with PMJV pinned beside it. Claude asks, builds and tests in the ticket's own session, and you approve each step. PMJV reads the same records and tells you what is still open before you approve. The ticket panel on the right fills from the record.</sub>

![Voice mode over VS Code: PMJV's face in the top right corner with the spoken question beside it, and the whiteboard open below it](docs/img/voice-mode.jpeg)

<sub>Voice mode (Mac only), here over VS Code. PMJV's face stays in a corner of the screen on top of whatever app you are in. The question you say shows beside it, the answer is read aloud, and pressing the face opens the whiteboard.</sub>

![Schedule view](docs/img/schedule.jpeg)

![Org Diff: your commit compared with each Salesforce org](docs/img/org-diff.jpeg)

## How the work flows

Two maps of what the system and Claude do and where a person decides, drawn for a Salesforce team. Click one to open it at full size.

<a href="docs/img/process-pm.en.png"><img src="docs/img/process-pm.en.png" width="400" alt="How a PM manages many requests: intake and assignment in order, then monitoring, coordination, reporting and environment upkeep in parallel"></a>
<a href="docs/img/process-ops.en.png"><img src="docs/img/process-ops.en.png" width="400" alt="From a production error back to a requirement: collect, detect, root cause, requirement handoff, prevention, and where each record is kept"></a>

<sub>Left: how a PM handles many requests at once. Right: how an error in production comes back as the next requirement, and where each record is kept.</sub>

## Install

| | Mac |
|---|---|
| OS | Apple Silicon (M1 or later), macOS 13+ |
| File | `JVIS-…-mac-electron.zip` |
| You need | git, [Claude Code](https://docs.anthropic.com/en/docs/claude-code), a Claude subscription |

1. Download from **[Releases](https://github.com/r8852ps8gr-star/jvis-releases/releases/latest)**: the Mac zip, or `JVIS-v2-<version>-windows-setup.exe` on Windows. Both files are on the same release. The Windows file is much smaller because it has no voice mode.
2. Mac: unzip it and move `JVIS.app` to Applications. The app is notarized by Apple.
   Windows: run the setup file. It installs for your account only. If 「Windows protected your PC」 appears, choose More info › Run anyway (the installer is not signed by a public authority).
3. The first time, JVIS asks for a data folder. Then its Setup screen checks git, Claude Code and your Claude sign-in.

To update: ⚙ › Settings › JVIS settings › App version › Check.

The full install guide comes with each download.

---

## 한국어

**JVIS 는 Claude Code 로 일하면 무엇을 왜 어떻게 했는지가 프로젝트(티켓)별로 저절로 남는 데스크톱 앱입니다.** 티켓마다 Claude Code 세션 · 브랜치 · 작업 폴더가 따로 열려서 일이 섞이지 않습니다. 쌓인 기록으로 진행 · 일정 · 위험 · 주간 보고 화면을 만듭니다.

Claude Code 를 이미 쓰는 사람을 위한 앱입니다. Mac (Apple Silicon) · Windows 10 / 11 (x64, 미리 보기판). 화면은 영어 · 한국어.

- **항상 사람이 최종 승인을 합니다**: 일은 Claude 가 하지만 중요한 단계(설계 선택 · 테스트 통과 · 배포)는 사람이 승인해야 넘어갑니다.
- **묻지 않고 기록**: 훅이 요청 · 도구 · 바뀐 파일 · 커밋 · 배포를 프로젝트별로 저장합니다. 다음 세션은 그 기록에서 시작합니다.
- **티켓마다 세션 하나**: `jvis open <티켓>` 으로 요구사항 · 상태 · 지난 결정을 가지고 Claude Code 를 엽니다.
- **PM View**: 열린 티켓 전체의 진행 · 일정 · 마감 위험 · 비용 · 주간 보고를 보여 줍니다.
- **PMJV 와 화이트보드**: 티켓 세션들 위에서 기록을 읽고, 대화하는 동안 화이트보드에 그립니다: 현행(As-is)과 변경 후(To-be) 프로세스 흐름(새로 생기는 단계, 어디서 멈추는지), 비교표, 차트.
- **음성 모드 (Mac 만)**: PMJV 얼굴이 화면 코너에, 쓰고 있는 다른 앱 위에 떠 있습니다. 말로 물으면 앱에 든 목소리로 답하고, 얼굴을 누르면 화이트보드가 펼쳐집니다. 말을 알아듣는 것과 목소리를 만드는 것 모두 이 Mac 안에서 합니다. 소리는 밖으로 나가지 않고, 질문 글만 Claude 로 갑니다. 「내 목소리만 듣기」로 목소리를 등록하면 주변의 다른 목소리는 질문으로 받지 않습니다. Windows 에서는 아직 쓸 수 없습니다.
- **내 Claude, 내 컴퓨터**: 앱과 엔진은 모델을 스스로 부르지 않습니다. 모델은 사용자가 연 Claude Code 세션에서만, 사용자의 Claude 구독으로 돕니다. 데이터는 로컬 폴더에 남습니다.
- **연결**: Git 저장소 · GitHub · Bitbucket Server(PR) · Jira · Confluence, DB · HTTP API 읽기 전용 수집을 카드로 붙입니다. 토큰은 OS 키체인에 넣습니다.
- **Salesforce (선택)**: org 카드를 넣으면 org 에서 받기 · Org Diff · 단계별 배포 · SOQL Collector 가 나타납니다.

**일의 흐름**: 시스템과 Claude 가 하는 일, 사람이 결정하는 자리를 Salesforce 팀 기준으로 그린 그림 두 장입니다. 누르면 크게 열립니다.

<a href="docs/img/process-pm.ko.png"><img src="docs/img/process-pm.ko.png" width="400" alt="PM 이 여러 요청을 관리하는 흐름"></a>
<a href="docs/img/process-ops.ko.png"><img src="docs/img/process-ops.ko.png" width="400" alt="운영에서 난 오류가 다시 요구사항이 되기까지"></a>

**설치**: [Releases](https://github.com/r8852ps8gr-star/jvis-releases/releases/latest) 에서 받습니다. Mac 과 Windows 파일이 같은 릴리스에 있습니다. Windows 파일은 음성 모드가 없어 훨씬 작습니다. Mac 은 zip 을 풀고 `JVIS.app` 을 응용 프로그램 폴더로 옮깁니다. Windows 는 `windows-setup.exe` 를 실행합니다(이 계정에만 설치). 「Windows 의 PC 보호」 창이 뜨면 「추가 정보」 › 「실행」을 누릅니다. 처음 열면 데이터 폴더를 묻고, 셋업 화면이 git · Claude Code · Claude 로그인을 확인합니다. 자세한 설치 안내는 내려받는 파일에 같이 들어 있습니다.

---

JVIS is a personal project by Kyungjun Seo. It is not made by or affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.

**License:** free for anyone to download and use. Redistribution and reverse engineering are not allowed. The full terms are in [LICENSE.md](LICENSE.md). Source is not public. What stays on your computer and what leaves it: [PRIVACY.md](PRIVACY.md).

누구나 무료로 받아 쓸 수 있습니다. 재배포와 역설계는 허락하지 않습니다. 전체 조건은 [LICENSE.md](LICENSE.md) 에 있습니다. 내 컴퓨터에 남는 것과 밖으로 나가는 것은 [PRIVACY.md](PRIVACY.md#한국어) 에 있습니다.
