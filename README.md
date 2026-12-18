# Prompt Polisher

Turn a rough, one-line prompt into a polished, extensive, Claude-optimised prompt.

- **Interview first** — decks of exactly 4 multiple-choice questions, unlimited rounds, recommended option first.
- **Auto language** — writes in Bahasa Melayu if you do, otherwise English.
- **Maximum prediction** — adds edge cases, risks and best practices, each marked `[ASSUMED]` / `[ANDAIAN]`.
- **Structured XML output** — `<role> <goal> <context> <task> <requirements> <predicted_considerations> <constraints> <out_of_scope> <process> <success_criteria> <output_format> <examples>`.
- **Built-in defaults** — every polished prompt carries success criteria, an ask-first rule (4-question decks), a self-review step and an out-of-scope list.
- **Copy-ready** — one fenced block you paste into a new or existing session.

## Three ways to use it

| Where | File | How |
|---|---|---|
| Claude Code (any session) | `skills/prompt-polisher/SKILL.md` | Install as a skill, then type `/prompt-polisher make a todo app` |
| claude.ai Project | `project-instructions/PROJECT_INSTRUCTIONS.md` | Paste into a Project's instructions; every chat there polishes prompts |
| Web app | `artifact/index.html` | Live artifact on claude.ai, with saved history |

### Install the skill (Claude Code)

Personal (all your projects):

```bash
mkdir -p ~/.claude/skills && cp -r skills/prompt-polisher ~/.claude/skills/
```

Or per project: copy `skills/prompt-polisher` into that repo's `.claude/skills/`.

Then in any session:

```
/prompt-polisher buat website untuk kedai kek saya
```

### Set up the claude.ai Project

1. claude.ai → Projects → Create project ("Prompt Polisher").
2. Open "Set project instructions" and paste everything below the line in `PROJECT_INSTRUCTIONS.md`.
3. Start a chat in the Project with your rough prompt.

### Web app

Open the artifact on claude.ai, paste a rough prompt, answer the decks, copy the result. History is saved privately to your account (or in your browser if the database is unavailable).

## Workflow

1. Write a rough prompt.
2. Answer 4-question decks until coverage is high, or choose "Enough — write the prompt now".
3. Review the `[ASSUMED]` items; delete what is wrong.
4. Paste the block into a new or existing Claude session.
