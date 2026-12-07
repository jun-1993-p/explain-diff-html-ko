# 출처와 변경 내용

이 스킬은 아래 자료를 바탕으로 한 2차 저작물이다.

## Geoffrey Litt, explain-diff gist

- 주소: https://gist.github.com/geoffreylitt/a29df1b5f9865506e8952488eac3d524
- 가져온 것: 네 절 구조(배경, 핵심 아이디어, 코드 따라가기, 퀴즈), 퀴즈 다섯 문항·중간 난이도, 단일 HTML 출력, 다이어그램 지침의 요지. `SKILL.md`의 해당 부분은 이 gist의 지침을 한국어로 옮기고 고친 것이다.
- 라이선스: 게시된 라이선스 없음(2026-12-03 확인). 저작권은 원저작자에게 있으며, 이 저장소의 MIT 라이선스는 원저작자의 표현에 권리를 부여하지 않는다.
- gist 댓글에서 나온 개선(정답이 늘 가장 긴 선택지, 선택지 순서 고정 문제)은 `render.py`가 선택지 길이 검사와 무작위 순서로 다룬다. 코드는 새로 썼다.

## explain-diff-html (영어 스킬)

- 위의 gist를 확장한 스킬이다. 소스 참조를 커밋에 고정해 링크하는 규칙과 출처 줄에서 아이디어를 가져왔다. `render.py`의 코드와 CSS는 새로 썼고 이 스킬의 파일을 복사하지 않았다.

## Cat Hicks, learning-opportunities

- 주소: https://github.com/DrCatHicks/learning-opportunities
- 라이선스: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)
- 가져온 것: 퀴즈 문항 설계의 일부(문항 유형, 난이도는 선택지가 아니라 질문에 둔다는 규칙).
- 변경: 한국어로 옮기고 이 스킬의 규칙에 맞게 고쳤다.

## 이 저장소가 더한 것

한국어 용어 통일 규칙, 문장 밀도 규칙(100자, 괄호 2개), 번역투 동사 표, 해라체 통일, 한국어 점검(`render.py`의 `lint`), 한국어 UI 문구, 그림 틀(전/후 비교, 순서도, 구조도, 보조 슬라이드)과 순서도 좌표 검사, 직접 그린 아이콘.

## 외부 자원

만든 HTML은 cdnjs에서 [highlight.js](https://highlightjs.org/)(BSD-3-Clause)를 불러온다. 이 저장소에는 포함되어 있지 않다.
