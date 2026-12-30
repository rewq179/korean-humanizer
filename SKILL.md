---
name: korean-humanizer
description: 한국어 글의 AI 문체·번역투를 의미를 보존해 고치고 표기 통일·맞춤법까지 교정한다(검사만 요청하면 검사만). "AI 티 빼줘", "번역투 고쳐줘", "윤문해줘", "맞춤법 검사", "용어 통일", "문체 통일" 요청 시 사용.
---

# 한국어 AI 문체 교정

Do not change the source's meaning, facts or register. User and repository instructions (document standards, UI-text rules, etc.) take precedence over this skill. `grammar/GUIDE.md` is the source of truth for spell checking and `style/GUIDE.md` for notation unification within a document; this skill chains the two at §절차 6.

Verification class: patterns 1~5 and 8~13 are `과학적` (KatFishNet, arXiv 2503.00032v4 measurements), the rest are `경험적` (community observation).

## 요청 판별

Decide before running the scanner.

| 요청 | 실행 |
|------|------|
| Spelling, spacing, grammar only ("맞춤법 검사", "맞춤법 틀린 데 있어?") | Read only `grammar/GUIDE.md` and follow that document's procedure and output |
| Notation consistency only ("용어 통일", "문체 통일", "스타일 맞춰줘") | Read only `style/GUIDE.md` and follow that document's procedure and output |
| Both notation unification and spell checking | Run `style/GUIDE.md` then `grammar/GUIDE.md`. The earlier result is the next input, and each document's output is produced in turn |
| Anything else (AI style, polishing, called by name, called by another skill) | The full §절차 below |

## 심각도

| 등급 | 판정 |
|------|------|
| S1 | Fix even if it appears only once |
| S2 | 1~2 occurrences allowed; fix at 3 or more |
| S3 | Fix only when it overlaps another pattern in the same sentence or paragraph |

If a reference document gives a per-pattern count threshold (e.g. 2 or more in the same paragraph), that takes precedence. Uses that fall under 「예외」 are not counted.

**For practical documents, raise the four translationese patterns to S1.** A practical document is a report, minutes, proposal or announcement email whose endings are `~함/~됨` terse style or `~합니다` business notices. In such text, fix patterns 26 `~을 통해/통하여/통한`, 27 `~에 있어서`, 31 `~되어지다` and 33's hedged-evaluation forms (`~라(고) 할 수 있다`, `~다고 할 수 있다`) even when each appears only once. This is because the count thresholds let a single translationese instance pass in a short document.

## 자연도 등급

Grade the **input source** by the number of items that exceed the severity thresholds. Count only what is confirmed after reading the scanner WARNs and the pattern sections. Judge from the top. One item is one confirmed occurrence. When a pattern has a repetition threshold, count its occurrences only once the threshold is met. If two patterns match the same words, count only the more specific one. Leave edits the user requested below the threshold, and the 문맥 점검 findings of §절차 3, out of the grade. For the output, append the rescan WARN count and change rate to the verdict line instead of a grade — grading the output would make every fixed text an A and the grades would stop distinguishing.

| 등급 | 조건 |
|------|------|
| D | S1 5 or more + S2 8 or more |
| C | S1 3 or more, or S2 6 or more |
| B | S1 1~2, or S2 3~5 |
| A | S1 0 + S2 2 or fewer |

## 패턴 지도

The reference documents are the single source for pattern details (detection, fix, exceptions, examples).

| 카테고리 | 패턴 | 문서 |
|----------|------|------|
| 문장부호 | 1~5, 7, 41, 42 | `references/punctuation-patterns.md` |
| 띄어쓰기 | 8~10 | `references/spacing-patterns.md` |
| 품사 다양성 | 11~13 | `references/pos-patterns.md` |
| 어휘 | 14~20, 37~39, 44, 50 | `references/vocabulary-patterns.md` |
| 구조 | 21~24, 49 | `references/structure-patterns.md` |
| 번역투 | 25~36, 40, 43, 45~48 | `references/translation-ese-patterns.md` |

Reading scope: for only the patterns where a fix candidate was found, search for `^## 패턴 N:` in that category's document and read up to the next `## `. The count thresholds and exceptions are in that section (pattern 25 is 2 or more in the same paragraph). If a full analysis is requested, read all the documents.

**Do not attach a pattern number or severity to a finding whose section you did not read** — write only the source quote and the reason for the fix, and leave it out of the naturalness-grade count as well. Without the section, the number and severity have no basis.

## 절차

1. **Input** — identify the editable text and the requested or existing register. For a partial edit or a pass on newly written prose, read the preceding and following sentences for context only. Exclude code (including inline code), identifiers, keys, quotations and caller-protected spans from analysis and editing throughout
2. **Detection** — first judge mechanically with the scanner, then scan the 6 categories in the order above for candidates. Confirm each candidate's pattern number and severity by reading that pattern's section per the reading scope in §패턴 지도
   - Run: `python -X utf8 <skill folder>/scripts/slop_scan.py <파일> --info`, where `<skill folder>` is the absolute path of the folder containing this SKILL.md. Use `python3` if `python` is not available. For narrative text (blog, report, essay), add `--prose`. Save text received in conversation to a temporary `.md` file and pass that
   - Keep raw WARN totals separate from the grade. Check WARN and INFO against the original sentence. Count only in-scope matches after applying the mapped section's thresholds and exceptions. Keep `DIVIDE` in formulas (`12 ÷ 3 = 4`). Apply §심각도 to `TL_TONGHAYEO`
   - Mapping: `EMDASH`·`MIDDOT_*` → 41, `STAR`·`EMOJI` → 42 (`JUDGE_MARK` is an exception and not counted when a legend exists), `TL_TONGHAYEO` → 26, `TL_ISSEO` → 27, `TL_DOEEOJI` → 31, `TL_HALSUITDA` → 33, `TL_DAEBI_SANGI` → 43, `TL_HALFTRUE`·`TL_LAYER`·`TL_WINDOW` → 45, `TL_READAS`·`TL_EXPLAINED` → 46, `PROSE_LESSON` → 37, `PROSE_NOTJUST` → 50, `PROSE_THINK` → 44, `PROSE_CONNECTOR` → 23, `PROSE_EMPTY_EMPH` → 38
   - For `PARTICLE_SPACE`, keep a determiner after a label (`[안내] 이 기능은`). If the particle belongs to the preceding word (`API 를` → `API를`), report a spelling error here even when skipping step 6
   - If the input is an AI instruction or skill document that uses the `**항목** — 설명` format as its standard, do not count `EMDASH`
   - If the scanner does not run (no Python, unsupported format), skip it and leave one line in the report
3. **Rewrite** — apply severity thresholds to AI patterns. Preserve technical terms, English phrases and every distinct item in a list. For short UI strings, count over the whole batch
   - Even with no hits, read each sentence with its neighbors for repeated words or endings and chains of `것` (pattern 21). If the user explicitly requested repetition fixes, address even one redundant pair without inflating the grade. Likewise, join even one choppy pair when the user asks for smoother flow
   - **문맥 점검** — in connected prose (essays, cover letters, reports, explanations), look for a vague statement, a logic gap between neighboring sentences, or a list whose topic is never stated. For a candidate, read `## 문맥 점검` in `references/structure-patterns.md`. Add only facts and links found in the source or in material the user supplied; otherwise keep the wording and name the missing information in the report. Skip this for "문체만", UI text, terse fragments, tables and instruction steps
3.5. **Concision pass** — reread the rewrite from the start and, per sentence, table row and paragraph, delete only what falls under the three below. In a paragraph, look for sentences that do the same job. In a definition, keep the meaning and what sets the term apart. Keep the only statement of a fact, a link or a list topic.
   1. For explanations and worked examples, use only this item. Remove a restatement only if the same fact remains nearby and the reader can still follow every step. Keep a repeated fact that serves a different purpose, such as a standalone answer
   2. Modifiers, asides and background explanation whose removal would not change the reader's judgment
   3. A supporting sentence attached to a self-evident conclusion. If the conclusion is counterintuitive, keep the support
   - Do not delete figures, conditions, conclusions or double-quoted citations. Deleting them fails the meaning-preservation check in step 4
   - If the user limits this pass, run only the requested items. Skip it for "문체만"
4. **Meaning-preservation check** — fix until all 7 items pass. Rerun the scanner on the rewrite; if WARNs remain, write in the report either the fix or the basis for leaving them (exception clause)
   - Figures, units, dates and proper nouns identical. If `만` could mean either “only” or ten thousand, use the surrounding calculation to disambiguate (`20만 곱합니다` → `곱하는 수는 20뿐입니다` only if the factor is 20). If unresolved, keep the original and flag it
   - Causal direction identical
   - Affirmation/negation (있다/없다, 가능/불가능) identical
   - Direct quotes inside double quotes identical
   - Core claim and conclusion identical
   - Register identical. Compare first-person forms and endings with nearby text by the same speaker in the same role. A question, a label and its answer can differ
   - Tense and certainty identical (planned/done, plan/decision). For example, shortening "~할 예정이라" to "~바뀌어" turns a change that has not happened yet into a completed one
5. **Change-rate guard** — the proportion of eojeol (space-delimited words) changed relative to the source. Count inserted eojeol too, including facts added in 문맥 점검. Do not count eojeol changed only in spacing or punctuation, eojeol where a space before a particle was closed up, or eojeol deleted in 3.5. Write deleted eojeol separately on the verdict line as "삭제 N어절"
   - Under 30%: continue to step 6 without a rate warning
   - 30~50%: append "변경률 N%, 의미 보존 재확인 권장" to the report's verdict line. Do not put it in the polished text body
   - Over 50%: do not output the result; ask whether to redo it conservatively. If the user agrees, retry within 30%
6. **Chained correction** — Read `style/GUIDE.md` → `grammar/GUIDE.md` with the polished text as input and apply them in order. The earlier step's result is the next step's input
   - Order rationale: fix the style, then unify notation, and check spelling against the final sentences
   - Skip: both if the user narrowed the scope, as in "문체만"; only notation unification if the input is 1~2 sentences
   - After the applicable checks, reread each edit with its neighbors for step 3 repetitions and missing referents. If the reader cannot tell what changed or stayed the same, restore the referent from the source. If the source allows multiple readings, keep the wording and flag the ambiguity
   - If any edit follows step 4, repeat its seven checks on the affected sentences, rescan the final text and reapply step 5
7. **Report** — before §출력, check each assigned range for the scan, candidate sections, rewrite, concision, seven checks, rate, style, grammar and final rescan. Reading a guide alone does not check the revised text. Resume at the first missing required step. If blocked, name the range, step and reason instead of claiming a pass

## 출력

Write the verdict first. No emoji.

```
**자연도 B** — S1 1건, S2 4건, S3 2건. 결과 WARN 0, 변경률 약 18%, 삭제 12어절, 의미 보존 7항 통과

ㅤ

**◆ 감지한 패턴** (심각도 순)
1. 패턴 27 번역투 「에 있어서」 [S1] — "운영에 있어서 필요한…". 조사 「에」로 충분한 자리
2. …

ㅤ

**◆ 표기 통일** (`style/GUIDE.md`)
1. 용어 — "유저" 3회 → "사용자"

ㅤ

**◆ 맞춤법** (`grammar/GUIDE.md`)
1. [확실·띄어쓰기] "할수있다" → "할 수 있다"

ㅤ

**◆ 다듬은 글**
…

ㅤ

**◆ 주요 변경** (필요할 때만)
- …
```

- Merge the results of the three steps into one report. After the first-line verdict, append "표기 N건, 맞춤법 N건", and do not output the two check documents' own verdict lines, unified text or corrected text separately
- 「다듬은 글」 is the single final text reflecting all three steps. For a step with 0 items, write only a note like "표기 0건" on the verdict line instead of a section
- When 문맥 점검 found missing information, add a `**◆ 확인이 필요한 곳**` section before 「다듬은 글」 with the quote and what is missing, one line each. Omit it when there is none
- For each pattern, a source quote + one line of reason. For `과학적` patterns, add the reference document's figures to the reason
- For grade A, start with "자연도 A — 손볼 곳이 거의 없다" and leave below-threshold AI patterns as suggestions. Complete explicit corrections and the applicable step 6 checks regardless of grade
- For 1~2 sentences, state the context limit and restrict AI pattern analysis to 문장부호(1~5, 7, 41, 42), 어휘(14~20, 37~39, 44, 50), local repetition (21), 띄어쓰기(8~10) and any 번역투 pattern rated S1

## 예시

`examples/before-N.md` / `after-N.md` — 1 formal educational text, 2 mixed patterns, 3 translationese report (severity output), 4 closing clichés, `~적 N` and `~것이다` (naturalness-grade output). The examples are the upstream originals as is. Follow §출력 for format, and follow §절차 4 where an example changes certainty, tense or register.

## 출처

DaleSeo/korean-skills `ae12ba2` (2026-05-04, humanizer v1.6.0, MIT). `examples/` is the original as is, and this file and `references/` are compressed for AI execution. Patterns 42~44 and `scripts/slop_scan.py` come from leeandev/stop-slop-ko `553be05` (MIT). Patterns 45~49 and the scanner's `TL_READAS`·`TL_EXPLAINED`·`TL_HALFTRUE`·`TL_LAYER`·`TL_WINDOW` were adapted from §2 한국어 of 115dkk/good-korean-claude (MIT) `chegyejeog-chulonja-v4-style` to fit this skill's meaning-preservation rules. The copyright notices and full license texts of the three repositories are in `THIRD_PARTY_NOTICES.md`.
