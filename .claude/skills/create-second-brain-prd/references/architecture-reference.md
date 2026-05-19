# Second Brain Architecture Reference

This is the reference architecture for a fully-featured AI Second Brain built with Claude Code and the Claude Agent SDK. Use this as the blueprint when generating personalized PRDs.

## Core Components

### Memory Layer (Hot Context — Always Loaded)

This layer is the **working memory** of the agent. Every file here is small, curated, and injected into the conversation at session start by the SessionStart hook. Keep it concise — anything that grows unbounded belongs in the Knowledge Layer (Wiki), not here.

**Location: `~/.claude/SecondBrain/`** (user-global, cross-project, *never* in any project repo).

This is a deliberate architectural choice. The Memory Layer represents *you* — your voice, your platforms, your habits, your activity stream. It is identity-leaking by construction, so it lives outside any code repository where it could be accidentally committed. The agent reads it from `~/.claude/SecondBrain/` in every session regardless of which project's working directory it's invoked in.

```
~/.claude/SecondBrain/
  SOUL.md          ← Agent personality, behavioral rules, communication style, boundaries
  USER.md          ← User profile, account IDs, integration config, preferences, team info
  MEMORY.md        ← Key decisions, lessons learned, active projects, important facts (must stay concise — loaded into every conversation)
  HEARTBEAT.md     ← Checklist of what the heartbeat should monitor
  HABITS.md        ← Customizable pillars for daily improvement tracking (omitted if §4f = Disabled)
  daily/           ← Append-only timestamped logs (YYYY-MM-DD.md per day)
  drafts/
    active/        ← Pending reply drafts awaiting send
    sent/          ← Captured replies (used for voice-matching RAG)
    expired/       ← Drafts >24h old with no reply
  state/           ← Canonical state — losing this loses data
    heartbeat-state.json   ← Snapshot baselines for state diffing
    chat.db                ← SQLite — chat-interface session history (Phase 8, if enabled)
  .cache/          ← Derived data — regenerable from sources; safe to exclude from backups
    memory-index.db        ← SQLite + sqlite-vec — Memory Layer RAG index (Phase 4)
  .env             ← API tokens (Linear, Slack, Gmail OAuth, etc.) — gitignored by being outside any repo
```

**File-class rules** (apply throughout the architecture):
- `state/` = canonical, must be backed up (per §9 backup strategy)
- `.cache/` = derived from canonical sources, safe to exclude from backups to save space — the embedding pipeline rebuilds it from the markdown files
- The FastEmbed ONNX model cache stays at `~/.cache/fastembed/` (FastEmbed's default — shared across projects on the machine, ~80MB, no need to relocate)

Why local files: zero latency, no API auth, no rate limits, native LLM read/write.

**Cross-project memory in a single Memory Layer.** Some users work across multiple projects. Rather than partitioning Memory per project (which adds complexity for little gain), the conventions are:
- MEMORY.md has an `## Active projects` section listing each
- Daily-log entries tag the project they pertain to (`#project/<name>`)
- The agent filters by project tag when answering project-specific questions

The Knowledge Layer (Wiki) handles per-project knowledge separation on the synthesis side via its own domain folders — Memory doesn't need the same partitioning.

The boundary with the Knowledge Layer: if the LLM needs it *every* conversation to behave correctly, it lives here. If the LLM needs it *sometimes* to answer a specific question, it lives in the Wiki.

Obsidian (or any markdown viewer) can be pointed at `~/.claude/SecondBrain/` as a vault — the LLM is the primary editor, you read.

### Knowledge Layer (Wiki — Queried On Demand)

**Location: `<project>/Wiki/`** (always inside the project's working directory; the folder name is configurable per-project — defaults to `Wiki/`, but `docs/wiki/`, `.knowledge/`, etc. are valid).

The Wiki never has its own repo. It lives inside the project the agent is operating in. In personal mode the folder may be gitignored or committed at the user's discretion; in collaborative mode it is committed and the team shares it via the project repo.

A structured, interlinked collection of markdown files that sits between you and the raw sources. Unlike the Memory Layer, the Wiki is **not** injected into every conversation — it's a persistent repository that the agent navigates, reads from, and writes back to as needed. It can grow to hundreds of pages without bloating context.

When you add a new source, the LLM doesn't just index it for later retrieval. It reads it, extracts the key information, and integrates it into the existing wiki — updating entity pages, revising topic summaries, noting where new data contradicts old claims, strengthening or challenging the evolving synthesis. The knowledge is compiled once and then kept current, not re-derived on every query.

This is the key difference: the wiki is a persistent, compounding artifact. The cross-references are already there. The contradictions have already been flagged. The synthesis already reflects everything you've read. The wiki keeps getting richer with every source you add and every question you ask.

You never (or rarely) write the wiki yourself — the LLM writes and maintains all of it. You're in charge of sourcing, exploration, and asking the right questions. The LLM does all the grunt work — the summarizing, cross-referencing, filing, and bookkeeping that makes a knowledge base actually useful over time. In practice, I have the LLM agent open on one side and Obsidian open on the other. The LLM makes edits based on our conversation, and I browse the results in real time — following links, checking the graph view, reading the updated pages. Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase.

This can apply to a lot of different contexts. A few examples:

- Personal: tracking your own goals, health, psychology, self-improvement — filing journal entries, articles, podcast notes, and building up a structured picture of yourself over time.
- Research: going deep on a topic over weeks or months — reading papers, articles, reports, and incrementally building a comprehensive wiki with an evolving thesis.
- Reading a book: filing each chapter as you go, building out pages for characters, themes, plot threads, and how they connect. By the end you have a rich companion wiki. Think of fan wikis like Tolkien Gateway — thousands of interlinked pages covering characters, places, events, languages, built by a community of volunteers over years. You could build something like that personally as you read, with the LLM doing all the cross-referencing and maintenance.
- Business/team: an internal wiki maintained by LLMs, fed by Slack threads, meeting transcripts, project documents, customer calls. Possibly with humans in the loop reviewing updates. The wiki stays current because the LLM does the maintenance that no one on the team wants to do.
- Competitive analysis, due diligence, trip planning, course notes, hobby deep-dives — anything where you're accumulating knowledge over time and want it organized rather than scattered.

#### Architecture
There are three sub-layers within the Knowledge Layer:

Raw sources — your curated collection of source documents. Articles, papers, images, data files. These are immutable — the LLM reads from them but never modifies them. This is your source of truth.

The wiki — a directory of LLM-generated markdown files. Summaries, entity pages, concept pages, comparisons, an overview, a synthesis. The LLM owns this layer entirely. It creates pages, updates them when new sources arrive, maintains cross-references, and keeps everything consistent. You read it; the LLM writes it.

The schema — `<wiki-folder>/_schema.md`. This file tells the LLM how the wiki is structured, what the conventions are, and what workflows to follow when ingesting sources, answering questions, or maintaining the wiki. It is the key configuration file — what makes the LLM a disciplined wiki maintainer rather than a generic chatbot. You and the LLM co-evolve it over time as you figure out what works for your domain.

**Why `_schema.md`, not `CLAUDE.md` or `AGENTS.md`.** Those filenames are reserved by the agent harness for auto-loaded *project* instructions (Claude Code, Codex/Aider respectively). A wiki schema is the opposite of that — it's reference material read **on demand** when the agent is ingesting / filing / navigating, not prepended to every session. Naming it `CLAUDE.md` invites two failures: (1) future Claude Code versions that walk subdirectories would silently inflate every session by ~30 KB, and (2) even today, human readers see `Wiki/CLAUDE.md` and reasonably assume it's the project instructions, which it isn't. The `_` prefix groups it with the wiki's other meta files (`_index.md`, `_review_queue.md`, `_lint_report.md`, `_audit_report.md`).

**Migration for wikis generated before this rename.** If you already have `<wiki-folder>/CLAUDE.md`, three steps:

```bash
# 1. Rename the file
git mv <wiki-folder>/CLAUDE.md <wiki-folder>/_schema.md

# 2. Fix any [[wiki-links]] pointing at the old name
#    (sed is fine — these links are mechanical)
find <wiki-folder> -name '*.md' -exec sed -i '' \
  -e 's/\[\[CLAUDE\.md\]\]/[[_schema.md]]/g' \
  -e 's/\[\[CLAUDE\]\]/[[_schema]]/g' {} +

# 3. Log the schema change so future readers know why the name moved
echo "$(date +%F)  schema: renamed CLAUDE.md → _schema.md (avoid collision with Claude Code's auto-loaded project file)" \
  >> <wiki-folder>/log.md
```

The agent's `/wiki-query` and `/wiki-ingest` skills should also be updated to reference `_schema.md` if they were generated before the rename (Phase 6 of the PRD).

#### Layout — domain folders + tags

The wiki is multi-purpose by default. Most users want at least two of: project knowledge, personal/self-improvement, research, reading companion. The clean way to support that is **one wiki, organized by domain**, not multiple wikis.

Recommended structure:

```
Wiki/
  _schema.md                ← the schema (queried on demand; named with _ to avoid collision with the auto-loaded CLAUDE.md / AGENTS.md project file)
  index.md                  ← top-level index (categories + pointers)
  log.md                    ← chronological append-only log
  _lint_report.md           ← linter output
  _audit_report.md          ← auditor output
  raw_sources/              ← immutable source documents
  <domain-A>/               ← e.g. work/, research/, personal/
    _index.md               ← domain index (entities + concepts + sources)
    entities/
    concepts/
    sources/
  <domain-B>/
    _index.md
    entities/
    concepts/
    sources/
  contradictions/           ← unresolved conflicts awaiting your adjudication
```

Two organizing axes:
- **Folders = domain**. Hard partition. A page lives in exactly one domain folder. The folder hierarchy is mirrored by the index hierarchy (one `_index.md` per domain).
- **Tags = cross-cutting**. Soft partition. A page in `work/entities/postgres.md` can carry `#technique #database` so it surfaces in cross-domain queries about techniques or databases. Tags are controlled-vocabulary (defined in the schema), not free-form — the linter rejects unknown tags.

This gives you the partitioning benefits of separate wikis without the duplication costs (one schema, one git history, one ingest workflow, one log).

#### Operations
Ingest. You drop a new source into the raw collection and tell the LLM to process it. An example flow: the LLM reads the source, discusses key takeaways with you, writes a summary page in the wiki, updates the index, updates relevant entity and concept pages across the wiki, and appends an entry to the log. A single source might touch 10-15 wiki pages. Personally I prefer to ingest sources one at a time and stay involved — I read the summaries, check the updates, and guide the LLM on what to emphasize. But you could also batch-ingest many sources at once with less supervision. It's up to you to develop the workflow that fits your style and document it in the schema for future sessions.


#### Indexing and logging
Two special files help the LLM (and you) navigate the wiki as it grows. They serve different purposes:

`index.md` is content-oriented. It's a catalog of everything in the wiki — each page listed with a link, a one-line summary, and optionally metadata like date or source count. Organized by category (entities, concepts, sources, etc.). The LLM updates it on every ingest. When answering a query, the LLM reads the index first to find relevant pages, then drills into them. This works surprisingly well at moderate scale (~100 sources, ~hundreds of pages) and avoids the need for embedding-based RAG infrastructure.

`log.md` is chronological. It's an append-only record of what happened and when — ingests, queries, lint passes. A useful tip: if each entry starts with a consistent prefix (e.g. `## [2026-04-02] ingest | Article Title`), the log becomes parseable with simple unix tools — `grep "^## \[" log.md | tail -5` gives you the last 5 entries. The log gives you a timeline of the wiki's evolution and helps the LLM understand what's been done recently.

#### Index loading (how the agent actually finds the wiki)

The Wiki is pull-not-push: nothing about it goes into the conversation at session start. The agent must learn *when* and *how* to consult it. Three mechanisms cooperate:

1. **Passive awareness via SOUL.md**: A short paragraph in SOUL.md tells the agent the Wiki exists, where `index.md` lives relative to the current working directory (typically `<cwd>/Wiki/index.md`, or the custom folder from Section 8b), and the rule for consulting it — typically "before answering any question whose answer is likely to live in accumulated knowledge rather than hot memory, read the wiki index first." This is what makes the agent reach for the wiki without being told to. The Memory and Wiki layers live in different filesystem locations (`~/.claude/SecondBrain/` and `<cwd>/Wiki/` respectively), but the agent reads both via absolute paths in the same session — no special mounting or sync is needed. When the agent changes project (different `<cwd>`), it automatically targets that project's wiki without any reconfiguration.

2. **The index as the only mandatory read**: `index.md` is the single entry point. From it the agent picks 1–3 candidate pages, reads those, and only follows wiki-links if the candidates point elsewhere. Cap total pages read per query at ~5–7 to keep the context window healthy. The schema documents this cap so the discipline survives across sessions.

3. **Scale escalation — hierarchical indexes**: a flat `index.md` works up to ~200 pages. Past that, it becomes too large to load fully every time. Switch to a two-tier structure: top-level `index.md` lists only categories with page counts and a pointer to per-category `_index.md` files (e.g. `entities/_index.md`, `concepts/_index.md`). The agent reads the top index, picks a category, reads that category's index, then picks pages. The wiki linter flags when `index.md` exceeds the size threshold so you know it's time to migrate.

If the wiki ever outgrows even hierarchical navigation (thousands of pages, or queries that need to span many categories), layer Memory Search's hybrid RAG pipeline over the Wiki directory as a fallback retrieval path. Start without it.

#### Schema disciplines

These rules belong in the wiki's `_schema.md`. They are what turn a directory of markdown into a disciplined knowledge base.

- **Source provenance**: every non-trivial claim cites the source it came from, using a stable convention (e.g. `[source: 2026-04-pglatency-article#section-3]`). Uncited claims are linter-flagged. This makes "where did we get that?" answerable in seconds.
- **Contradiction handling**: when a new source contradicts existing content, the LLM does *not* silently overwrite. It records both, dated, in a `## Contradictions` section on the affected page (or a dedicated note in `Wiki/contradictions/`), and surfaces the conflict in the next ingest summary. You adjudicate; the wiki preserves both views until you do.
- **Page lifecycle in frontmatter**: every page has `status: draft | stable | deprecated`. Drafts are working notes; stable pages can be cited confidently; deprecated pages stay (for history) but the agent treats them as untrustworthy when synthesizing.
- **Stable page IDs**: page filenames are slugified once and never renamed; the display title can change but the slug doesn't. Cross-links use slugs. This prevents wiki rot when titles get tweaked.
- **Git as audit trail**: the wiki lives in a git repo. Each ingest produces one commit with a structured message (`wiki: ingest <type>/<slug>`, `wiki: file <slug>`, or `wiki: schema — <change>`). Reviewing what changed is `git diff`; rolling back a bad ingest is `git revert`. The log.md entry references the commit hash.
- **`log.md` entry format** (mechanical, greppable):
  ```
  ## [YYYY-MM-DD] <type> | <Title>

  <2–4 line summary>
  Pages touched: [[slug-1]], [[slug-2]], ...
  Commit: <sha>
  ```
  The `<type>` is one of a fixed vocabulary: **`ingest`** (per-source-type subdivisions in §Ingest workflows), **`wiki-file`** (write-back of an in-session synthesis), **`lint`** (notable lint-report findings worth a narrative), **`audit`** (notable audit findings), **`contradiction-resolved`** (an adjudication), **`seed`** (initial scaffolding), **`schema-change`** (a co-evolution edit to `_schema.md`). Greppable: `grep "^## \[" log.md | tail -10` gives recent activity. The fixed format is what makes `log.md` parseable by reviewers without an LLM in the loop.
- **Write-back as a first-class operation**: high-effort answers the agent produces (comparisons, syntheses, analyses) can be filed as new wiki pages via an explicit `/wiki-file` skill. This is how exploration compounds — without it, the wiki only grows when you ingest external sources.
- **Per-source-type sub-workflows — five-element template**. §7d (source types) typically has multiple checks (papers ≠ Slack threads ≠ PRs ≠ podcast transcripts). For each checked source type, the schema emits one sub-workflow following this exact template, so the agent has a copy-pasteable contract per type:
  - **Raw location**: where the verbatim source lands under `raw_sources/`, with a stable slug convention (e.g. `raw_sources/articles/YYYY-MM-DD-<slug>.md`, `raw_sources/threads/YYYY-MM-DD-<channel>-<topic>.md`, `raw_sources/prs/<num>-<slug>.md`)
  - **Entities updated**: which pages this source type usually touches (articles typically augment `concepts/*`; PRs typically touch `entities/*` and create `decisions/*`; Slack threads may also touch `team/<person>.md`)
  - **Tags applied**: the controlled-vocabulary tags that fire for this source type (e.g. `#team-internal` is default for threads; `#decision` is default for PRs that represent architectural calls)
  - **Log entry**: the `## [YYYY-MM-DD] ingest | <type> | <Title>` line that goes into `log.md`, with the per-type metadata bullet list (URL, participants, PR number, etc.)
  - **Commit message**: `wiki: ingest <type>/<slug>` (subtype prefix matches the `raw_sources/<subtype>/` folder name)

  Codify this template once in the schema, then expand it inline for each §7d source type the user checked. Don't write source-type-specific narrative prose — fill in the five fields.
- **Trivia exemption from provenance**: not every claim needs `[source: ...]`. Things stated in `AGENTS.md` / `CLAUDE.md` / `docker-compose.yml` (or whatever the project's authoritative description file is) are trivial and don't require citation in the wiki. Examples: "Python is 3.13", "FastAPI is the API service", "alembic migrations live under `alembic/versions/`". The rule of thumb: if it's in the auto-loaded project file, the agent already knows it — citing it adds noise. The schema names the project's authoritative files explicitly so the rule is mechanical.
- **Obsidian-compatible markdown** (the wiki should render natively in Obsidian even though the LLM is the primary editor):
  - **Wiki-links use `[[slug]]` syntax**, not standard markdown `[text](path)` links. Obsidian's graph view, backlinks, and quick-switcher all key off `[[]]`. The agent uses `[[]]` for every internal reference; standard markdown links are reserved for external URLs.
  - **YAML frontmatter as structured properties** (Obsidian renders these as a panel above the page). Standard frontmatter for every page: `title`, `aliases` (other names this page is known by), `status: draft | stable | deprecated`, `tags`, `sources` (list of citations), `created`, `updated`.
  - **Controlled tag vocabulary**: tags are defined in the schema, not free-form. Common patterns: `type/entity`, `type/concept`, `type/source`, plus domain-specific cross-cutters (`#technique`, `#decision`, `#open-question`). The linter rejects tags not in the vocabulary — this prevents the slow tag-rot that kills most personal wikis.
  - **Aliases** in frontmatter let the same concept have multiple names without duplicate pages. The agent resolves aliases when navigating.
  - **Embeds** (`![[other-page]]`) are allowed for transcluding shared content (e.g. a "shared definitions" block) but discouraged elsewhere — overusing embeds defeats the point of having dedicated pages.


### Collaboration Mode (Single-User vs Team)

The Second Brain defaults to single-user / private. Some users — especially developer teams — want to share parts of the system. The architecture supports this *per layer*, with strong defaults that keep personal context private.

#### Two-location model (already enforced by the layer locations)

This isn't an opt-in feature — it's how the layers are already laid out:

- **Memory Layer**: `~/.claude/SecondBrain/` — *structurally* outside any project repo. Cannot be accidentally committed to a shared codebase. Personal-only by construction; there is no toggle.
- **Knowledge Layer (Wiki)**: `<project>/Wiki/` (or the per-project custom folder) — inside the project working directory. In personal mode the user may gitignore it or commit it locally. In **collaborative mode** it is committed to the project repo and shared with the team.

Collaboration mode therefore changes one thing only: whether the wiki folder is committed and reviewed by teammates. Everything else falls out of the existing layer layout.

#### What can be shared

Only the Wiki. The Memory Layer's location at `~/.claude/SecondBrain/` makes sharing it impossible without explicit user action — there is no "share Memory Layer" toggle to misconfigure. This is intentional.

For team-shared integration context (e.g. mapping Linear project IDs to friendly names), use the wiki: file a `team/concepts/linear-projects.md` page rather than putting that mapping in USER.md.

#### Collision avoidance

The shared wiki is a git repo, so existing git tooling does most of the work. Two policies the schema declares:

- **Strict (PR-gated)**: every ingest happens on a branch, a PR is opened with the touched pages summarized in the body, a human reviewer merges. Recommended for teams >3 people, regulated environments, or wikis where editorial quality matters.
- **Optimistic (direct-to-main)**: agents commit directly. Append-only `log.md` always merges cleanly. `index.md` conflicts auto-resolve via section ordering (the schema fixes a canonical order). Entity-page conflicts spawn a `contradictions/` entry with both versions. Reviewers audit `log.md` periodically. Faster for small trusted teams.

**Soft mutex — `<wiki-folder>/.ingest-lock`.** A single ingest can take 10+ minutes end-to-end (raw capture → discussion with the user → multi-page edits → commit), so concurrent ingests are a real failure mode — even in single-user mode if the user opens two sessions, and especially in collaborative mode. The lock is a tiny gitignored file:

```
<wiki-folder>/.ingest-lock         # contents: <session-id> <ISO-timestamp>
```

Convention:
- The `/wiki-ingest` skill writes the lock as the **second** step (right after receiving the source, before any raw capture).
- Another agent that finds a lock younger than 30 minutes **aborts** and tells the user another ingest is in flight.
- A lock older than 30 minutes is assumed to be from a crashed ingest and is overwritten.
- The lock is deleted as the **last** step of a successful ingest, before commit.
- The wiki linter clears stale locks as part of its nightly pass.
- `.ingest-lock` is in the wiki's local `.gitignore` — it never reaches the shared repo.

#### Personal-info pre-commit lint (defense in depth)

The Memory Layer's location already prevents the worst class of leak (USER.md going public). But the LLM may still write a personal email, an absolute path, or a token into a wiki page. For shared-wiki mode, a pre-commit hook scans staged content for these patterns before allowing the commit.

**Scope depends on where the shared wiki repo lives.** The §8d question is two-axis, not one:

- **Private to the team** (the project repo is private on GitHub/GitLab/internal — most engineering teams): scope the lint **narrowly to credentials only** — GitHub PATs (`ghp_`, `github_pat_`), Anthropic keys (`sk-ant-`), Slack tokens (`xox[abp]-`), Linear API keys (`lin_api_`), Google service-account JSON markers, AWS access keys (`AKIA…`), Supabase keys. **Don't** block emails, internal IPs, hostnames, filesystem paths, database names, or teammate names — those are normal team artifacts that appear in thread captures and PR descriptions, and blocking them creates more friction than safety. The narrow scope is a real-world finding: implementations that started with the broad scope ended up bypassing the hook for legitimate commits, which is worse than no hook at all.
- **Public to the world** (the wiki is in a public repo, or could become one): scope the lint **broadly** — credentials *and* emails, absolute filesystem paths (`/Users/<you>/...`, `/home/<you>/...`), internal IP ranges (10.x, 172.16–31.x, 192.168.x), and team-defined PII patterns. The cost-of-friction tradeoff flips: a false positive on `john@company.com` is cheaper than leaking it to scrapers.

The schema declares the chosen scope explicitly and the hook's regex list matches that declaration. If the user broadens or narrows it later, that's a schema change (co-evolution) and the hook regex updates in the same commit.

If any match: commit blocked, the user reviews. This is a backstop, not a primary safety mechanism — the schema also instructs the LLM to write shared pages in role-based language ("the on-call engineer", "the project lead") rather than personal names where appropriate.

#### Per-user annotations on shared pages

Users can have private thoughts on a shared page via `Wiki/_annotations/<username>/<page-slug>.md`. The user's local agent reads these alongside the shared page when answering questions; they live in `.gitignore` and never reach the shared repo. This is what makes collaborative mode tolerable for opinionated users — you can disagree with the team's view on `[[postgres]]` without polluting the canonical page.

#### Schema variants

A shared wiki uses a stricter schema with explicit in-band signals for "who wrote this" and "has anyone reviewed it":

- **Ingest workflow includes the review step** — strict mode = PR-gated (§8c); optimistic mode = direct-to-main with audit-after.
- **`author_agent_for: <username>` frontmatter key** — present on agent-authored pages, omitted on hand-edited ones. When multiple agents edit one page, the most recent agent overwrites the value; git log is the source of truth for full authorship history. This key lets the auditor filter "pages no human has touched yet" without parsing commit metadata.
- **`#draft-pending-review` tag (paired with `status: draft`)** — collaborative-mode signal that "an agent filed this page but no human has reviewed it." Agents apply this tag when filing under any condition where reasonable uncertainty exists (single-source claim, low-confidence synthesis). A human teammate drops the tag during review. The tag is **two-axis with `status`**: `status` tracks page maturity (draft → stable → deprecated); `#draft-pending-review` tracks human-attention state. Both can be true at once and the reviewer queue is `tags: contains #draft-pending-review`.
- **Role-based language by default**: "the on-call engineer", "the project lead", "the dispatcher maintainer" — personal names appear on `team/<person>.md` pages and in `log.md` entries, not in entity/concept bodies. Makes pages durable across team-member turnover.
- **Tag vocabulary includes** `#team-internal` (sensitive to the team but the repo is private), `#draft-pending-review` (described above), `#harness` (concerns the agent harness itself: hooks, settings, skills, MCPs — useful default for users whose Top Tasks or Memory Categories touch tooling improvements).

### Hooks (Context Persistence)
Three lifecycle hooks in `.claude/hooks/`:
- **SessionStart** (`session-start-context.py`): Reads `~/.claude/SecondBrain/SOUL.md` + `USER.md` + `MEMORY.md` + recent daily logs → injects into conversation context. **Does not** load the Wiki — the Wiki at `<cwd>/Wiki/` is accessed on demand via its `index.md` to keep the context window small. Reading from `~/.claude/` rather than the project means the hook works identically across every project.
- **PreCompact** (`pre-compact-flush.py`): Before auto-compaction, reads JSONL transcript → extracts key decisions/facts → appends to daily log
- **SessionEnd** (`session-end-flush.py`): On session end, saves conversation context to daily log
- Configured in `.claude/settings.json`

### Search & Retrieval

Two complementary retrieval strategies, one per layer. They are *not* alternatives — they serve different content, answer different question types, and run different pipelines.

#### When to use which — decision rule for the agent

This decision belongs in SOUL.md so the agent applies it automatically:

| Question type | Example | Use |
|---|---|---|
| Episodic / temporal | "When did we decide on FastEmbed?" "What was discussed last Tuesday?" | Memory Search (RAG) |
| Semantic / conceptual | "What do we know about FastEmbed?" "How does our auth flow work?" | Wiki Navigation (Index) |
| Both | "What's the history of our auth decisions, and what's the current design?" | Memory Search first (to surface the timeline), then Wiki Navigation (to ground current state) |

They are **not redundant**: memory captures the unedited stream (daily logs, MEMORY.md, drafts); the wiki captures the synthesized current view. A fact may exist in both — once as a raw observation, once as a curated claim — and that is by design.

They are **not interchangeable**: indexing the wiki in the RAG pipeline is a category error. Chunking entity pages and retrieving by cosine similarity throws away the cross-link structure and curated indexing the wiki spent effort building. Only consider RAG-over-wiki as a *fallback* once the wiki grows past hierarchical-index scale (thousands of pages).

#### Cross-layer bridges

The two layers shouldn't run in parallel ignoring each other. Three bridges make them feel like one system:

1. **The `/recall <topic>` skill** — a unified retrieval entry point. Instead of asking the agent to choose between RAG and Index per question, `/recall` hits both: Memory Search for recent activity / temporal context, Wiki Navigation for synthesized current state. It returns a merged view (`## What we currently believe (wiki)` + `## Recent mentions (daily logs)`) and flags gaps (e.g. "5 daily-log mentions but no wiki page — candidate for `/wiki-file`").

2. **Daily reflection → wiki suggestion queue** — `memory_reflect.py` already promotes important daily-log items to MEMORY.md. Extend it: when reflection finds a fact that's wiki-worthy (a decision, a synthesizable insight, a recurring entity not yet paged), append a candidate entry to `Wiki/_review_queue.md`. The user reviews the queue and decides whether to run `/wiki-file` or `/wiki-ingest`. The wiki is never auto-edited from daily logs — synthesis stays curated.

3. **Tag-bridge between layers** — daily logs can use the wiki's controlled tag vocabulary (`#postgres`, `#decision`, `#technique`). When a daily-log entry mentions `[[postgres]]` or `#postgres`, the linter surfaces it on the wiki's `[[postgres]]` page under an auto-maintained `## Recent activity` section (pointers to daily-log entries, not content copies). This gives the wiki "freshness" without violating its curated authorship.

The principle: the wiki is the slow, curated, semantic layer; memory is the fast, raw, episodic layer; bridges promote signal upward (memory → wiki) explicitly and never auto-overwrite curated content.

#### Memory Search (Hybrid RAG over Memory Layer)
Used for unstructured, time-stamped content: daily logs, MEMORY.md, drafts. Embeddings make sense here because the content is heterogeneous and not pre-organized.

Pipeline: Markdown files → chunking (~400 tokens, overlapping) → FastEmbed ONNX (all-MiniLM-L6-v2, 384-dim) → index → hybrid merge (0.7 vector + 0.3 keyword)
- **SQLite**: sqlite-vec for vectors, FTS5 for keywords
- **Postgres**: pgvector for vectors, tsvector+GIN for keywords
- Key files: `db.py` (abstraction), `embeddings.py`, `memory_index.py`, `memory_search.py`
- **Index DB location**: `~/.claude/SecondBrain/.cache/memory-index.db` (SQLite + sqlite-vec). The `.cache/` location is deliberate — it's a derived artifact, regenerable from the markdown files, and can be excluded from backups.
- **Embedding model cache**: `~/.cache/fastembed/` (FastEmbed's default; OS-level shared cache, ~80MB)
- Incremental: only changed files re-indexed (by mtime)
- Scope: paths under `~/.claude/SecondBrain/` *excluding* `.cache/`, `state/`, and `.env`

#### Wiki Navigation (Index-Driven Traversal over Knowledge Layer)
Used for structured, curated content: the Wiki's entity pages, concept pages, summaries. Because the Wiki maintains its own structure (`index.md` + cross-links), embeddings are unnecessary at moderate scale (~hundreds of pages).

Flow: read `Wiki/index.md` → identify candidate pages → read those pages → follow cross-links as needed → synthesize an answer with citations. Answers can take different forms — a markdown page, a comparison table, a slide deck (Marp), a chart, a canvas.

The important insight: good answers can be filed back into the wiki as new pages. A comparison you asked for, an analysis, a connection you discovered — these are valuable and shouldn't disappear into chat history. Explorations compound in the knowledge base just like ingested sources do.

Optional escalation: if the Wiki grows past the index-navigation sweet spot, layer Memory Search's hybrid RAG pipeline over the Wiki directory as a fallback. Start without it — most users won't need it.

### Integrations (Platform Connections)
Pattern: Each integration is a Python module in `.claude/scripts/integrations/`. Sometimes, you can use an MCP auth server or CLI tool to build the integration (for example, Slack or Linear can be used from official MCPs, GitHub has the GH CLI). If these tools are already available, use them.
When using Python modules:
- Data model (dataclass) → Auth function → Query functions → Context formatter → CLI
- Registry (`registry.py`): Tracks available integrations, checks which are enabled
- CLI wrapper (`query.py`): Unified interface — `query.py gmail list`, `query.py asana overdue`
- Auth: Google OAuth2 (shared token) or API tokens in `.env`
- Template: `integration_template.py` — copy, rename, fill in TODOs
- LLM never sees API tokens — Python handles auth, passes only data

### Skills (Extensible Capabilities)
Modular packages at `.claude/skills/*/SKILL.md`:
- **SKILL.md**: YAML frontmatter (name, description) + markdown instructions
- **scripts/**: Executable code for deterministic tasks
- **references/**: Documentation loaded on demand
- **assets/**: Files used in output (templates, images)
- Progressive disclosure: metadata always loaded (~100 words), body on trigger, resources on demand
- Invoked via `/skill-name` or automatically by the agent

### Heartbeat (Proactive Monitoring)
Scheduled script at `.claude/scripts/heartbeat.py`:
- Runs every 30 minutes during active hours
- Python gathers data from all integrations BEFORE invoking Claude
- Claude Agent SDK reasons over pre-loaded context → decides what needs attention
- Notifications: Windows Toast / macOS osascript / Linux notify-send + Slack
- State diffing: build_snapshot() → diff_snapshot() → only notify on changes
- Cost: ~$0.05/run (vs $0.38 with MCP tool calls)
- State: `~/.claude/SecondBrain/state/heartbeat-state.json`

### Wiki Maintenance (Two-Tier: Lint + Audit)

Wiki health has two failure modes — structural (broken links, orphans, missing frontmatter) and semantic (contradictions, stale claims, knowledge gaps). They cost very different amounts to detect, so they're handled by two separate jobs.

#### `wiki_lint.py` — deterministic, cheap, frequent
- **When**: post-ingest (runs immediately after every ingest, surfacing issues while context is fresh) + nightly full pass
- **How**: pure Python, no LLM calls. Parses every page, builds the wiki-link graph, validates frontmatter
- **Checks**:
  - **Structural**: orphan pages (no inbound links from `index.md` or other pages), dangling `[[wiki-links]]` (target slug doesn't exist), missing or malformed frontmatter, naming-convention violations (slugs not matching convention), `index.md` size approaching the hierarchical-migration threshold
  - **Layout**: pages in the wrong domain folder relative to their frontmatter (e.g. `tags: [domain/work]` but file lives under `personal/`), pages missing their per-domain `_index.md` entry
  - **Obsidian compatibility**: pages using markdown links `[text](path)` where they should use `[[wiki-links]]`, frontmatter missing required properties (`status`, `tags`)
  - **Controlled vocabulary**: tags not in the schema's allowed list (catches free-form tag-rot)
  - **Provenance**: uncited claims (sections flagged with a `[needs-source]` marker), citations referencing sources not in `raw_sources/`
- **Output**: writes a report to `Wiki/_lint_report.md`. Does **not** modify pages. The agent reads the report and proposes fixes; the user approves
- **Cost**: effectively free — runs in seconds, no API spend

#### `wiki_audit.py` — LLM-based, expensive, sampled
- **When**: weekly (or on-demand via a `/wiki-audit` skill)
- **How**: samples a rotating subset of pages (e.g. one category per run, or 20 random pages) rather than the whole wiki — a full-wiki audit on hundreds of pages is expensive and produces noisy output
- **Checks**: contradictions between pages, claims that newer sources have superseded, important concepts mentioned-but-not-paged, missing cross-references the linter can't infer (semantic, not structural), suggestions for new questions/sources to pursue
- **Output**: writes a report to `Wiki/_audit_report.md`. Does **not** modify pages. The user reviews and decides which suggestions to act on
- **Cost**: bounded by the sampling strategy. Aim for under ~$0.50/audit by capping pages-read-per-run

#### Schema co-evolution
When the linter or auditor repeatedly flags the same class of issue, the right fix is usually a schema change (a new convention, a new required field, a new ingest step). Document this loop: lint catches → user observes pattern → schema updates → future ingests prevent the issue. The wiki schema is supposed to drift; that's how the system improves.

**Mechanical trigger** (the schema must declare this explicitly so it's not a vibes call): when the linter flags the same class of issue across **3+ pages within a 7-day window**, surface it in the next audit as a co-evolution candidate. Examples that historically warranted schema changes:

- Pages about hooks/skills/settings kept failing the controlled-tag-vocabulary check → schema added `#harness` as a permitted tag.
- `#type/concept` pages with empty `sources:` (pure syntheses) kept failing the "every page must cite a source" rule → schema relaxed the rule: empty `sources:` allowed on concept pages, linter warns instead of rejecting.

**What is NOT open to schema co-evolution** (the schema declares these as immutable):

- The two-layer split (Memory at `~/.claude/SecondBrain/`, Wiki at `<project>/<wiki-folder>/`). Architectural, not editorial.
- The `[[slug]]` wiki-link convention. Obsidian compatibility is a hard requirement; breaking it loses graph view, backlinks, and quick-switcher.
- The pull-not-push retrieval discipline (index-first, ~5–7 page cap). The performance and context-budget story depends on it.
- The schema-file name (`_schema.md`). Don't rename to `CLAUDE.md` / `AGENTS.md` even via co-evolution — the collision rationale (auto-load semantics) does not change.

Listing these immutables in the schema short-circuits debates and saves churn.

### Daily Reflection (Memory Curation)
Scheduled script at `.claude/scripts/memory_reflect.py`:
- Runs daily at 10 AM
- Reviews yesterday's daily log
- **Two outputs**:
  - Promotes important items (decisions, lessons, facts) to **MEMORY.md** — the hot-context working memory
  - Appends wiki-worthy items (synthesizable insights, recurring entities, decisions deserving a permanent page) to **`Wiki/_review_queue.md`** as candidates. The wiki is never auto-edited; the user reviews the queue and runs `/wiki-file` or `/wiki-ingest` to commit anything.
- Mirrors human memory: short-term experiences → consolidation → long-term storage. The two outputs map cleanly: MEMORY.md = short-term recall, wiki = long-term knowledge.

### Habits Tracking
File at `Dynamous/Memory/HABITS.md`:
- 3-5 customizable "pillars" representing areas of daily improvement (e.g., main project, community, relationships, health, side project)
- Each pillar has auto-detection rules: objective achievements can be auto-checked by the heartbeat, personal/relational pillars require self-reporting
- Daily reset: heartbeat archives yesterday's checklist to a History section and creates a fresh checklist each morning
- Heartbeat integration: suggests specific actions for unchecked pillars using calendar/tasks/email context, nudges late in the day if pillars are still unchecked
- Inspired by James Clear's Atomic Habits - the goal is one intentional improvement per day per pillar

### Draft Management (Email/Message Drafting)
Lifecycle system for auto-generated reply drafts:
- **Active** (`Dynamous/Memory/drafts/active/`): Heartbeat scans emails, community posts, and DMs that need a reply, then generates a draft in the user's voice
- **Sent** (`Dynamous/Memory/drafts/sent/`): When the user replies on the actual platform, the heartbeat captures their real reply text (not the draft) and moves the file here
- **Expired** (`Dynamous/Memory/drafts/expired/`): Drafts older than 24 hours with no reply get moved here automatically
- **Voice-matching via RAG**: When drafting new replies, search `drafts/sent/` with `memory_search.py --path-prefix drafts/sent` to find similar past replies and match the user's tone
- **File format**: `YYYY-MM-DD_<type>_<slugified-name>.md` with YAML frontmatter (type, source_id, recipient, subject, context, created, status) + Original Message section + Draft Reply section
- Drafting criteria defined in USER.md (what to draft, what to skip)

### Chat Interface (Conversational Access)
Located at `.claude/chat/`:
- Slack DM or @mention → platform-agnostic message → Agent SDK conversation → response
- Each thread = separate persistent conversation (survives restarts)
- PlatformAdapter protocol: SlackAdapter today, extensible to Discord/Teams
- Session store: SQLite database at `~/.claude/SecondBrain/state/chat.db` (canonical conversation history — back this up)
- Socket Mode: outbound WebSocket, no public URL needed

### Security (Three Layers)
1. **Sanitize** (`sanitize.py`): Pattern detection → markdown escaping → XML trust boundaries for all external text
2. **Guardrails** (`shared.py`): Deterministic pre-check (dangerous command patterns) + LLM evaluation (pass/fail/suspicious)
3. **API Key Isolation**: Python CLI wrapper handles auth, LLM only sees data — never tokens

### Infrastructure
- **Local (Windows/Mac/Linux)**: SQLite + sqlite-vec, FTS5, OS scheduler, ~80MB model cache
- **VPS (Linux, optional)**: Postgres + pgvector, tsvector + GIN, systemd timers, headless OAuth
- **Vault Sync**: git-sync (2-min intervals) between local ↔ VPS
- **Cost**: Claude Max ~$100/mo + VPS $5-24/mo + Obsidian (free) ≈ $105-128/mo

## Key Design Principles
1. **Local files are king** — Zero latency, no API auth, no rate limits
2. **Deterministic + LLM hybrid** — Python gathers data, Claude reasons
3. **Security-first** — Read-only by default, API key isolation, sanitize everything
4. **Evolve, don't over-engineer** — Start simple, add capabilities as trust grows
5. **Everything is a file** — Markdown for memory, Python for logic, JSON for state
