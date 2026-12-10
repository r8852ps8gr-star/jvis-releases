# What JVIS keeps, and what leaves your computer

[한국어](#한국어)

JVIS runs on your computer. There is no JVIS server and no JVIS account. The app has no analytics, no usage statistics and no crash reporting.

## What stays on your computer

- **The work record.** Hooks in the Claude Code sessions you open from JVIS write down what happened in each one: what you asked, the tools that ran, the files that changed, commits and deployments. All of it goes into your workspace folder as a SQLite file and Markdown files. Nothing copies it anywhere else.
- **Tokens and passwords** for the things you connect. They go into the operating system's keychain (Keychain on macOS, Credential Manager on Windows), not into files.
- **Your voice (Mac).** Speech is turned into text on the device, the answering voice is a model shipped inside the app, and the "only my voice" check runs on the device. Sound is not stored and is not sent.

## What leaves, and only this

| What | Where it goes | When |
|---|---|---|
| Your questions and the conversation. A picture of the window in front, only if you turned that on | Anthropic, through the Claude Code you installed, on your own Claude account | When you ask |
| A look at the list of releases. Nothing about you or your computer is sent | GitHub | When you press "Check version" in settings, and when you download an update |
| Whatever a connection needs | The services you connected yourself: git servers, Salesforce, Jira, Confluence, databases, mail, calendar, and any plugin or MCP server you added | When you use that connection |

The app and its engine never call a model on their own. Anything outside this table is a bug: please report it in [Issues](https://github.com/r8852ps8gr-star/jvis-releases/issues).

## How this is kept true

- Every build is scanned before it can become a release: for addresses of statistics and tracking services, for any outside address in our own code that is not on a short written list, and for compiled files nobody has inspected. A build that trips the scan stops.
- Libraries are read for telemetry before they go in. The runtime that plays the Mac voice is built from source because its published package reported device details to its maker.
- Screens inside the app can load only the app's own files. Scripts, fonts and pictures are shipped in the app, not fetched.

## Checking your download

- **Mac:** the app is signed and notarized by Apple.
- **Windows:** the installer is not signed with a public certificate, so Windows shows a "Windows protected your PC" notice.
- **Both:** GitHub shows a SHA-256 value next to each file on the release page. Compare it with `shasum -a 256 <file>` (macOS) or `Get-FileHash <file>` (Windows PowerShell).

---

## 한국어

JVIS 는 내 컴퓨터에서 돕니다. JVIS 서버도 JVIS 계정도 없습니다. 앱에는 통계 수집, 사용 기록 전송, 오류 보고가 없습니다.

### 내 컴퓨터에 남는 것

- **작업 기록.** JVIS 에서 연 Claude Code 세션의 훅이 그 세션에서 있었던 일을 적습니다: 요청한 것, 돌린 도구, 바뀐 파일, 커밋, 배포. 전부 업무환경 폴더에 SQLite 파일과 Markdown 파일로 들어갑니다. 다른 곳으로 복사하지 않습니다.
- **토큰과 비밀번호.** 연결한 곳의 것은 파일이 아니라 OS 키체인(macOS 키체인, Windows 자격 증명 관리자)에 넣습니다.
- **목소리 (Mac).** 받아쓰기는 기기 안에서 하고, 답하는 목소리는 앱에 든 모델이며, 「내 목소리만 듣기」 확인도 기기 안에서 합니다. 소리는 저장하지도 보내지도 않습니다.

### 밖으로 나가는 것은 이것뿐입니다

| 무엇 | 어디로 | 언제 |
|---|---|---|
| 질문과 대화. 켜 두었을 때만 앞에 있는 창의 그림 | Anthropic — 직접 설치한 Claude Code 가 내 Claude 계정으로 보냅니다 | 물을 때 |
| 릴리스 목록 조회. 나와 내 컴퓨터에 대한 것은 보내지 않습니다 | GitHub | 설정에서 「버전 확인」을 누를 때, 업데이트를 받을 때 |
| 그 연결에 필요한 것 | 직접 연결한 서비스: git 서버, Salesforce, Jira, Confluence, DB, 메일, 달력, 직접 넣은 플러그인과 MCP 서버 | 그 연결을 쓸 때 |

앱과 엔진은 스스로 모델을 부르지 않습니다. 이 표에 없는 통신이 보이면 버그입니다. [Issues](https://github.com/r8852ps8gr-star/jvis-releases/issues) 에 알려 주세요.

### 어떻게 지키나

- 빌드할 때마다 검사합니다: 통계 · 추적 서비스의 주소, 우리 코드에 든 주소 중 적어 둔 목록에 없는 것, 들여다보지 않은 기계어 파일. 걸리면 그 빌드는 릴리스가 되지 못합니다.
- 라이브러리는 넣기 전에 밖으로 보내는 코드가 있는지 읽습니다. Mac 의 목소리를 돌리는 런타임은 소스에서 직접 빌드합니다. 공개 패키지가 기기 정보를 만든 회사로 보내고 있었기 때문입니다.
- 앱 안의 화면은 앱에 든 파일만 불러옵니다. 스크립트 · 글꼴 · 그림은 앱에 넣어 두고, 밖에서 받아 오지 않습니다.

### 받은 파일 확인

- **Mac:** Apple 의 서명과 공증을 받았습니다.
- **Windows:** 공인 인증서로 서명하지 않아 「Windows 의 PC 보호」 안내가 뜹니다.
- **공통:** GitHub 릴리스 쪽에 파일마다 SHA-256 값이 보입니다. `shasum -a 256 <파일>`(macOS)이나 `Get-FileHash <파일>`(Windows PowerShell)의 결과와 맞춰 봅니다.
