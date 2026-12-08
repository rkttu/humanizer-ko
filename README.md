# Humanizer 한국어판

원문의 사실과 글쓴이의 말투를 살리면서 번역투, 과장, 뻔한 도입과 결말, 반복되는 문장 구조를 다듬는 에이전트 스킬입니다. [원본 Humanizer](https://github.com/blader/humanizer)의 교정 절차를 바탕으로 [26가지 패턴에 한국어 예시](references/patterns.md)를 붙였습니다.

**수정 전**

> 가장 먼저 짚고 넘어갈 부분이 있습니다. 1월 12일부터 도서관은 화요일에도 오후 8시까지 문을 엽니다. 이는 이용자 편의를 높이는 중요한 전환점입니다.

**수정 후**

> 1월 12일부터 도서관은 화요일에도 오후 8시까지 문을 엽니다.

## 설치

### Codex와 Claude Code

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

### Microsoft 365 Copilot Chat

**[Microsoft 365 Copilot용 스킬 ZIP 다운로드](https://github.com/rkttu/humanizer-ko/releases/latest/download/humanizer-ko-copilot.zip)**

Copilot Chat에서 직접 설치하려면 Microsoft Copilot Premium과 `Agents & Skills`에 접근할 권한이 필요합니다. [Microsoft 설치 안내](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot)

1. Copilot Chat을 열고 `Agents → More agents`로 이동합니다. `Add` 옆 메뉴에서 `Upload skill`을 선택합니다. [업로드 화면](https://learn.microsoft.com/en-us/plugins/build-copilot-chat-skills#upload-the-skill)
2. 내려받은 `humanizer-ko-copilot.zip`을 그대로 업로드합니다. 스킬 이름이 `humanizer-ko`인지 확인하고 저장합니다.
3. `Agents & Skills`에서 설치한 `humanizer-ko`를 선택합니다. 아래 예시처럼 교정할 글을 붙여 넣거나 Word 문서를 첨부합니다.

**글 붙여 넣기**

```text
아래 변경 안내의 번역투와 과장을 줄여 줘. 날짜, 횟수, 적용 조건을 유지해 줘.

먼저 한 가지 짚고 넘어가겠습니다. 12월 15일부터 운영 환경에서 HTTP 503이 발생하면 5분 간격으로 최대 3회 재시도합니다. 이는 서비스 안정성의 새로운 전환점입니다.
```

**Word 문서 교정**

`.docx` 파일을 첨부하고 아래처럼 요청하세요. Copilot의 파일 기능으로 생성한 `원본명-교정본.docx`를 응답에서 내려받을 수 있습니다.

```text
첨부한 Word 문서에서 번역투와 과장을 줄여 줘. 제목 스타일, 날짜와 시간, 표의 값, 하이퍼링크를 보존하고 교정본을 별도 Word 파일로 돌려줘.
```

#### Copilot Chat에서 확인한 결과

2026년 12월 8일에 Copilot Chat 웹에서 `humanizer-ko`를 선택해 확인한 결과입니다.

| 시험 | 확인한 결과 |
| --- | --- |
| 붙여 넣은 변경 안내 | 불필요한 도입과 과장을 덜어냈습니다. 12월 15일, 운영 환경, HTTP 503, 5분 간격, 최대 3회를 모두 유지했습니다. 응답의 중간 단계에는 원문에서 바꾼 사항을 표시했습니다. |
| 한 페이지 Word 문서 | 교정본을 별도 `.docx`로 내려받아 Word에서 열었습니다. 본문은 “1월 12일 오후 8시에 운영 환경에 배포합니다.”로 정리됐고, `제목 1` 스타일, 표의 `20분`, 하이퍼링크 대상 `https://example.com/runbook`도 유지됐습니다. |

### Microsoft Copilot Studio

Microsoft Copilot harness 에이전트의 `Build → Skills → Add skill → Upload a skill`에서 같은 ZIP을 추가할 수 있습니다. [Copilot Studio 스킬 업로드](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)

## Codex와 Claude Code에서 사용

Codex에서는 `$humanizer-ko`, Claude Code에서는 `/humanizer-ko`를 입력한 뒤 고칠 글을 붙여 넣으세요. 평소처럼 한국어로 요청해도 됩니다.

```text
아래 공지문에서 번역투와 과장을 줄여 줘. 날짜와 조건은 유지해 줘.

[공지문 붙여 넣기]
```

- 글을 붙여 넣으면 첫 교정본, 남은 문제에 대한 짧은 검토, 최종본을 보여 줍니다. 최종본만 필요하면 그렇게 요청하세요.
- `docs/공지.md를 다듬어 줘`처럼 파일을 지정하면 본문에 최종본을 반영합니다. 코드, 링크 대상, 인용문과 수치는 유지합니다.
- 평소 말투를 살리고 싶으면 본인이 쓴 글을 두세 문단 정도 덧붙이고 문체 샘플이라고 알려 주세요.

## 패키지 빌드와 배포

GitHub Actions는 `main`을 대상으로 한 PR과 `main` 푸시에서 Copilot용 ZIP을 빌드합니다. 빌드 결과는 실행 내역의 Artifacts에서 받을 수 있습니다. `v1.0.0`과 같은 버전 태그를 푸시하면 같은 ZIP을 GitHub Release에 게시합니다. ZIP에는 교정 지침, 26가지 패턴과 예시, MIT 라이선스가 들어 있습니다. [빌드 실행 내역](https://github.com/rkttu/humanizer-ko/actions/workflows/copilot-skill-pack.yml)

## 출처와 라이선스

Siqi Chen의 `blader/humanizer` 4.0.0을 바탕으로 만들었습니다. 원본의 MIT 라이선스와 저작권 고지를 포함합니다. [기준 커밋](https://github.com/blader/humanizer/tree/a32f24407364c74c812b43c15926d638bee1e072) · [LICENSE](LICENSE)

원본은 위키백과 편집자들이 정리한 [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)을 참고합니다.
