# What Ohrae keeps, and what leaves your computer

[한국어](#한국어)

Ohrae runs on your computer. There is no Ohrae server and no Ohrae account. The app has no analytics, no usage statistics and no crash reporting.

## What stays on your computer

- **The work record.** Hooks in the Claude Code sessions you open from Ohrae write down what happened in each one: what you asked, the tools that ran, the files that changed, commits and deployments. All of it goes into your workspace folder as a SQLite file and Markdown files. Ohrae does not copy it anywhere else.
- **Tokens and passwords** for the things you connect. They go into the operating system's keychain (Keychain on macOS, Credential Manager on Windows), not into files.
- **Your voice (Mac).** Speech is turned into text on the device. Sound is not stored and is not sent.

## What the work record holds

- **From a session, what was done is written down, not what came back.** For each tool: its name and its target (a file path, a search term, the first 300 characters of a command). What the tool printed and the text written into files are not stored. Of a request only the first line is kept, of a commit the branch, id and title, of a deployment the result and its error lines.
- **Passwords and tokens with a recognizable shape are masked.** An access key, a login inside a web address or a `PASSWORD=…` in a command is written down as `***`. A password that is just a word cannot be recognized and stays in the text.
- **Claude Code keeps the whole conversation separately.** That record includes tool output. For an account you signed in to inside Ohrae, it is under `accounts` in the workspace folder. How long it is kept follows Claude Code's settings.
- **Collected rows.** When you run a database or HTTP query you set up, the rows that come back are stored. 30 days by default, up to 90 per query; the run history is kept 90 days.
- **Mail and Outlook calendar entries.** 90 days. What you tied to a project stays.
- **Everything else stays until you delete it.** Session records, project notes, files in project folders.
- **Ohrae does not encrypt these files.** It assumes disk encryption (FileVault, BitLocker) is on.
- **You choose where the folder is.** Inside a synced folder (OneDrive, iCloud), that service copies it.

## What leaves, and only this

| What | Where it goes | When |
|---|---|---|
| Your questions and the conversation. A picture of the window in front, only if you turned that on. The text and address of a site you put in with "Add to chat", and a picture of the screen if you drew on it, dragged an area, or picked a section that has no text or is mostly pictures | Anthropic, through the Claude Code you installed, on your own Claude account | When you ask |
| A look at the list of releases. Nothing about you or your computer is sent | GitHub | When you press "Check version" in settings, and when you download an update |
| Requests for the code libraries, styles and fonts an HTML file names | The public code libraries and Google Fonts on a fixed list; any other address only after you allow it for that page | When you open such an HTML file in the app |
| The ordinary browser requests of a site you open inside the app. Sign-ins there are erased when you quit the app | That site, and whatever that site loads | When you open a link |
| Whatever a connection needs | The services you connected yourself: git servers, Salesforce, Jira, Confluence, databases, mail, calendar, and any plugin or MCP server you added | When you use that connection |

The app and its engine never call a model on their own. Anything outside this table is a bug: please report it in [Issues](https://github.com/r8852ps8gr-star/jvis-releases/issues).

## How this is kept true

- Every build is scanned before it can become a release: for addresses of statistics and tracking services, for any outside address in our own code that is not on a short written list, and for compiled files nobody has inspected. A build that trips the scan stops.
- Libraries are read for telemetry before they go in. The runtime that hears where your sentence ends on the Mac is built from source because its published package reported device details to its maker.
- The app's own screens load only the app's own files. Scripts, fonts and pictures are shipped in the app, not fetched. An HTML file you open is kept apart from them, as in the table above.

## Checking your download

- **Mac:** the app is signed and notarized by Apple.
- **Windows:** the installer is not signed with a public certificate, so Windows shows a "Windows protected your PC" notice.
- **Both:** GitHub shows a SHA-256 value next to each file on the release page. Compare it with `shasum -a 256 <file>` (macOS) or `Get-FileHash <file>` (Windows PowerShell).

---

## 한국어

Ohrae 는 내 컴퓨터에서 돕니다. Ohrae 서버도 Ohrae 계정도 없습니다. 앱에는 통계 수집, 사용 기록 전송, 오류 보고가 없습니다.

### 내 컴퓨터에 남는 것

- **작업 기록.** Ohrae 에서 연 Claude Code 세션의 훅이 그 세션에서 있었던 일을 적습니다: 요청한 것, 돌린 도구, 바뀐 파일, 커밋, 배포. 전부 업무환경 폴더에 SQLite 파일과 Markdown 파일로 들어갑니다. Ohrae 는 다른 곳으로 복사하지 않습니다.
- **토큰과 비밀번호.** 연결한 곳의 것은 파일이 아니라 OS 키체인(macOS 키체인, Windows 자격 증명 관리자)에 넣습니다.
- **목소리 (Mac).** 받아쓰기는 기기 안에서 합니다. 소리는 저장하지도 보내지도 않습니다.

### 작업 기록에 들어가는 것

- **세션에서는 한 일만 적고, 돌아온 내용은 적지 않습니다.** 도구마다 이름과 대상(파일 경로, 찾은 말, 명령의 앞 300자)을 적습니다. 도구가 출력한 내용과 파일에 쓴 본문은 저장하지 않습니다. 요청은 첫 줄만, 커밋은 브랜치 · 번호 · 제목만, 배포는 결과와 오류 줄만 남깁니다.
- **꼴로 알아볼 수 있는 비밀번호와 토큰은 가립니다.** 접속 키, 주소 속 로그인, 명령 속 `PASSWORD=…` 같은 값은 `***` 로 적습니다. 그냥 낱말인 비밀번호는 알아볼 수 없어 그대로 남습니다.
- **대화 전체는 Claude Code 가 따로 남깁니다.** 도구 출력까지 든 기록이고, Ohrae 안에서 로그인한 계정이면 업무환경 폴더의 `accounts` 아래에 있습니다. 보관 기간은 Claude Code 설정을 따릅니다.
- **수집한 행.** 직접 만든 DB · HTTP 조회를 돌리면 돌아온 행을 저장합니다. 기본 30일, 조회마다 최대 90일까지이고, 실행 기록은 90일입니다.
- **메일과 Outlook 일정.** 90일. 프로젝트에 연결한 것은 남습니다.
- **그 밖은 직접 지울 때까지 남습니다.** 세션 기록, 프로젝트 메모, 프로젝트 폴더의 파일.
- **Ohrae 는 이 파일들을 암호화하지 않습니다.** 디스크 암호화(FileVault, BitLocker)를 켜 두는 것을 전제로 합니다.
- **폴더 위치는 직접 정합니다.** 동기화 폴더(OneDrive, iCloud) 안에 두면 그 서비스가 복사해 갑니다.

### 밖으로 나가는 것은 이것뿐입니다

| 무엇 | 어디로 | 언제 |
|---|---|---|
| 질문과 대화. 켜 두었을 때만 앞에 있는 창의 그림. 「채팅에 넣기」로 넣은 사이트의 글과 주소, 그리거나 끌어서 잡았거나, 고른 섹션에 글이 없거나 그림이 많으면 화면 그림 | Anthropic — 직접 설치한 Claude Code 가 내 Claude 계정으로 보냅니다 | 물을 때 |
| 릴리스 목록 조회. 나와 내 컴퓨터에 대한 것은 보내지 않습니다 | GitHub | 설정에서 「버전 확인」을 누를 때, 업데이트를 받을 때 |
| HTML 파일이 적어 둔 코드 라이브러리 · 스타일 · 글꼴을 받는 요청 | 정해 둔 목록의 공개 코드 라이브러리와 Google Fonts. 그 밖의 주소는 그 쪽에서 직접 허용했을 때만 | 그런 HTML 파일을 앱에서 열 때 |
| 링크를 눌러 앱 안에서 연 사이트에 가는 보통의 브라우저 요청. 거기서 한 로그인은 앱을 끄면 지워집니다 | 그 사이트와 그 사이트가 부르는 곳 | 링크를 열 때 |
| 그 연결에 필요한 것 | 직접 연결한 서비스: git 서버, Salesforce, Jira, Confluence, DB, 메일, 달력, 직접 넣은 플러그인과 MCP 서버 | 그 연결을 쓸 때 |

앱과 엔진은 스스로 모델을 부르지 않습니다. 이 표에 없는 통신이 보이면 버그입니다. [Issues](https://github.com/r8852ps8gr-star/jvis-releases/issues) 에 알려 주세요.

### 어떻게 지키나

- 빌드할 때마다 검사합니다: 통계 · 추적 서비스의 주소, 우리 코드에 든 주소 중 적어 둔 목록에 없는 것, 들여다보지 않은 기계어 파일. 걸리면 그 빌드는 릴리스가 되지 못합니다.
- 라이브러리는 넣기 전에 밖으로 보내는 코드가 있는지 읽습니다. Mac 에서 말이 끝났는지 가리는 런타임은 소스에서 직접 빌드합니다. 공개 패키지가 기기 정보를 만든 회사로 보내고 있었기 때문입니다.
- 앱의 화면은 앱에 든 파일만 불러옵니다. 스크립트 · 글꼴 · 그림은 앱에 넣어 두고, 밖에서 받아 오지 않습니다. 직접 연 HTML 파일은 위 표처럼 따로 떼어 놓고 엽니다.

### 받은 파일 확인

- **Mac:** Apple 의 서명과 공증을 받았습니다.
- **Windows:** 공인 인증서로 서명하지 않아 「Windows 의 PC 보호」 안내가 뜹니다.
- **공통:** GitHub 릴리스 쪽에 파일마다 SHA-256 값이 보입니다. `shasum -a 256 <파일>`(macOS)이나 `Get-FileHash <파일>`(Windows PowerShell)의 결과와 맞춰 봅니다.