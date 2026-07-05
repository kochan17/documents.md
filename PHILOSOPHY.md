# Philosophy

Why DOCUMENTS.md is shaped the way it is. The spec says *what*; this says *why*.

## You are the least documented dependency in the system

An agent working in your repository can read the documentation of every library you use — every function signature, every changelog, every migration guide. The one dependency it cannot look up is *you*. Which email account sends the invoice. Which legal entity issues it. Who "Gull" is. What "the sheet" means. Today agents resolve these the worst possible ways: they guess, they ask again, or they trust a vendor memory fragment of unknown freshness.

DOCUMENTS.md exists so that the user is documented the way everything else in the system already is.

## Pull, not push

The system prompt is for behavior. Reference material is for facts. Conflating them produces the worst of both: instruction files bloated with facts that are rarely relevant, and facts compressed into bullet fragments because prompt space is expensive.

A pull-based file inverts the economics. It is read when needed, so its length costs nothing when it isn't. That single property is what makes "completeness over brevity" possible — the same property that lets official documentation be thorough instead of terse.

The corollary: never inject the whole file everywhere. The moment a tool treats DOCUMENTS.md as a standing preamble, it has recreated the bloated-CLAUDE.md problem under a new name.

## Facts, not instructions

"Reply in Japanese" is an instruction. "Prefers replies in Japanese" is a fact. The difference looks cosmetic and isn't: instructions compete with each other and with the task; facts inform whatever instructions apply. DOCUMENTS.md holds facts. Behavior stays in the instruction files, where each tool already handles precedence and scoping.

## The file outlives the tools

Every vendor memory feature is a cache with someone else's eviction policy. The picture ChatGPT has of you, Claude has to rebuild, and Codex rebuilds differently — and none of it moves when you switch tools. A Markdown file in your home directory has none of these problems. It is inspectable, diffable, versionable, and portable, and it will still be readable by whatever replaces today's agents.

The design consequence: vendor memories should hold *pointers* to the profile, and the profile wins on conflict. Cache, not database.

## Completeness over brevity, structure over compression

The failure mode of a reference document is not being too long; it is a lookup that fails. So the format bans nothing by length and instead mandates navigability: nested headings, a table of contents past 200 lines, one fact in one place, a glossary for the jargon that agents would otherwise misread.

Write for a reader who arrives knowing nothing. Every agent does.

## Safety is part of the format, not an afterthought

A single file of durable personal facts is a concentration of risk, and pretending otherwise would be negligent. The format's answer is structural, not advisory: every section carries a visibility level; the default level already gates the machine boundary; `restricted` facts need per-occasion consent to appear in anything; credentials may never enter the file at all — only pointers to where they are kept.

This is also where the "official documentation" analogy is deliberately broken. Public docs are public. A person's documentation needs a middle layer — *readable by agents, gated at the boundary* — and that layer is the heart of this spec, not an accessory to it.

## The file grows through use

A miss is not a failure; it is the file telling you what to add. When an agent has to ask, the answer — with consent — flows back into the profile, and that question never needs asking again. A DOCUMENTS.md is never finished, only current: `last_verified` dates and a changelog make its freshness legible to every future reader.

## Conventions beat permission

Nobody licensed robots.txt, EditorConfig, or llms.txt into existence. A file convention needs no platform's blessing — it needs a name, a spec, tooling, and one working deployment. The filesystem is a permissionless protocol surface, and agents are, by construction, readers of files. DOCUMENTS.md is designed to work *today*, with a three-line pointer in whatever instruction file your agent already reads — and to deserve native support later.
