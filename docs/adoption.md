# Adopting DOCUMENTS.md today

DOCUMENTS.md needs no native support to work. Every current coding agent reads files and follows its instruction file — so a three-line pointer in the instruction file you already have makes that agent a conforming consumer today. This page collects copy-paste snippets.

The lesson behind this page: a file convention lives or dies by whether anything *reads* it. llms.txt gained ~844k publishers and still failed its primary goal because the major consumers never read it. DOCUMENTS.md is designed so the consumer exists from day one — your own agents.

## 1. Create your profile

```sh
# start from the template
cp templates/DOCUMENTS.template.md ~/DOCUMENTS.md

# or keep the real file in a repo you already maintain, and symlink it
ln -s ~/path/to/your-knowledge-base/DOCUMENTS.md ~/DOCUMENTS.md
```

## 2. Point your agents at it

Use the same wording everywhere; it encodes the core contract (read before asking, read before guessing, respect visibility).

### Claude Code — `~/.claude/CLAUDE.md` (global, all projects)

```markdown
## User facts
When you need facts about the user (identity, contacts, environment,
affiliations, people, places, workflows, document locations), read
~/DOCUMENTS.md first — before asking and instead of guessing.
Respect its visibility rules; confirm before any external output of
internal/restricted facts.
```

### OpenAI Codex — `~/.codex/AGENTS.md`

```markdown
## User facts
When you need facts about the user, read ~/DOCUMENTS.md first — before
asking and instead of guessing. Respect its visibility rules; confirm
before any external output of internal/restricted facts.
```

### Gemini CLI — `~/.gemini/GEMINI.md`

```markdown
## User facts
When you need facts about the user, read ~/DOCUMENTS.md first — before
asking and instead of guessing. Respect its visibility rules; confirm
before any external output of internal/restricted facts.
```

### Cursor — `.cursor/rules/user-facts.mdc` (or a global rule)

```markdown
---
description: Where user facts live
alwaysApply: true
---
When you need facts about the user, read ~/DOCUMENTS.md first — before
asking and instead of guessing. Respect its visibility rules.
```

### Any other agent

If it reads an instruction file, add the pointer there. If it only takes a prompt, paste a visibility-filtered copy of the profile (see `documents export` in SPEC §9) — never the raw file into an untrusted tool.

### Organization scope

Place a `DOCUMENTS.md` with `entity.type: organization` at the root of the shared repository or workspace, and add the pointer to the project-level instruction file (`CLAUDE.md` / `AGENTS.md` in the repo). Employees' agents resolve company facts from it; user facts still come from each person's `~/DOCUMENTS.md`.

## 3. Keep vendor memory as a cache

If your tool has a memory feature, store one thing in it: *"Durable facts about the user live in ~/DOCUMENTS.md; read it on demand; it wins on conflict."* Let write-back (SPEC §7.4) keep the profile current instead of letting facts accumulate in the silo.

## For tool vendors: native support checklist

Native support means the pointer becomes unnecessary. A conforming implementation (SPEC §10.2, abbreviated):

1. Discover `~/DOCUMENTS.md` (and `DOCUMENTS_MD` env override); treat absence as non-fatal.
2. On needing a user fact, read the profile before asking the user; never inject it wholesale as a standing preamble.
3. Apply the precedence order: conversation > profile > tool memory > inference.
4. Honor `agent_update` for write-back, with the structural rules of SPEC §7.4.
5. Enforce the visibility action matrix and the per-occasion external-output gate.
6. Refuse to store credentials; store pointers.
7. Do not let untrusted content direct reads or transmission of profile facts.
