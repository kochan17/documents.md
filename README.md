# DOCUMENTS.md

**Official documentation — for a person.**

DOCUMENTS.md is an open convention for a single, agent-readable Markdown file that holds the durable facts about a person or organization: who they are, how to reach them, what they run, who they work with, and where their authoritative documents live.

It is not a prompt. It is a reference manual. AI agents consult it **on demand** — at the moment a task requires knowledge about the user — instead of asking again, guessing wrong, or scattering the answer across proprietary memory silos.

> `CLAUDE.md` tells an agent **how to work**.
> `DOCUMENTS.md` tells it **who it works for**.

## Why

Every AI tool you use is building its own, incomplete picture of you. ChatGPT memory, Claude memory, Codex memory — each a silo you don't fully control, each re-learning your name, your email accounts, your billing entity, your collaborators' nicknames. And none of it belongs in `CLAUDE.md` or `AGENTS.md`: those files are injected into *every* session, so they must stay short, and "I use macOS" is not relevant to every project — it's relevant at unpredictable moments in *any* project.

That mismatch is the gap this convention fills. Identity facts are **cross-project but conditionally relevant**. They need a home that is:

- **Pull-based** — read when needed, never burning context in every prompt. Which means it can be *long*. Completeness beats brevity, exactly as in official reference documentation.
- **User-owned** — plain Markdown you edit, version, and carry between tools and vendors.
- **Gated** — every fact carries a visibility level that controls whether it may leave your machine.

| File | Scope | Loading | Holds |
| --- | --- | --- | --- |
| `CLAUDE.md` / `AGENTS.md` / `GEMINI.md` | project / user | every session (push) | behavior & instructions |
| `DESIGN.md` | project | on demand | design system & visual intent |
| `llms.txt` / `llms-full.txt` | website | on demand | site docs for LLMs |
| Vendor memory | per vendor | vendor-defined | opaque, siloed fragments |
| **`DOCUMENTS.md`** | **person / organization** | **on demand (pull)** | **durable facts & document map** |

As of mid-2026 no cross-tool convention for a user-facts file exists — the closest prior art is a single tool's internal file (Hermes Agent's `USER.md`). The full landscape analysis, including why llms.txt stalled and what robots.txt, EditorConfig, and AGENTS.md got right, is in [docs/prior-art.md](docs/prior-art.md).

## The contract

The full rules are in [SPEC.md](SPEC.md). The short version:

1. **Pull, not push.** Never injected wholesale into every context. Length is unbounded; structure is mandatory.
2. **Read before asking, read before guessing.** An agent that needs a fact about you resolves it here first.
3. **Source of truth.** Where vendor memory and this file disagree, this file wins. Vendor memory should hold pointers, not copies.
4. **Visibility gates.** Three levels — `public`, `internal`, `restricted` — gate what may cross the machine boundary without a per-occasion confirmation. Untagged content defaults to `internal`.
5. **No secrets, ever.** Credentials never enter the file; it stores *pointers* to where secrets live (keychain, secret manager).
6. **Write-back with consent.** When you tell an agent a new durable fact, it can offer to record it — governed by an `agent_update` policy you set in the file.

## Quick start

1. Copy [templates/DOCUMENTS.template.md](templates/DOCUMENTS.template.md) to `~/DOCUMENTS.md` and fill it in. A symlink to a file kept elsewhere (e.g., a personal knowledge repo) works too.
2. Add a pointer to the agent configs you already use — this is the whole integration:

   ```markdown
   <!-- in ~/.claude/CLAUDE.md, ~/.codex/AGENTS.md, etc. -->
   ## User facts
   When you need facts about the user (identity, contacts, environment,
   affiliations, people, workflows), read ~/DOCUMENTS.md first — before
   asking and instead of guessing. Respect its visibility rules.
   ```

   Per-tool snippets (Claude Code, Codex, Gemini CLI, Cursor) and a native-support checklist for vendors: [docs/adoption.md](docs/adoption.md).

3. Done. Agents pull it when they need it, and keep it current via write-back.

## Example

A fragment of a profile (full example: [examples/DOCUMENTS.example.md](examples/DOCUMENTS.example.md)):

```markdown
## Affiliations
visibility: internal

- **Aozora LLC** — my company; the billing entity for all client work.
- **Kitefield** — client. Contact is Gull (see People). Quotes to *their*
  customers are issued under Kitefield's name; my work is billed
  Aozora LLC → Kitefield. Never mix the two names on one document.

## Glossary
visibility: internal

- **Gull** — a person (Kitefield's founder), not a bird. See People.
- **"the sheet"** — the Loft 6 operations spreadsheet, not any other sheet.
```

This is the kind of knowledge agents otherwise guess at — and getting the billing entity wrong on an invoice is not a low-stakes guess.

## FAQ

**Isn't this what ChatGPT/Claude memory already does?**
Those are per-vendor, opaque, and non-portable. DOCUMENTS.md is one file you own, every tool reads, and any editor edits. Vendor memory becomes a cache with a pointer to it.

**Isn't a single file of personal facts a privacy risk?**
It concentrates what was already scattered — and puts gates on it that scattered memory never had: a conservative default level, per-occasion confirmation at the external boundary, an absolute ban on credentials, and (via tooling) visibility-filtered exports so you can paste a redacted copy anywhere safely.

**Why would tool vendors adopt this?**
They don't have to, at first. The pointer-line integration works today with any agent that reads files. That is how file conventions have always spread — robots.txt, EditorConfig, llms.txt — usefulness first, native support later.

**Can an organization use it?**
Yes. `entity.type: organization`, placed at the root of the shared workspace: the company's culture, entities, people, workflows, and document map — readable by every employee's agent.

## Learn more

- [SPEC.md](SPEC.md) — the specification (normative; English). 日本語訳: [translations/ja/SPEC.md](translations/ja/SPEC.md)
- [PHILOSOPHY.md](PHILOSOPHY.md) — why the format is shaped this way
- [FAQ.md](FAQ.md) — the questions everyone asks
- [docs/adoption.md](docs/adoption.md) — adopt it today, per tool; vendor checklist
- [docs/prior-art.md](docs/prior-art.md) — the conventions that came before, and their lessons
- [CONTRIBUTING.md](CONTRIBUTING.md) — spec change process, versioning, governance

## Roadmap

- [ ] Canonical domain + single-page site on the `.md` ccTLD (the path agents.md proved), with the spec version in the URL
- [ ] Reference CLI: `documents lint | export | build | diff | spec` (§9 of the spec) — `export --max-visibility` first
- [ ] Translations beyond Japanese (Conventional Commits reached 29 languages; translators become evangelists)
- [ ] Retrofit guide: migrating an existing personal knowledge base to a conforming profile
- [ ] Organization-scope profile guide
- [ ] v0.2 based on public comment
- [ ] Neutral stewardship once independent implementations exist (the AGENTS.md → Agentic AI Foundation path)

## 日本語概要

DOCUMENTS.md は「人間ひとり（または組織）の公式ドキュメント」の規約です。CLAUDE.md や AGENTS.md が毎セッション注入される「振る舞いの指示書」（push型・短く保つ）なのに対し、DOCUMENTS.md は AI エージェントが「いまユーザーの情報が必要だ」と判断した瞬間に読みに行く「事実の参照元」（pull型・長くてよい）です。エージェントは、ユーザーについて推測する前に・質問する前に、まずこのファイルを引きます。

3段階の visibility（`public` / `internal` / `restricted`）が外部出力を確認制にし、認証情報は保存自体を禁止（保管場所へのポインタのみ可）。ベンダーの memory 機能はこのファイルへのポインタを持つキャッシュになります。仕様の本文は [SPEC.md](SPEC.md) を参照してください。

## License

[MIT](LICENSE) — the same choice as agents.md, covering the spec text, examples, and future reference tooling alike.
