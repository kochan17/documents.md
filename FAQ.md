# FAQ

## Why not just put this in CLAUDE.md / AGENTS.md?

Those files are injected into every session, so they must stay short — Anthropic's own guidance is to keep CLAUDE.md lean and prune it like code. Facts about you are durable and cross-project but only *conditionally* relevant, which is exactly the profile of content that should be pulled on demand, not pushed into every prompt. Put a three-line pointer in your instruction file; put the facts here.

## How is this different from ChatGPT / Claude memory?

Vendor memory is per-tool, opaque, and non-portable: each product builds its own incomplete picture of you, and none of it moves when you switch tools. DOCUMENTS.md is one plain-text file you own, edit, version, and carry. The spec makes the relationship explicit: vendor memory should hold a *pointer* to the profile, and on conflict the profile wins (SPEC §7.3).

## How is this different from Hermes Agent's USER.md, or soul.md?

They are the closest neighbors, and different in kind. Hermes's `USER.md` lives under `~/.hermes/` and is read by one tool; it has no visibility model and no cross-tool contract. `SOUL.md`-style files describe *who the agent should be*, not who the user is. DOCUMENTS.md is tool-neutral, describes the user, and makes the safety model (visibility levels, no-secrets rule, external output gate) part of the format itself.

## Why the name DOCUMENTS.md and not USER.md / ME.md / PROFILE.md?

Because the file is more than a profile: it is the entity's *documentation* — facts, workflows, glossary, and a map of where the deeper documents live. "Documents" also reads correctly at organization scope, where "ME.md" would not. And the plural matters: it is the documentation *of* a set of documents and facts, not one document about one thing.

## Isn't a single file with my personal facts a privacy risk?

It concentrates what was already scattered across vendor memories you can't audit — and unlike them, it puts structural gates on the data: a conservative default level (`internal`), per-occasion confirmation before anything crosses the machine boundary, an absolute ban on credentials, and rules that prevent untrusted content from directing exfiltration (SPEC §7.6). Reference tooling adds visibility-filtered export, so what you paste into a third-party tool can be a redacted copy by construction.

## Can I put passwords or API keys in it?

No, never, at any visibility level. The file stores *pointers* to where secrets live ("GitHub token: in the OS keychain, entry X"), not the secrets. A conforming agent must refuse to write a credential into the profile even if you hand it one (SPEC §5.3, §7.4).

## How long should it be?

As long as it needs to be. The file is pull-based, so unread length costs nothing. What the spec regulates instead is *navigability*: well-nested headings, and a table of contents once you pass 200 lines. If a lookup can fail because something is missing, the file is too short; it is never too long.

## What language do I write it in?

Any. Japanese, English, mixed — agents handle all of them. Declare your primary language in the front matter (`language:`) and keep identifiers (emails, paths, codenames) as they are.

## How do agents find it?

The canonical location is `~/DOCUMENTS.md` (a symlink is fine), overridable with the `DOCUMENTS_MD` environment variable. Until tools support it natively, a pointer in the instruction file your agent already reads does the job — see [docs/adoption.md](docs/adoption.md) for copy-paste snippets for Claude Code, Codex, Gemini CLI, and Cursor.

## Does it work for a company, not just a person?

Yes. Set `entity.type: organization` and place the file at the root of the shared workspace: the company's entities, people, workflows, glossary, and document map, readable by every employee's agent. User-scope and organization-scope files answer different questions and don't shadow each other (SPEC §3.2).

## What's the relationship to MCP?

Complementary. An MCP server could *serve* a profile as a resource (and apply visibility filtering at the boundary), but the file remains the source of truth. MCP is transport; DOCUMENTS.md is content.

## Why Markdown and not JSON or a database?

Because the primary reader is a language model and the primary writer is you. Markdown is native to both, diffs cleanly, and needs no tooling to edit. The machine-critical parts — the format marker, entity identity, policies — live in YAML front matter; everything else is prose and tables, which is what agents are best at reading anyway.

## How do I keep it from going stale?

Three mechanisms: `last_verified` dates on sections make staleness visible; a `Changelog` section records what changed; and the write-back protocol (`agent_update: ask | allow | never`) lets agents fold newly learned facts back into the file with your consent — every miss makes the file better.

## Who controls this specification?

Right now, a single editor, which is how most successful conventions started (SemVer, Keep a Changelog, llms.txt). The spec is versioned like software, changes go through public issues and pull requests (see [CONTRIBUTING.md](CONTRIBUTING.md)), and the stated endgame is neutral stewardship once there are independent implementations — the path AGENTS.md took to the Linux Foundation's Agentic AI Foundation.
