# Humanizer 한국어판

원문의 사실과 글쓴이의 말투를 살리면서 번역투, 과장, 뻔한 도입과 결말, 반복되는 문장 구조를 다듬는 에이전트 스킬입니다. [원본 Humanizer](https://github.com/blader/humanizer)의 교정 절차를 바탕으로 [26가지 패턴에 한국어 예시](references/patterns.md)를 붙였습니다.

**수정 전**

> 가장 먼저 짚고 넘어갈 부분이 있습니다. 1월 12일부터 도서관은 화요일에도 오후 8시까지 문을 엽니다. 이는 이용자 편의를 높이는 중요한 전환점입니다.

**수정 후**

> 1월 12일부터 도서관은 화요일에도 오후 8시까지 문을 엽니다.

## 설치

Node.js가 설치되어 있으면 사용하는 에이전트에 맞춰 아래 명령을 실행하세요. 현재 프로젝트에서만 쓰려면 `--global`을 빼세요. [Skills CLI](https://github.com/vercel-labs/skills)

**Codex**

```sh
npx skills add rkttu/humanizer-ko --global --agent codex --skill humanizer-ko
```

**Claude Code**

```sh
npx skills add rkttu/humanizer-ko --global --agent claude-code --skill humanizer-ko
```

다른 에이전트에 직접 설치하려면 그 에이전트의 스킬 디렉터리 안에 `humanizer-ko` 폴더를 만들고 [`SKILL.md`](SKILL.md), [`references/`](references/patterns.md), [`LICENSE`](LICENSE)를 같은 구조로 복사하세요.

## 사용

Codex에서는 `$humanizer-ko`, Claude Code에서는 `/humanizer-ko`를 입력한 뒤 고칠 글을 붙여 넣으세요. 평소처럼 한국어로 요청해도 됩니다.

```text
아래 공지문에서 번역투와 과장을 줄여 줘. 날짜와 조건은 유지해 줘.

[공지문 붙여 넣기]
```

- 글을 붙여 넣으면 첫 교정본, 남은 문제에 대한 짧은 검토, 최종본을 보여 줍니다. 최종본만 필요하면 그렇게 요청하세요.
- `docs/공지.md를 다듬어 줘`처럼 파일을 지정하면 본문에 최종본을 반영합니다. 코드, 링크 대상, 인용문과 수치는 유지합니다.
- 평소 말투를 살리고 싶으면 본인이 쓴 글을 두세 문단 정도 덧붙이고 문체 샘플이라고 알려 주세요.

## 출처와 라이선스

Siqi Chen의 `blader/humanizer` 4.0.0을 바탕으로 만들었습니다. 원본의 MIT 라이선스와 저작권 고지를 포함합니다. [기준 커밋](https://github.com/blader/humanizer/tree/a32f24407364c74c812b43c15926d638bee1e072) · [LICENSE](LICENSE)

원본은 위키백과 편집자들이 정리한 [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)을 참고합니다.
