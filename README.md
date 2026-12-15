# explain-diff-html-ko

코드 변경(diff, 커밋, 브랜치, PR, 티켓 구현)을 한국어 단일 HTML 문서로 설명하게 하는 에이전트 스킬(`SKILL.md`)이다.
Claude Code, OpenAI Codex, Gemini CLI, Google Antigravity, GitHub Copilot에 설치할 수 있다.
문서는 배경, 핵심 아이디어, 코드 따라가기 세 절과 관련 단계 뒤에 놓는 퀴즈로 이루어지고, 소스 참조는 커밋 sha에 고정한 GitHub 링크로 건다.
배경은 목표, 문제 상황, 요구 사항의 순서로 이야기하고, 코드는 단계마다 입력·처리·출력과 예시를 설명한 뒤 접어서 보여 준다.

![코드 설명 아래에 붙는 보조 슬라이드 예시](docs/preview.png)

영어 스킬 `explain-diff-html`을 한국어 독자에게 맞게 고쳤다. 용어 통일, 문장 밀도, 번역투 점검 규칙이 추가되었고,
이 규칙을 렌더링 단계에서 점검하는 `render.py`가 들어 있다. 전/후 비교, 순서도, 구조도, 보조 슬라이드, 코드 바로 아래에 놓는 논리 회로도 그림 틀과 아이콘도 제공한다.
아이콘과 슬라이드 모양은 렌더러에 들어 있어 에이전트는 짧은 표시만 쓴다.
출처는 [NOTICE.md](NOTICE.md)에 적었다.

## 필요한 것

| 도구 | 언제 |
|---|---|
| 위 에이전트 중 하나 | 항상 |
| `git` | 항상 |
| Python 3.8 이상(표준 라이브러리만 사용) | 항상 |
| `gh`(GitHub CLI) | PR을 설명할 때만 |
| Chrome 또는 Edge | 만든 문서를 스크린샷으로 점검할 때만. 없어도 된다 |

Windows에서는 Git Bash가 필요하다. `python --version`으로 Python이 실행되는지 먼저 확인한다. macOS나 Linux에서 `python3`만 있으면 아래 명령의 `python`을 `python3`로 바꿔 쓴다.

## 설치

쓰는 도구의 절만 따르면 된다.

- [Claude Code](#claude-code)
- [Codex, GitHub Copilot, Gemini CLI](#codex-github-copilot-gemini-cli)
- [Antigravity](#antigravity)

## Claude Code

아래 두 방법 중 **하나만** 쓴다. 둘 다 설치하면 같은 스킬이 두 번 나타난다.

### 방법 1: 플러그인

Claude Code 안에서 입력한다.

```text
/plugin marketplace add jun-1993-p/explain-diff-html-ko
/plugin install explain-diff-html-ko@jun-1993-p
```

Claude Code 2.1.275 이상에서는 한 줄로도 된다.

```text
/plugin install explain-diff-html-ko --marketplace jun-1993-p/explain-diff-html-ko
```

호출 이름은 `/explain-diff-html-ko:explain-diff-html-ko`다. 목록에 보이지 않으면 `/reload-plugins`를 입력한다.

업데이트와 제거는 터미널에서 한다.

```bash
# 업데이트. 적용하려면 Claude Code를 다시 시작하거나 /reload-plugins를 입력한다
claude plugin marketplace update jun-1993-p
claude plugin update explain-diff-html-ko@jun-1993-p

# 제거
claude plugin uninstall explain-diff-html-ko@jun-1993-p
claude plugin marketplace remove jun-1993-p
```

### 방법 2: git clone

스킬을 직접 고쳐 쓰거나, 짧은 이름 `/explain-diff-html-ko`로 호출하고 싶을 때 쓴다.

```bash
# macOS, Linux, Git Bash: 개인 스킬(모든 프로젝트에서 사용)
git clone https://github.com/jun-1993-p/explain-diff-html-ko ~/.claude/skills/explain-diff-html-ko
```

```powershell
# Windows PowerShell
git clone https://github.com/jun-1993-p/explain-diff-html-ko "$HOME\.claude\skills\explain-diff-html-ko"
```

한 프로젝트에서만 쓰려면 그 프로젝트의 `.claude/skills/explain-diff-html-ko`에 clone한다.
이 폴더를 프로젝트 저장소에 함께 커밋하려면 안의 `.git` 폴더를 먼저 지운다.

- 확인: `/` 목록에 `explain-diff-html-ko`가 보인다. 없으면 `/reload-skills`를 입력한다.
- 업데이트: `git -C ~/.claude/skills/explain-diff-html-ko pull`. PowerShell에서는 `git -C "$HOME\.claude\skills\explain-diff-html-ko" pull`
- 제거: 폴더를 지운다.

## Codex, GitHub Copilot, Gemini CLI

세 도구는 모두 `~/.agents/skills`의 스킬을 읽는다. 한 번 clone하면 함께 쓸 수 있다.

```bash
# macOS, Linux, Git Bash
git clone https://github.com/jun-1993-p/explain-diff-html-ko ~/.agents/skills/explain-diff-html-ko
```

```powershell
# Windows PowerShell
git clone https://github.com/jun-1993-p/explain-diff-html-ko "$HOME\.agents\skills\explain-diff-html-ko"
```

한 프로젝트에서만 쓰려면 그 프로젝트의 `.agents/skills/explain-diff-html-ko`에 clone한다.

| 도구 | 확인 | 호출 |
|---|---|---|
| Codex | `/skills` | `$explain-diff-html-ko`를 적고 요청 |
| Gemini CLI | `/skills list` | 말로 요청. 스킬 사용 동의를 묻는다 |
| GitHub Copilot | 설명을 요청해 본다 | 말로 요청 |

Gemini CLI는 clone 대신 자체 명령으로도 설치할 수 있다. 둘 중 하나만 쓴다.

```bash
gemini skills install https://github.com/jun-1993-p/explain-diff-html-ko.git
```

무료 등급과 Google One 사용자의 Gemini CLI는 2026년 6월 18일부터 Antigravity CLI로 바뀌었다. 해당하면 아래 절을 따른다.

업데이트는 `git -C ~/.agents/skills/explain-diff-html-ko pull`, 제거는 폴더 삭제다.

## Antigravity

```bash
git clone https://github.com/jun-1993-p/explain-diff-html-ko ~/.gemini/config/skills/explain-diff-html-ko
```

PowerShell에서는 경로를 `"$HOME\.gemini\config\skills\explain-diff-html-ko"`로 쓴다. `/skills reload` 뒤 `/explain-diff-html-ko`로 호출한다.

## ChatGPT 웹, Gemini 앱

설치 방법을 안내하지 않는다. 이 스킬은 내 컴퓨터의 Git 저장소를 읽고 `render.py`를 실행해야 한다.

## 렌더러 확인

저장소를 clone한 폴더에서 예시 명세를 렌더링하면 Python과 렌더러가 동작하는지 알 수 있다.

```bash
PYTHONUTF8=1 python render.py examples/sample-spec.json -o ~/code-explanations/sample.html
```

PowerShell에서는 `$env:PYTHONUTF8=1; python render.py examples/sample-spec.json -o "$HOME\code-explanations\sample.html"`을 쓴다.
만든 `sample.html`을 브라우저로 열면 그림 틀과 퀴즈를 볼 수 있다.

## 사용

설명할 Git 저장소에서 에이전트를 열고 요청한다.

- "이 커밋 설명 문서 만들어줘"
- "PR 123 설명 HTML"
- "티켓 12 설명해줘"

Claude Code에서는 sonnet 서브에이전트에서 실행되어 이전 대화를 보지 못한다. 다른 도구에서는 쓰던 대화와 모델로 실행된다. 어느 쪽이든 커밋 sha나 PR 번호처럼 대상을 분명히 적어 요청한다.

결과는 `~/code-explanations/YYYY-MM-DD-<키>-explanation.html`에 저장된다(저장소 밖).

## 알아 둘 것

- 문서 품질은 실행하는 모델에 따라 다르다. 작성 규칙은 Claude에서 다듬었다.
- 에이전트의 샌드박스가 저장소 밖 쓰기나 네트워크를 막으면 승인을 묻거나, 학습 링크가 검색 링크로 바뀔 수 있다.
- 만든 HTML은 코드 강조를 위해 cdnjs의 highlight.js를 불러온다. 오프라인이면 강조만 빠지고 나머지는 동작한다.
- 설명 문서에는 설명한 저장소의 코드가 들어간다. 비공개 코드의 문서는 공유할 때 주의한다.
- 배경의 학습 링크는 `curl`로 열리는지만 확인한다. 페이지 내용까지 확인하지는 않는다.
- 소스 링크는 원격 저장소가 `github.com`일 때만 건다.

## 구성

| 파일 | 역할 |
|---|---|
| `SKILL.md` | 스킬 본문: 작업 순서, 문체 규칙, 그림과 소스 링크 규칙 |
| `render.py` | JSON 명세를 HTML로 바꾸고 한국어 점검 경고를 낸다 |
| `examples/sample-spec.json` | 가상의 예시 명세. 그림 틀의 마크업이 들어 있다 |
| `.claude-plugin/` | 플러그인 설치용 선언 파일 |
| `docs/preview.png` | 이 문서의 미리보기 그림 |
| `CHANGELOG.md` | 바뀐 내용 |
| `NOTICE.md` | 원 출처와 변경 내용 |

`render.py`를 직접 쓸 때는 `python render.py --help`로 명세(JSON) 형식을 볼 수 있다.

## 라이선스

[MIT](LICENSE). 원 출처의 라이선스 사정은 [NOTICE.md](NOTICE.md)를 본다.
