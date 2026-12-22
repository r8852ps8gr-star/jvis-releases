# Ohrae — a desktop workspace for Claude Code

**Ohrae records what you do in Claude Code (what, why and how) project by project, on its own.** Each ticket gets its own Claude Code session, branch and worktree, so the work stays separate. Ohrae also turns that record into views you can manage from: status, schedule, risks and a weekly report.

Free to download and use. For people who already use Claude Code. Mac (Apple Silicon) and Windows 10 / 11 (x64, preview). English and 한국어.

**[⬇ Download the latest release](https://github.com/r8852ps8gr-star/jvis-releases/releases/latest)** (Mac) · [Windows](#install) · [한국어](#한국어)

<sub>Ohrae was called JVIS until December 2026, and its assistant RaeOh was PMJV. It is the same app: projects, settings and connections stay as they are. This repository keeps its old name, so links keep working.</sub>

![Asking RaeOh in the middle, the as-is / to-be process it drew on the whiteboard on the right](docs/img/raeoh-whiteboard.jpeg)

<sub>Ask RaeOh (middle). It reads the ticket's records and draws the as-is and to-be process on the whiteboard (right): what is new and where each path stops.</sub>


## What it does

- **A person always gives the final approval.** Claude does the work, but every step that matters (a design choice, a test sign-off, a deploy) waits for you to approve it.
- **Records without asking.** Claude Code hooks save each request, tool call, changed file, commit and deploy under the project (ticket) they belong to. The next session starts from that record, not from scratch.
- **One session per ticket.** `ohrae open <ticket>` starts Claude Code with the ticket's requirement, state and past decisions, on its own branch and worktree.
- **PM View.** Progress, schedule, due risks, cost and a weekly report for every open ticket, built from the record.
- **RaeOh and the whiteboard.** A Claude session above the ticket sessions. It reads every ticket's record and draws on a whiteboard while you talk: as-is and to-be process flows (what is new, where each path stops), comparisons and charts. It does not edit code itself.
- **Voice mode (Mac only).** RaeOh sits in the menu bar while you work in any other app. Ask out loud and the answer comes down from the icon in writing. Speech is turned into text on your Mac: no sound leaves it, only the text of your question goes to Claude. Not available on Windows.
- **Your Claude, your machine.** The app and engine never call a model on their own. Models run only in the Claude Code sessions you open, on your own Claude subscription. Data stays in a local folder (SQLite plus Markdown per project).
- **Connect.** Git repositories, GitHub and Bitbucket Server (PRs), Jira and Confluence, and read-only collection from databases and HTTP APIs, each as a card. Tokens go into the OS keychain.
- **Salesforce (optional).** Add a Salesforce org card and you get org retrieve, Org Diff (your commit compared with each org), staged deploys and a SOQL Collector. Without a card these screens stay hidden.
- **`ohrae` CLI.** `ohrae ls`, `ohrae state`, `ohrae week` and more, from the terminal or from inside a session.

<sub>Every screenshot comes from a demo workspace with a made-up company and tickets.</sub>

![PM View with demo tickets](docs/img/pm-view.jpeg)

![A project chat in the middle and the ticket's requirement, state, code and schedule on the right](docs/img/session.jpeg)

<sub>Chat in a project (ticket). Claude asks, builds and tests in the ticket's own session, and you approve each step. The panel on the right fills from the record.</sub>

![Schedule view](docs/img/schedule.jpeg)

![Org Diff: your commit compared with each Salesforce org](docs/img/org-diff.jpeg)

## How the work flows

Two maps of what the system and Claude do and where a person decides, drawn for a Salesforce team. Click one to open it at full size.

<a href="docs/img/process-pm.en.png"><img src="docs/img/process-pm.en.png" width="400" alt="How a PM manages many requests: intake and assignment in order, then monitoring, coordination, reporting and environment upkeep in parallel"></a>
<a href="docs/img/process-ops.en.png"><img src="docs/img/process-ops.en.png" width="400" alt="From a production error back to a requirement: collect, detect, root cause, requirement handoff, prevention, and where each record is kept"></a>

<sub>Left: how a PM handles many requests at once. Right: how an error in production comes back as the next requirement, and where each record is kept.</sub>

## Install

| | Mac | Windows (preview) |
|---|---|---|
| OS | Apple Silicon (M1 or later), macOS 13+ | Windows 10 / 11, 64-bit (x64) |
| Download | [Latest release](https://github.com/r8852ps8gr-star/jvis-releases/releases/latest): `Ohrae-…-mac-electron.zip` | [2.0.261221-1637](https://github.com/r8852ps8gr-star/jvis-releases/releases/tag/v2.0.261221-1637): `Ohrae-v2-…-windows-setup.exe` |
| You need | git, [Claude Code](https://docs.anthropic.com/en/docs/claude-code), a Claude subscription | the same, with Git for Windows |

**The newest release is for Mac only.** On Windows, get the previous release from the link above. The next Windows version comes in a later release.

1. **Mac**: unzip the file and move the app in it to Applications, then open it. The app is notarized by Apple. In the first release under the new name the app in the zip is still called `JVIS.app`; it renames itself to `Ohrae.app` the first time you open it.
2. **Windows**: run the setup file. It installs for your account only. If 「Windows protected your PC」 appears, choose More info › Run anyway (the installer is not signed by a public authority).
3. The first time, the app asks for a data folder. Then its Setup screen checks git, Claude Code and your Claude sign-in.

To update: ⚙ › Ohrae settings › App version › Check. If you already use JVIS, press Update there: it becomes Ohrae and keeps your data.

The full install guide comes with each download.

---

## 한국어

**Ohrae 는 Claude Code 로 일하면 무엇을 왜 어떻게 했는지가 프로젝트(티켓)별로 저절로 남는 데스크톱 앱입니다.** 티켓마다 Claude Code 세션 · 브랜치 · 작업 폴더가 따로 열려서 일이 섞이지 않습니다. 쌓인 기록으로 진행 · 일정 · 위험 · 주간 보고 화면을 만듭니다.

2026년 12월에 앱 이름이 JVIS 에서 Ohrae 로, 비서 이름이 PMJV 에서 RaeOh 로 바뀌었습니다. 같은 앱이고 프로젝트 · 설정 · 연결은 그대로입니다. 이 저장소 이름은 링크가 끊기지 않게 그대로 둡니다.

Claude Code 를 이미 쓰는 사람을 위한 앱입니다. Mac (Apple Silicon) · Windows 10 / 11 (x64, 미리 보기판). 화면은 영어 · 한국어.

- **항상 사람이 최종 승인을 합니다**: 일은 Claude 가 하지만 중요한 단계(설계 선택 · 테스트 통과 · 배포)는 사람이 승인해야 넘어갑니다.
- **묻지 않고 기록**: 훅이 요청 · 도구 · 바뀐 파일 · 커밋 · 배포를 프로젝트별로 저장합니다. 다음 세션은 그 기록에서 시작합니다.
- **티켓마다 세션 하나**: `ohrae open <티켓>` 으로 요구사항 · 상태 · 지난 결정을 가지고 Claude Code 를 엽니다.
- **PM View**: 열린 티켓 전체의 진행 · 일정 · 마감 위험 · 비용 · 주간 보고를 보여 줍니다.
- **RaeOh 와 화이트보드**: 티켓 세션들 위에서 기록을 읽고, 대화하는 동안 화이트보드에 그립니다: 현행(As-is)과 변경 후(To-be) 프로세스 흐름(새로 생기는 단계, 어디서 멈추는지), 비교표, 차트.
- **음성 모드 (Mac 만)**: 다른 앱을 쓰는 동안 RaeOh 가 메뉴 막대에 있습니다. 말로 물으면 답이 아이콘 아래로 내려와 글로 보입니다. 말을 글로 바꾸는 일은 이 Mac 안에서 합니다. 소리는 밖으로 나가지 않고, 질문 글만 Claude 로 갑니다. Windows 에서는 쓸 수 없습니다.
- **내 Claude, 내 컴퓨터**: 앱과 엔진은 모델을 스스로 부르지 않습니다. 모델은 사용자가 연 Claude Code 세션에서만, 사용자의 Claude 구독으로 돕니다. 데이터는 로컬 폴더에 남습니다.
- **연결**: Git 저장소 · GitHub · Bitbucket Server(PR) · Jira · Confluence, DB · HTTP API 읽기 전용 수집을 카드로 붙입니다. 토큰은 OS 키체인에 넣습니다.
- **Salesforce (선택)**: org 카드를 넣으면 org 에서 받기 · Org Diff · 단계별 배포 · SOQL Collector 가 나타납니다.

**일의 흐름**: 시스템과 Claude 가 하는 일, 사람이 결정하는 자리를 Salesforce 팀 기준으로 그린 그림 두 장입니다. 누르면 크게 열립니다.

<a href="docs/img/process-pm.ko.png"><img src="docs/img/process-pm.ko.png" width="400" alt="PM 이 여러 요청을 관리하는 흐름"></a>
<a href="docs/img/process-ops.ko.png"><img src="docs/img/process-ops.ko.png" width="400" alt="운영에서 난 오류가 다시 요구사항이 되기까지"></a>

**설치**

- **가장 새 릴리스는 Mac 만 있습니다.** Windows 는 [이전 릴리스 2.0.261221-1637](https://github.com/r8852ps8gr-star/jvis-releases/releases/tag/v2.0.261221-1637) 에서 받습니다. 다음 Windows 판은 뒤의 릴리스에 나옵니다.
- **Mac**: [최신 릴리스](https://github.com/r8852ps8gr-star/jvis-releases/releases/latest) 에서 `Ohrae-…-mac-electron.zip` 을 받아 풀고, 안의 앱을 응용 프로그램 폴더로 옮겨 엽니다. 새 이름으로 나온 첫 릴리스는 zip 안의 앱 이름이 아직 `JVIS.app` 입니다. 처음 열면 스스로 `Ohrae.app` 으로 바뀝니다.
- **Windows**: [2.0.261221-1637](https://github.com/r8852ps8gr-star/jvis-releases/releases/tag/v2.0.261221-1637) 에서 `Ohrae-v2-…-windows-setup.exe` 를 받아 실행합니다(이 계정에만 설치). 「Windows 의 PC 보호」 창이 뜨면 「추가 정보」 › 「실행」을 누릅니다.
- 처음 열면 데이터 폴더를 묻고, 셋업 화면이 git · Claude Code · Claude 로그인을 확인합니다. 자세한 설치 안내는 내려받는 파일에 같이 들어 있습니다.
- **업데이트**: ⚙ › Ohrae 설정 › 앱 버전 › 버전 확인. JVIS 를 쓰고 있었다면 거기서 「업데이트」 를 누르면 Ohrae 로 바뀌고 데이터는 그대로입니다.

---

Ohrae is a personal project by Kyungjun Seo. It is not made by or affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.

**License:** free for anyone to download and use. Redistribution and reverse engineering are not allowed. The full terms are in [LICENSE.md](LICENSE.md). Source is not public. What stays on your computer and what leaves it: [PRIVACY.md](PRIVACY.md).

누구나 무료로 받아 쓸 수 있습니다. 재배포와 역설계는 허락하지 않습니다. 전체 조건은 [LICENSE.md](LICENSE.md) 에 있습니다. 내 컴퓨터에 남는 것과 밖으로 나가는 것은 [PRIVACY.md](PRIVACY.md#한국어) 에 있습니다.
