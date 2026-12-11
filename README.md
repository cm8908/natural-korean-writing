# natural-korean-writing

한국어 글을 쓰거나 고칠 때 적용하는 글쓰기 규칙 스킬이다.

규칙은 `skills/natural-korean-writing/SKILL.md`에 있다. 낱말, 구와 조사, 문장, 문장부호, 고칠 때의 다섯 절로 구성되어 있다.

## 설치

Claude Code에서 아래 두 명령을 실행한다.

```
/plugin marketplace add cm8908/natural-korean-writing
/plugin install natural-korean-writing@natural-korean-writing
```

## 출력 스타일로 쓰기

플러그인에는 같은 규칙을 담은 출력 스타일 `output-styles/natural-korean-writing.md`가 들어 있다.
스킬은 Claude가 필요하다고 판단할 때만 불러오지만, 출력 스타일은 시스템 프롬프트에 들어가므로 모든 답변에 규칙이 적용된다.

플러그인을 설치한 뒤 `/config`의 Output style에서 `natural-korean-writing`을 고른다.
이 출력 스타일은 `keep-coding-instructions: true`로 Claude Code의 코딩 지침을 유지한다.

출력 스타일의 본문은 `SKILL.md`의 본문과 같다. 규칙을 고칠 때는 두 파일을 함께 고친다.

## 출처

이 스킬은 아래 세 지침의 패턴을 비교한 뒤, 서로 충돌하는 항목을 하나로 정해 합친 목록이다.

- [daleseo/korean-skills](https://github.com/daleseo/korean-skills)의 humanizer
- [HarryJhin/korean-writing](https://github.com/HarryJhin/korean-writing)의 writing-korean
- [snflkd/fluent-korean](https://github.com/snflkd/fluent-korean)
