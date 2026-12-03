# explain-diff-html-ko

코드 변경(diff, 커밋, 브랜치, PR, 티켓 구현)을 한국어 단일 HTML 문서로 설명하게 하는 Claude Code 스킬이다.
문서는 배경, 핵심 아이디어, 코드 따라가기, 퀴즈 네 절로 이루어지고, 소스 참조는 커밋 sha에 고정한 GitHub 링크로 건다.

영어 스킬 `explain-diff-html`을 한국어 독자에게 맞게 고쳤다. 용어 통일, 문장 밀도, 번역투 점검 규칙이 추가되었고,
이 규칙을 렌더링 단계에서 점검하는 `render.py`가 들어 있다. 출처는 [NOTICE.md](NOTICE.md)에 적었다.

## 설치

Claude Code의 스킬 폴더에 이 저장소를 폴더째 둔다.

```bash
# 개인 스킬(모든 프로젝트에서 사용)
git clone https://github.com/jun-1993-p/explain-diff-html-ko ~/.claude/skills/explain-diff-html-ko

# 또는 한 프로젝트에서만 사용
git clone https://github.com/jun-1993-p/explain-diff-html-ko .claude/skills/explain-diff-html-ko
```

## 사용

Claude Code에서 "이 커밋 설명 문서 만들어줘", "PR 123 설명 HTML", "티켓 12 설명해줘"처럼 요청한다.
결과는 `~/code-explanations/YYYY-MM-DD-<키>-explanation.html`에 저장된다(저장소 밖).

## 필요한 것

- `git`
- Python 3.8 이상(표준 라이브러리만 사용)
- PR을 설명할 때만 `gh`(GitHub CLI)
- 만든 HTML을 볼 때 코드 강조를 위해 cdnjs의 highlight.js를 불러온다. 오프라인이면 강조만 빠지고 나머지는 동작한다.

## 구성

| 파일 | 역할 |
|---|---|
| `SKILL.md` | 스킬 본문: 작업 순서, 문체 규칙, 소스 링크 규칙 |
| `render.py` | JSON 명세를 HTML로 바꾸고 한국어 점검 경고를 낸다 |
| `NOTICE.md` | 원 출처와 변경 내용 |

`render.py`를 직접 쓸 때는 `python render.py --help`로 명세(JSON) 형식을 볼 수 있다.

## 라이선스

[MIT](LICENSE). 원 출처의 라이선스 사정은 [NOTICE.md](NOTICE.md)를 본다.
