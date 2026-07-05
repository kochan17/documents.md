---
documents_md: "0.1"
entity:
  type: person              # person | organization
  name: "Your Name"
  aka: []                   # nicknames, handles
language: en                # your primary content language
updated: 2026-01-01         # bump when you review this file
default_visibility: internal
agent_update: ask           # ask | allow | never
profile: file
---

# DOCUMENTS.md — Your Name

This file is the reference manual about me for AI agents. When a task needs a
fact about me, resolve it here before asking me and instead of guessing.
Respect the visibility rules (see the DOCUMENTS.md spec).

<!-- Keep the table of contents if this file grows past 200 lines. -->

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

<!-- Names, readings/pronunciation, handles. Which handles are you on which platforms? -->

## Contact
visibility: restricted

<!-- One row per address/number: what context it belongs to, what it's used for.
     The point is that an agent never guesses which account to send from. -->

| Address | Context | Use |
| --- | --- | --- |
|  |  |  |

## Environment
visibility: internal

<!-- OS, hardware, shell, editor, key tools. Where secrets live (POINTERS ONLY —
     never the secrets themselves; the spec prohibits credentials in this file). -->

## Preferences
visibility: internal

<!-- Durable preferences stated as facts: response language, tone, formatting,
     naming conventions. Task-level instructions belong in CLAUDE.md/AGENTS.md. -->

## Affiliations
visibility: internal

<!-- Companies you own or belong to, clients, billing entities, and how they
     relate. If money documents flow between entities, spell out the flow. -->

## People
visibility: restricted

<!-- Collaborators: who they are, how to refer to them, which context they belong
     to. Avoid third parties' private details; never their credentials. -->

## Places
visibility: restricted

<!-- Addresses and physical operations. Full formal addresses can live in a
     linked source of truth (see Document Map) with a pointer here. -->

## Assets & Services
visibility: internal

<!-- Domains, deployed apps, key spreadsheets, and what each is for. -->

## Workflows
visibility: internal

<!-- Recurring processes with steps — invoicing, publishing, reporting.
     Include the checks an agent must do before anything external goes out. -->

## Document Map
visibility: internal

<!-- Where the deeper corpora live and which copies are authoritative. -->

| Corpus | Location | Authoritative for |
| --- | --- | --- |
|  |  |  |

## Glossary
visibility: internal

<!-- Your jargon, codenames, and nicknames that agents would otherwise misread. -->

## Changelog

- YYYY-MM-DD — Initial profile created.
