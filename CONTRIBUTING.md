# Contributing

DOCUMENTS.md is an open convention. Contributions to the specification, examples, translations, and (future) reference tooling are welcome.

## How the spec changes

- **Discuss first, then PR.** Substantive changes to [SPEC.md](SPEC.md) — new front-matter keys, visibility semantics, agent-behavior rules — start as a GitHub issue describing the problem, the proposed change, and its impact on existing conforming files and agents. Editorial fixes (typos, wording, broken links) can go straight to a pull request.
- **The English SPEC.md is normative.** Translations are maintained under `translations/<lang>/` and follow the English text; a change merges to English first, then propagates.
- **Compatibility bar.** A change that would make an existing conforming file non-conforming, or change what a conforming agent must do, is a breaking change and requires a major version bump — and a correspondingly strong justification.

## Spec versioning

The specification is versioned like software, following [SemVer](https://semver.org/):

- **Major** — breaking changes to file conformance or agent obligations.
- **Minor** — new optional keys, new common sections, clarified behavior that was previously undefined.
- **Patch** — editorial changes only.

Profiles pin the version they target via the `documents_md` front-matter key. Released spec versions are tagged in git and never edited after release.

## Translations

Translations live at `translations/<lang>/SPEC.md` (and optionally `FAQ.md`, `PHILOSOPHY.md`). Keep the Markdown structure identical to the English source, keep identifiers and level names (`public` / `internal` / `restricted`) untranslated, and render RFC 2119 keywords as local-language phrasing with the English keyword in parentheses. Each translation carries a header noting that the English text is normative.

## Examples and templates

New examples are welcome if they demonstrate something the existing ones don't (an organization-scope profile, a directory profile, a non-English profile). Examples MUST be fictional — no real personal data, ever — and MUST themselves be conforming files.

## Governance

- **Current model:** single editor (Kota Ishida) with public review. This is deliberate at this stage: the conventions that reached universality — SemVer, Keep a Changelog, Conventional Commits, llms.txt — all began as one author's opinionated document, not a committee's.
- **Stated endgame:** once there are multiple independent implementations (agents or platforms reading DOCUMENTS.md natively), stewardship should move to a neutral body, following the path AGENTS.md took to the Agentic AI Foundation under the Linux Foundation.
- **No CLA.** Contributions are accepted under the repository's [MIT license](LICENSE).

## What makes a good issue

State the *lookup that failed* or the *ambiguity an agent actually hit*. This spec grows the same way a profile does: through concrete misses, not hypothetical completeness.
