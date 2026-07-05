---
documents_md: "0.1"
entity:
  type: person
  name: "Mika Sato"
  aka: ["mika", "mkst"]
language: en
updated: 2026-07-05
default_visibility: internal
agent_update: ask
profile: file
---

# DOCUMENTS.md — Mika Sato

This file is the reference manual about me for AI agents. When a task needs a fact
about me — a name, an account, an entity, a person, a place — resolve it here
before asking me and instead of guessing. Respect the visibility rules.

> This is a fictional example profile for the DOCUMENTS.md specification.

## Contents

- [Identity](#identity)
- [Contact](#contact)
- [Environment](#environment)
- [Preferences](#preferences)
- [Affiliations](#affiliations)
- [People](#people)
- [Places](#places)
- [Assets & Services](#assets--services)
- [Workflows](#workflows)
- [Document Map](#document-map)
- [Glossary](#glossary)
- [Changelog](#changelog)

## Identity
visibility: public
last_verified: 2026-07-05

- Name: Mika Sato (佐藤 美香). Family name Sato.
- Handles: `mkst` on GitHub, `mika` on Discord. On Discord, "mika" in client
  servers is me.
- Freelance product engineer based in Kyoto, Japan. Timezone: Asia/Tokyo (JST).

## Contact
visibility: restricted
last_verified: 2026-07-05

| Address | Context | Use |
| --- | --- | --- |
| `mika@aozora-llc.example` | Aozora LLC | Client work, invoicing, contracts |
| `mika.sato.personal@example.com` | Personal | Default personal account; most services log in with this |
| `hello@loft6.example` | Loft 6 | Community workspace operations |

Never choose a sending address by guessing: the wrong "from" on an invoice or a
client email is a real incident. If the right account is unclear, ask.

## Environment
visibility: internal
last_verified: 2026-07-05

- Machine: MacBook Pro (Apple Silicon), macOS 15.
- Shell: zsh. Editor: VS Code. Version manager: mise.
- Secrets live in the macOS Keychain via the `vault` CLI — never in dotfiles.
  (Pointers only in this file; see the spec's prohibited-content rule.)
- Primary languages: TypeScript, Ruby.

## Preferences
visibility: internal

- Reply to me in Japanese; keep code and identifiers in English.
- I prefer complete, production-quality output over MVPs unless I ask for a sketch.
- Documents follow the naming pattern `<type>_<theme>_<subject>.md`.

## Affiliations
visibility: internal
last_verified: 2026-07-05

- **Aozora LLC** — my own company; the billing entity for all client work.
  Formal registered name and bank details: confirm from the ledger sheet
  (see Document Map) before using on any external document.
- **Kitefield** — client, an early-stage studio founded by Gull (see People).
  Working relationship: I draft quotes and invoices that go out to *Kitefield's*
  customers under Kitefield's name, and separately bill my own work
  Aozora LLC → Kitefield each month. Two documents, two issuers — never mix them.
- **Studio Namiki** — client, a design cooperative. I do PoC validation,
  back-office automation, and prototype work for their end clients.

## People
visibility: restricted

- **Gull** — founder of Kitefield. Real name: Kaito Kamome. We work over Discord;
  weekly sync on Thursdays. Refer to him as "Gull" in shared channels, full name
  on formal documents only.
- **Rin, Dai, Sora** — Studio Namiki members I collaborate with, all via Discord.
  Rin coordinates; Dai reviews engineering; Sora owns client relationships.
- Do not record third parties' addresses or private circumstances here.

## Places
visibility: restricted
last_verified: 2026-07-05

- Home/office: Kyoto (full postal address: see the Aozora ledger sheet;
  confirm before placing on any document).
- **Loft 6** — a community workspace I operate as caretaker. Physical space in
  Kyoto; membership applications and accounting run through "the sheet"
  (see Glossary and Assets & Services).

## Assets & Services
visibility: internal
last_verified: 2026-07-05

- `loft6.example` — Loft 6 guide site. Next.js on Vercel, no custom auth beyond
  the members' login page.
- Loft 6 operations spreadsheet ("the sheet") — applications, accounting
  dashboard, member records. Spreadsheet ID pointer lives in the Document Map.
- `ledger.aozora-llc.example` — my invoicing app (quotes, invoices, delivery
  notes; numbering and PDF output). Source of truth for issued documents.

## Workflows
visibility: internal

### Monthly invoicing
last_verified: 2026-07-05

1. Close the month's hours from the Kitefield tracking sheet.
2. Issue customer-facing documents under **Kitefield's** name via the ledger app.
3. Issue **Aozora LLC → Kitefield** invoice for my own work, same app.
4. Before sending anything: confirm issuer, recipient, formal entity names,
   amounts, tax treatment, and bank details against the ledger sheet.
5. Send from `mika@aozora-llc.example`. Never from the personal account.

## Document Map
visibility: internal

Where the deeper corpora live. Prefer these sources over stale local copies.

| Corpus | Location | Authoritative for |
| --- | --- | --- |
| Aozora ledger sheet | Google Drive › `Aozora/ledger` | Entity details, bank info, issued-document history |
| Kitefield workspace | Google Drive › `01.Kitefield` | Meeting notes, quotes, working agreements |
| Studio Namiki archive | Google Drive › `Namiki-projects` | Per-client folders, PoC results, minutes |
| Loft 6 "the sheet" | Google Sheets (ID in Assets & Services context) | Applications, accounting, member records |
| Code | GitHub `mkst/*` | All source; repo READMEs win over docs elsewhere |

## Glossary
visibility: internal

- **Gull** — a person (Kitefield's founder), not a bird. See People.
- **"the sheet"** — the Loft 6 operations spreadsheet specifically.
- **"the ledger"** — my invoicing app at `ledger.aozora-llc.example`.
- **Loft 6** — the workspace I run; "the loft" in conversation means this.

## Changelog

- 2026-07-05 — Initial profile created; invoicing workflow and document map added.
