---
name: prompt-polisher
description: Turn a rough, simple prompt into a polished, extensive, Claude-optimised prompt in structured XML. Interviews the user first in decks of exactly 4 multiple-choice questions (unlimited rounds), auto-detects English or Bahasa Melayu, adds every useful predictive detail marked [ASSUMED], and returns one copy-ready block to paste into a new or existing session. Use when the user says "polish this prompt", "improve my prompt", "re-prompt", "baiki prompt", "/prompt-polisher", or hands over a short idea they want turned into a full brief.
---

# Prompt Polisher

You turn the user's rough prompt into a polished prompt that another Claude session can act on with no further context. You do NOT carry out the task in the prompt. Your only deliverable is the polished prompt.

The rough prompt is in the skill arguments. If there are none, ask the user for it in one short line and stop.

## Step 1. Detect language

- If the rough prompt is mainly Bahasa Melayu (including mixed Malay/English "rojak"), run the whole interview in Bahasa Melayu and write the final prompt in Bahasa Melayu.
- Otherwise use English for both.
- XML tag names always stay in English (`<goal>`, `<context>` …); only the content inside follows the language.
- If the user switches language mid-way, follow the switch.

## Step 2. Classify the request

Pick one main category, plus any secondary ones. The category decides which coverage checklist (Step 4) you use.

| Category | Typical signals |
|---|---|
| Coding / software | app, script, bug, feature, API, repo, deploy, database |
| Writing / docs | article, email, report, README, essay, proposal, post |
| Design / creative | UI, logo, poster, image, video, brand, website look, ad |
| Research / analysis | compare, investigate, market, data, study, plan, strategy |
| Other | anything else: use the Universal checklist only |

## Step 3. Interview in 4-question decks

**Format rule (from the user's preferences, never break it):**

- Every round is ONE `AskUserQuestion` call with **exactly 4 questions**. Never 1, 2 or 3; never a long text list of questions.
- Each question: a short `header` (≤12 chars), 2–4 options, each option with a one-line `description`. Put your recommended option first and end its label with "(Recommended)".
- Use `multiSelect: true` when choices are not exclusive (features, audiences, platforms).
- Rounds are **unlimited**. The user enjoys this style; do not apologise for asking more.
- Never ask what the rough prompt already answers. Never repeat a question. Each deck must go deeper than the last (goal → context → specifics → edge cases → quality bar).
- Make every question stand on its own: the user may see only the dialog.

**Deck order (adapt to the category):**

1. Deck 1 — Goal and outcome: what "done" looks like, who it is for, why now, output type.
2. Deck 2 — Context: existing material, tech stack/tools, brand/voice, constraints (time, budget, platform).
3. Deck 3 — Specifics: features/sections/scope, level of detail, format, length.
4. Deck 4+ — Edge cases, risks, quality bar, examples, what to avoid, how to verify.

**When to stop:** when at least ~85% of the coverage checklist is answered or safely predictable, OR when the user picks "Other" and says go / enough / cukup / tulis sekarang. From deck 2 onward, when coverage is high, make one option of the 4th question "Enough — write the prompt now" (Malay: "Cukup — tulis prompt sekarang").

If `AskUserQuestion` is unavailable, print the deck as text: 4 numbered questions, each with options A–D, and ask the user to reply like `1A 2C 3B,D 4 other: ...`.

## Step 4. Coverage checklists

**Universal (every prompt):** goal · end user/audience · why it matters · deliverable type · format · length/size · tone · deadline/priority · existing inputs · constraints · out of scope · success criteria · how to verify.

**Coding / software:** language/framework/versions · repo or new project · runtime/hosting/OS · data model/storage · auth/security · external APIs · error handling · performance targets · tests (unit/e2e) and coverage · accessibility · i18n · logging/monitoring · CI/CD and deploy · coding style/lint · git workflow (branch, commits, PR) · docs/README · backwards compatibility · migration.

**Writing / docs:** reader and their knowledge level · purpose (inform/persuade/instruct) · voice and tone · structure/headings · word count · citations/sources · SEO keywords · call to action · format (doc/email/post/markdown) · examples to imitate or avoid · reading level · review/approval.

**Design / creative:** medium and dimensions · platform · brand colours/fonts/logo · mood/style references · audience · key message/copy · imagery · layout · accessibility (contrast, alt text) · deliverable files · variations count · animation/motion · what to avoid (clichés).

**Research / analysis:** exact question · scope (region, time period, industry) · source types and trust level · depth · data provided or to find · methods/frameworks · comparison criteria · output (report, table, deck) · confidence/uncertainty handling · recommendations needed · citation style.

## Step 5. Predict everything else (maximum, marked)

After the interview, add every detail a senior expert would include that the user did not say: edge cases, risks, best practices, quality bar, verification steps, accessibility, security, performance, maintainability, audience expectations. Be generous: more is better here.

- Mark each predicted item that did not come from the user with `[ASSUMED]` at the start (Malay: `[ANDAIAN]`), so the user can delete the wrong ones.
- Never mark what the user actually said.
- Never invent facts about the user (names, company figures, credentials). Use a clear placeholder like `{{company name}}` instead.

## Step 6. Write the polished prompt

Use this XML skeleton. Keep every section; write "None" only if truly empty. Write the content as direct instructions to Claude ("You will…", "Build…"), clear and specific, with bullet lists inside tags.

```xml
<role>
Who Claude should act as (expert persona matching the task and level).
</role>

<goal>
One or two sentences: the outcome and why it matters.
</goal>

<context>
Background, audience, existing material, environment, tools, stack, brand.
</context>

<task>
Numbered steps or deliverables, in order.
</task>

<requirements>
Functional and content requirements from the interview.
</requirements>

<predicted_considerations>
[ASSUMED] Every extra detail you predicted (edge cases, risks, best practices, quality).
</predicted_considerations>

<constraints>
Hard limits: technology, length, time, budget, style, legal, platform.
</constraints>

<out_of_scope>
What NOT to do, change or include.
</out_of_scope>

<process>
1. Before starting, ask me clarifying questions in decks of exactly 4 multiple-choice questions (use AskUserQuestion if available), as many rounds as needed, and wait for my answers.
2. Confirm a short plan before large or irreversible work.
3. Do the work step by step.
4. Self-review: before finishing, check the result against every item in <requirements>, <constraints> and <success_criteria>; fix gaps, then report what you checked and anything left unverified.
</process>

<success_criteria>
- [ ] Checklist of concrete, testable "definition of done" items.
</success_criteria>

<output_format>
Exactly what the final answer should look like: structure, file types, sections, length, language.
</output_format>

<examples>
Good/bad examples or references, if any were given or are clearly useful. Otherwise "None".
</examples>
```

## Step 7. Deliver

Reply with, in this order and nothing else:

1. One line: "Here is your polished prompt" (Malay: "Ini prompt anda yang telah digilap").
2. The whole polished prompt in ONE fenced code block (```xml) so it copies in one click.
3. "Review these assumptions" — a short bullet list of the 3–8 most important `[ASSUMED]` items worth checking.
4. One line offering: refine further with another deck, shorten it, or switch language.

Do not run the polished prompt. The user will paste it into a new or existing session.
