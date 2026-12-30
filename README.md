# korean-humanizer

> 한국어 글에서 AI 티와 번역투를 걷어내는 AI 에이전트 스킬 (Claude Code, Codex 등)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

뜻은 그대로 두고 문장만 다듬습니다. 표기 통일과 맞춤법 검사까지 한 번에 합니다.

[DaleSeo/korean-skills](https://github.com/DaleSeo/korean-skills)를 바탕으로 [leeandev/stop-slop-ko](https://github.com/leeandev/stop-slop-ko)와 [115dkk/good-korean-claude](https://github.com/115dkk/good-korean-claude)의 규칙을 합치고 고친 파생 프로젝트입니다.

> **English**: An agent skill for Claude Code, Codex and other tools that support the [Agent Skills](https://agentskills.io) format. It removes AI-sounding phrasing and translationese from Korean text while preserving its meaning. It also unifies notation and checks spelling.

## 이렇게 바뀝니다

```diff
- 이번 개편을 통해 예약 절차를 줄였습니다 — 다만 안내에 있어서 보완이 필요합니다.
+ 이번 개편으로 예약 절차를 줄였습니다. 다만 안내는 보완이 필요합니다.

- 신청 내역은 담당자에 의해 확인되어집니다.
+ 신청 내역은 담당자가 확인합니다.

- ★ 검색 · 예약 · 반납 기능을 한 화면에서 제공합니다.
+ 검색, 예약, 반납 기능을 한 화면에서 제공합니다.

- 이번 개편은 이용자 편의를 높인 핵심 성과라고 할 수 있습니다.
+ 이번 개편은 이용자 편의를 높인 핵심 성과입니다.
```

더 긴 예시는 [`examples/`](examples/)에 있습니다.

## 설치

사용하는 에이전트의 스킬 폴더에 내려받습니다. 아래 명령은 macOS, Linux, Windows PowerShell에서 똑같이 씁니다.

**Claude Code**

```bash
git clone https://github.com/rewq179/korean-humanizer.git "$HOME/.claude/skills/korean-humanizer"
```

**Codex**

```bash
git clone https://github.com/rewq179/korean-humanizer.git "$HOME/.agents/skills/korean-humanizer"
```

[Agent Skills](https://agentskills.io) 형식을 지원하는 다른 에이전트에서는 그 도구의 스킬 폴더에 `korean-humanizer`라는 이름으로 내려받으면 됩니다.

한 프로젝트에서만 쓰려면 프로젝트 안의 `.claude/skills/`(Claude Code)나 `.agents/skills/`(Codex)에 넣습니다.

문장부호와 번역투를 찾는 스캐너는 Python 3로 실행하며 추가 패키지가 필요 없습니다. Python이 없으면 스캐너 단계만 건너뜁니다.

## 사용법

평소 말하듯 요청하면 됩니다. 이름으로 직접 부를 때는 Claude Code에서 `/korean-humanizer`, Codex에서 `$korean-humanizer`를 입력합니다.

| 요청 예 | 하는 일 |
|---|---|
| "이 글 AI 티 빼줘", "번역투 고쳐줘", "윤문해줘" | 문체 교정, 표기 통일, 맞춤법 검사 |
| "용어 통일해줘", "문체 통일해줘" | 표기 통일만 |
| "맞춤법 검사해줘" | 맞춤법, 띄어쓰기, 문법만 |

## 무엇을 고치나

글에서 49가지 패턴을 찾습니다.

| 분류 | 예 | 상세 |
|---|---|---|
| 문장부호 | 잦은 쉼표, 줄표, 장식 이모지 | [punctuation](references/punctuation-patterns.md) |
| 띄어쓰기 | `10 개`처럼 일괄로 띄운 단위 | [spacing](references/spacing-patterns.md) |
| 품사 | 명사만 이어진 문장 | [pos](references/pos-patterns.md) |
| 어휘 | `혁신적인`, `결론적으로` | [vocabulary](references/vocabulary-patterns.md) |
| 문장 구조 | 똑같은 문장 길이, 3개씩 나열 | [structure](references/structure-patterns.md) |
| 번역투 | `~에 있어서`, `~되어진다` | [translation-ese](references/translation-ese-patterns.md) |

원문에 빠진 내용이 있으면 지어내지 않고 「확인이 필요한 곳」에 적습니다. 예를 들어 어떤 오류를 고쳤는지, 어떻게 시간을 줄였는지가 없는 문장입니다.

고친 뒤에는 숫자, 고유명사, 인과관계, 긍정과 부정, 인용문, 결론, 격식, 시제가 원문과 같은지 확인합니다. 어절이 절반 넘게 바뀌면 결과를 바로 내지 않고 다시 할지 묻습니다.

## 스캐너만 쓰기

`md`, `txt`, `html`, `docx`, `pptx`, `xlsx` 파일을 검사합니다. 파일은 수정하지 않습니다.

```bash
python scripts/slop_scan.py 문서.md --info
```

블로그나 에세이 같은 서술형 글에는 `--prose`를 붙입니다. 고칠 곳(WARN)이 없으면 종료 코드 0, 있으면 1, 입력 오류면 2입니다.

## 구성

```text
SKILL.md      스킬 본문과 교정 절차
references/   패턴별 판정 기준
style/        표기 통일
grammar/      맞춤법 검사
scripts/      스캐너
examples/     교정 전후 예시
```

## 한계

- AI가 쓴 글인지 판별하는 도구가 아닙니다.
- 교정 결과는 AI가 만들기 때문에 실행할 때마다 다를 수 있습니다. 중요한 글은 원문과 비교해 확인하세요.

## 출처와 라이선스

[MIT License](LICENSE)로 배포합니다. 원저작자의 저작권 표시와 가져온 범위는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)에 있습니다. 패턴 1~5와 8~13은 [KatFishNet 논문](https://arxiv.org/abs/2503.00032)의 측정값을 참고했습니다.

| 프로젝트 | 가져온 것 |
|---|---|
| [DaleSeo/korean-skills](https://github.com/DaleSeo/korean-skills) | 교정, 표기 통일, 맞춤법 검사의 바탕과 예시 |
| [leeandev/stop-slop-ko](https://github.com/leeandev/stop-slop-ko) | 스캐너, 패턴 42~44 |
| [115dkk/good-korean-claude](https://github.com/115dkk/good-korean-claude) | 패턴 45~49, 스캐너 규칙 일부 |
