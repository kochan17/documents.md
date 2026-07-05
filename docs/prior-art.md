# Prior art and lessons

An analysis of the file conventions that came before DOCUMENTS.md — what each teaches, and what this spec does about it. Research snapshot: July 2026.

## The landscape

| Convention | Scope | Author | Consumer at launch | Outcome |
| --- | --- | --- | --- | --- |
| robots.txt (1994) | website | one engineer (M. Koster), mailing-list consensus | crawlers, within weeks | universal; RFC 9309 after 28 years |
| EditorConfig (2012) | repo | two individuals | editor plugins via shared core libs | universal; native in GitHub (2015), JetBrains (2019) |
| SemVer (2011) / Conventional Commits / Keep a Changelog | ecosystem | single authors | npm made SemVer *default*; commitlint etc. | universal in their niches |
| llms.txt (2024) | website | one author (J. Howard, Answer.AI) | **none committed** | ~844k publishers; Google/OpenAI never read it; succeeded only in B2A niche (IDE agents) |
| AGENTS.md (2025) | repo | Amp → OpenAI + multi-vendor | Codex/Amp/Jules/Cursor simultaneously | 60k+ repos in months; donated to Linux Foundation (AAIF, Dec 2025) |
| CLAUDE.md / GEMINI.md | repo + user | Anthropic / Google | their own products | de facto within each product; never cross-tool |
| design.md (Apr 2026) | repo | Google Labs (from Stitch) | CLI + agents reading it as a file | 5.2k stars in 72h; native cross-tool support still unconfirmed |
| humans.txt | website | community | nobody | ~2% adoption; free-form → no tooling possible |
| security.txt (RFC 9116, 2022) | website | researchers + IETF | scanners, some govts | 0.24% adoption despite RFC + government endorsement |
| Hermes `USER.md` / `SOUL.md` (2026) | user, per-tool | NousResearch | Hermes Agent only | validates the need; tool-specific, no visibility model |

## The gap

As of July 2026, **no cross-tool convention exists for a file describing the user** — searched extensively across proposals, HN, and GitHub. What exists is: per-tool global config files (`~/.claude/CLAUDE.md`, `~/.gemini/GEMINI.md`, `~/.codex/AGENTS.md`) that hold *instructions*, per-tool user-facts files (Hermes `USER.md`), agent-persona files (`SOUL.md` — who the *agent* is, not who the user is), and abandoned one-commit experiments. DOCUMENTS.md appears to be the first cross-tool, user-owned, safety-gated attempt.

## Six lessons, and what this spec does with them

**1. Consumers decide, not publishers.** llms.txt is the controlling case: massive publisher adoption, zero committed consumers, failure at its stated goal. robots.txt won in months because the people who wrote the spec and the people who wrote the crawlers were the same small community.
→ *DOCUMENTS.md's consumer exists on day one: the user's own agents, via a three-line pointer ([docs/adoption.md](adoption.md)). And the incentive asymmetry that killed llms.txt is structurally absent — the party who places the file and the party who benefits from agents reading it are the same person.*

**2. Formalization is a consequence of adoption, not a cause.** robots.txt got its RFC 28 years after it worked; security.txt got its RFC first and sits at 0.24%.
→ *Ship the convention, defer the standards body. The stated endgame (CONTRIBUTING.md) is neutral stewardship on the AGENTS.md → Agentic AI Foundation model, only after independent implementations exist.*

**3. Free-form formats die; over-formal formats stall.** humans.txt was unparseable by design, so no tooling could exist. The winners pair a tiny machine-readable core with free prose: AGENTS.md (plain Markdown + one location rule), design.md (YAML front matter + prose).
→ *Same shape here: front matter + section metadata lines are the parseable core; everything else is prose. Three visibility levels, not five — small vocabularies survive interop.*

**4. Tooling that is useful standalone drives adoption.** commitlint made Conventional Commits pay off individually; Mintlify's auto-generation created thousands of llms.txt files overnight; design.md shipped lint/diff/export/spec at launch.
→ *SPEC §9 reserves `lint` (with credential scanning), `export --max-visibility` (redacted copies safe for any chat tool — the visibility model turned into a feature), `build`, `diff`, and `spec` (print the spec into a prompt, design.md's trick).*

**5. Platform defaults are the endgame catalyst.** npm making SemVer the default, GitHub rendering EditorConfig, JetBrains building it in — each converted a convention into an unavoidable fact.
→ *The equivalent here: one agent product auto-reading `~/DOCUMENTS.md` natively. The vendor checklist in [docs/adoption.md](adoption.md) exists to make that a small, well-specified step.*

**6. Successful specs look the same.** Own domain with a canonical URL; the spec versioned like software with the version in the URL/file; RFC 2119 keywords (SemVer's discipline); an FAQ; translations (Conventional Commits: 29 languages); examples that are themselves conforming.
→ *This repo mirrors that anatomy: versioned SPEC with RFC 2119, FAQ.md, PHILOSOPHY.md (design.md's precedent), conforming examples, translations under `translations/`, and a domain on the `.md` ccTLD as the natural next step (the path agents.md proved).*

## The one honest structural risk

AGENTS.md spread through *shared repos* — every contributor saw the file, network effects were spatial. A personal file has no such surface: nobody browses your home directory. Its spread is tool-mediated (pointer snippets → vendor native support) and story-mediated ("my agent already knew which entity to invoice from"). That makes launch narrative and the vendor checklist more important here than they were for AGENTS.md — and it is why this repo over-invests in adoption docs relative to its size.
