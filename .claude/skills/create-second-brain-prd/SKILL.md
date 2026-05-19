---
name: create-second-brain-prd
description: Generate a personalized Second Brain PRD from a completed requirements template. Use when the user has filled out my-second-brain-requirements.md and wants to generate their build plan. Triggers on "create my second brain PRD", "generate my PRD", "build my second brain plan", "/create-second-brain-prd", or after completing the requirements template.
argument-hint: <path-to-requirements> [output-path]
---

# Second Brain PRD Generator

Generate a personalized Product Requirements Document for building an AI Second Brain, based on the user's completed requirements template.

**A blank template is bundled with this skill at `${CLAUDE_SKILL_DIR}/my-second-brain-requirements.md`.** Copy it to your workspace and fill it out before running this skill.

## Parameters

- **`$0`** (required) — Path to the filled-out requirements file (e.g., `./my-second-brain-requirements.md`)
- **`$1`** (optional) — Output path for the PRD. Defaults to `.agent/plans/second-brain-prd.md`

## Workflow

1. **Read the requirements** — Read the filled-out requirements file at `$0`. If no argument was provided, ask the user for the path. If they haven't filled one out yet, tell them a blank template is available at `${CLAUDE_SKILL_DIR}/my-second-brain-requirements.md` — they should copy it to their workspace and fill it out first.

2. **Load the architecture reference** — Read `${CLAUDE_SKILL_DIR}/references/architecture-reference.md` for the blueprint.

3. **Light project discovery** — Only if the user wants a Wiki (Section 7a = Yes). Scan the current working directory to inform Phase 2's seed pages. The goal is *synthesis*, not duplication — the wiki should add value the existing docs don't.

   What to read (only structural signals — do **not** copy content into the PRD):
   - `README.md`, `ARCHITECTURE.md`, `CONTRIBUTING.md`, `CHANGELOG.md` if present
   - `docs/` directory listing (filenames only, not contents)
   - One of: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Gemfile` — to identify language/stack
   - Top-level folder names to identify subsystem boundaries
   - `git log -5 --oneline` for recent commit themes

   What to produce (one short paragraph + a list — keep it tight; goes into the PRD's Phase 2 personalization notes):
   - One-sentence project description (e.g. "Python+FastAPI backend service; recently active on auth and Postgres tuning")
   - 3–7 candidate seed entities (the agent-level concepts the wiki should index — auth, billing, postgres, etc.)
   - Existing docs that should be cited as sources by those seed pages

   **Important**: do *not* propose duplicating any doc into a wiki page. The wiki page for "Auth flow" cites `README.md` and `docs/auth.md` as sources but exists to capture *what those docs don't*: decisions over time, contradictions surfaced, external sources synthesized. If a topic has comprehensive docs and no synthesis value to add, do not propose a seed page for it.

   If the user is *not* in a project directory (e.g., they ran the skill from their home folder), skip this step.

4. **Research ALL tools and APIs** — Do not assume familiarity with any platform or library. Even common APIs like Gmail or Slack have nuances, rate limits, and SDK-specific patterns that matter for implementation. For every tool in the user's stack, do web research (`WebSearch`/`WebFetch`) to ensure the PRD contains accurate, specific guidance.

   **Always research these core dependencies** (one search each minimum):
   - **Claude Agent SDK** — current API for creating conversations, system_prompt presets, setting_sources, allowed_tools, streaming responses, credential handling
   - **FastEmbed** — current ONNX model API, batch embedding, model cache configuration, supported models
   - **Hook system** — current Claude Code hook types (SessionStart, PreCompact, etc.), callback signatures, settings.json configuration

   **Per-platform research checklist** — for *each* platform the user selected in §2, you must produce at least one specific finding under each of these five categories before generating Phase 5. Don't skip categories; if research surfaces nothing notable in one, write "nothing notable — defaults apply" so it's clear you checked.

   | Category | What to find |
   |---|---|
   | **Auth method** | OAuth2 flow / API tokens / bot tokens / Socket Mode app token. Where credentials are issued; what scopes are needed for the user's top tasks. |
   | **SDK / client choice** | Official MCP server (preferred when available), official SDK, or `gh`-style CLI. Pick one and justify in a phrase. |
   | **Specific endpoints / methods needed for §3 top tasks** | Concrete: `users.lookupByEmail`, `conversations.history`, etc. — not "Slack API." |
   | **Setup gotchas** | Things the user *will* hit: OAuth consent screen state, Socket Mode requiring two tokens, rate-limit-related scope choices, IP allowlists. |
   | **Rate limits + pagination pattern** | Documented limits and whether the integration needs to handle pagination/backoff in code or via SDK. |

   **Where the findings go in the PRD:** emit one **Per-Platform Research Findings** section near the top of the PRD (after the Project Discovery section, before Phase 1), with one table per platform — five rows, one per category above. Phase 5 references this table; it must **not** restate the same findings. Phase 5 only adds integration-specific implementation choices not in the table: file paths, CLI subcommand names, a one-phrase justification for the SDK/client choice. Findings the agent can't make actionable get dropped.

   **The goal:** Every phase in the PRD should contain enough technical specificity that a coding agent can implement it without guessing. The research table is the source of truth for *what to integrate with*; Phase 5 is the source of truth for *how to wire it into this build*.

5. **Generate the PRD** — Create a phased build plan at the output path ($1, or `.agent/plans/second-brain-prd.md` if not specified) with these sections:

### PRD Structure

The output PRD should have:

**Header:**
- Project name (personalized: "[User's Name]'s Second Brain")
- Date generated
- Summary: 1-2 sentences based on their top tasks

**Project Discovery Findings** (only if Phase 2 is included)
- One short paragraph identifying the project's stack and active themes (from workflow step 3)
- A list of 3–7 candidate seed entities for the wiki, each citing existing project docs as sources (synthesis, not duplication)

**Per-Platform Research Findings** (one section, one table per platform from §2)
- Five rows per platform: Auth method | SDK/client choice | Endpoints/methods | Setup gotchas | Rate limits + pagination
- This is the *source of truth* for integration specifics. Phase 5 references it.
- If research surfaces nothing notable for a row, write "nothing notable — defaults apply" so it's clear the row was checked.

**Phase 1: Foundation (Memory Layer — Hot Context)**
- **Location**: `~/.claude/SecondBrain/` — user-global, *not* inside any project. This placement is mandatory; do not vary it. It makes the Memory Layer structurally incapable of being committed to any project repo.
- Create the directory structure: `~/.claude/SecondBrain/SOUL.md`, `USER.md`, `MEMORY.md`, `HEARTBEAT.md`, `HABITS.md`, `daily/`, `drafts/{active,sent,expired}/`
- Customize each file based on their "About You", "Memory Categories", and "Top Tasks" answers
- MEMORY.md gets an `## Active projects` section so cross-project work has a single canonical place to register; daily-log entries should be tagged `#project/<name>` per project
- If they want to point Obsidian at it, configure the vault path as `~/.claude/SecondBrain/` (no setup needed beyond pointing Obsidian's "open folder as vault")
- Make explicit in SOUL.md that this layer is always-loaded and must stay concise — long-form knowledge goes in Phase 2
- Key files to create, estimated complexity: Low

**Phase 2: Knowledge Layer (Wiki — Queried On Demand)**
- **Skip if Section 7a = No.** All wiki-specific work in later phases is also skipped.
- **Location**: `<project>/<wiki-folder>/` from Section 8b (default `Wiki/`). Always inside the project's working directory, never a separate repo.
- **Layout**: follow the rule in *architecture-reference.md → Knowledge Layer → Layout*. Inputs are 7b (use case count) and 7f (scale). Don't restate the rule in the PRD — reference it.
- **Schema (`<wiki-folder>/_schema.md`)**: encode every discipline from *architecture-reference.md → Knowledge Layer → Schema disciplines*, tailored by the user's answers. **Do not name this file `CLAUDE.md` or `AGENTS.md`** — those filenames are reserved for the agent harness's auto-loaded project-instructions and would either silently inflate every session's context with the ~30 KB schema (if a future Claude Code release walks subdirectories) or simply mislead human readers. The `_` prefix matches the wiki's other meta files (`_index.md`, `_review_queue.md`, `_lint_report.md`, `_audit_report.md`).
  - Domain folders mirror 7b multi-select (one folder per checked use case)
  - Ingest workflow tailored to 7e (supervised vs batch)
  - Per-source-type workflows when 7d has multiple checks (papers ≠ Slack threads ≠ PRs) — follow the **5-element template** from *architecture-reference.md → Schema disciplines*: raw_location / entities-updated / tags-applied / log-entry / commit-message. Subdivide `raw_sources/` by source type (`raw_sources/articles/`, `raw_sources/threads/`, `raw_sources/prs/`, etc.) so the slug conventions in the template have matching folder homes.
  - Controlled tag vocabulary listed explicitly (the linter enforces this list)
  - `.ingest-lock` mutex spec (see *architecture-reference.md → Collision avoidance*) — required even in personal mode, because two concurrent local sessions are common
  - `log.md` entry format using the fixed-vocabulary types (`ingest`, `wiki-file`, `lint`, `audit`, `contradiction-resolved`, `seed`, `schema-change`)
  - **Restate** the Memory-vs-Wiki retrieval decision table inside `_schema.md` even though the canonical version is in SOUL.md. The schema must be self-contained for a reviewer who reads it cold without SOUL.md in context.
  - **Last section of `_schema.md` must be a "Quick reference" table** — a flat lookup: *"want to ingest an article? → §5.1"*, *"adding a new tag? → §4 + same-commit rule"*, *"conflicting claim? → §9"*, etc. One row per common task. This is the agent's TLDR when it doesn't want to re-read 500 lines of schema.
- **SOUL.md additions** (the generator must add two instruction blocks):
  1. Wiki awareness — where `<wiki-folder>/index.md` is, when to consult it, the ~5–7 page-read cap per query
  2. Retrieval decision rule — Memory Search vs Wiki Navigation per the table in the architecture reference
- **Sharing (Section 8a)**:
  - Personal only → add `<wiki-folder>/` to project's `.gitignore`
  - Collaborative → wiki folder is committed; encode 8c review policy in the schema; add `_annotations/`, `_lint_report.md`, `_audit_report.md` to gitignore; schema additions for shared mode per the Collaboration Mode section of the reference
- Key files, estimated complexity: Low-Medium (most value is in the schema, not code)

**Phase 3: Hooks (Context Persistence)**
- SessionStart hook (inject Memory Layer — SOUL/USER/MEMORY + recent dailies — into every conversation; explicitly do **not** load the Wiki)
- PreCompact hook (save context before auto-compaction)
- SessionEnd hook (save context on exit)
- Key files, estimated complexity: Medium

**Phase 4: Search & Retrieval (Two Complementary Paths)**
- *Memory Search (Hybrid RAG)*: chunking + embedding pipeline over the Memory Layer (daily logs, MEMORY.md, drafts) — explicitly exclude the Wiki directory from this index
  - SQLite + sqlite-vec + FTS5 (local) or Postgres + pgvector (VPS)
  - Hybrid search: 0.7 vector + 0.3 keyword
- *Wiki Navigation*: index-driven traversal — the agent reads `Wiki/index.md`, picks candidate pages, follows cross-links. No embeddings at moderate scale.
- Document both in the wiki schema so the agent knows which path to use for which kind of question
- Key files, estimated complexity: Medium

**Phase 5: Integrations (Their Top 3 First)**
- Use their "Integration Priority" rankings (§10)
- For each integration: cite the **Per-Platform Research Findings** table near the top of the PRD — do not restate auth/SDK/endpoints/etc. Add only what isn't in the table: file path under `<project>/.claude/scripts/integrations/`, CLI subcommand name (`query.py <name> ...`), one-phrase SDK-choice justification, registry entry
- Reference the integration_template.py pattern
- Key files per integration, estimated complexity: Medium per integration

**Phase 6: Skills (Starter Pack)**
- Vault structure skill (teach agent their file organization, including Wiki conventions if Phase 2 was included)
- If Phase 2 was included, a quartet of wiki skills:
  - **`/wiki-ingest <source-path>`** — codifies the ingest workflow (read source → discuss takeaways → write summary page → update index → touch related pages → append log entry → commit). **Anti-pattern to warn against in the skill body**: when a seed/concept page wants to "reference the codebase", the agent often reaches for `[[libs/wh_engine/]]` or `[[.claude/skills/foo/]]` syntax. That syntax is for wiki-internal links to *other wiki pages*, not project paths — those links will always lint-fail as dangling. Codebase paths belong in the `sources:` frontmatter list (and optionally in a "Sources cited" body section as plain backticks). Wiki-links resolve to slugs of `.md` files under the wiki folder.
  - **`/wiki-query <question>`** — codifies the navigation discipline (read `index.md` → pick 1–3 candidates → read them → follow links if needed, capped at ~5–7 pages → answer with citations). Without this skill the agent improvises every time.
  - **`/wiki-file`** — files the current conversation back into the wiki as a new page (a comparison, synthesis, or analysis). This is what makes exploration compound.
  - **`/recall <topic>`** — unified retrieval entry point that hits both layers: Memory Search (RAG) for recent activity + Wiki Navigation (index) for synthesized current state. Returns a merged view and flags gaps ("N daily-log mentions but no wiki page — candidate for `/wiki-file`"). Encapsulates the SOUL.md decision rule so the user doesn't have to think about which layer to query.
- At least one custom skill based on their "Top Tasks"
- Skill anatomy: SKILL.md + scripts/ + references/
- Key files, estimated complexity: Low-Medium

**Phase 7: Proactive Systems (Heartbeat + Reflection + Wiki Maintenance)**
- Heartbeat: gather data from integrations → Claude reasons → notify
- **Schedule from §4b (active hours) and §4c (cadence)** — encode in the launchd plist / cron / Task Scheduler entry generated by Phase 10. Outside active hours: no polling, no notifications. Use the cadence directly; do not pick your own default.
- Daily reflection (`memory_reflect.py`): two outputs — (a) promote important daily-log items to MEMORY.md (working memory), and (b) if Phase 2 was included, append wiki-worthy candidates (synthesizable insights, recurring entities, decisions) to `Wiki/_review_queue.md` for the user to act on via `/wiki-file` or `/wiki-ingest`. Never auto-edit the wiki from logs.
- Map their proactivity level choice to specific heartbeat behaviors
- **Wiki maintenance** (only if Phase 2 was included), split into two jobs:
  - **`wiki_lint.py`** (deterministic, runs post-ingest + nightly):
    - Structural: orphans, dangling `[[wiki-links]]`, missing/malformed frontmatter, naming-convention violations, `index.md` size threshold
    - Layout: pages in wrong domain folder vs. their frontmatter, missing per-domain `_index.md` entries
    - Obsidian compatibility: markdown links where `[[wiki-links]]` are expected, frontmatter missing required properties
    - Controlled vocabulary: tags outside the schema's allowed list
    - Provenance: uncited claims, citations referencing missing sources
    - Writes `Wiki/_lint_report.md`. Cheap, no LLM calls.
  - **`wiki_audit.py`** (LLM-based, runs weekly, samples a rotating subset): contradictions, stale claims, missing cross-references the linter can't infer, gap suggestions. Writes `Wiki/_audit_report.md`. Cap pages-per-run so cost stays bounded (~$0.50/audit).
  - Neither script modifies wiki pages directly — they only write reports. The user approves changes via the agent
- **Draft management**: Heartbeat scans platforms for messages needing a reply, generates drafts in the user's voice (stored in `drafts/active/`), tracks lifecycle (active → sent → expired after 24h), uses RAG on `drafts/sent/` for voice-matching
- **Habits tracking** (conditional on §4f — default Enabled): HABITS.md with customizable pillars, auto-detection rules for objective achievements, daily reset by heartbeat, late-day nudges for unchecked pillars. If §4f = Disabled, omit HABITS.md and skip this subsection entirely.
- **Notification destination** from §4d (multi-select): scaffold each enabled channel. OS toast = `osascript`/`notify-send`/Windows toast. Slack DM = post to the user's own Slack DM via the Slack integration. Email digest = batch-summary email to themselves via Gmail integration. "None" = the heartbeat only writes to the daily log, no proactive ping.
- Key files, estimated complexity: High

**Phase 8: Chat Interface (Optional)**
- **Gated by §4e, not §2.** Only include if §4e = "Two-way Slack" or another two-way option. If §4e = "Notify only" (the default), **skip this phase entirely and renumber** — having Slack in §2 alone is *not* enough; that just means the user *uses* Slack, not that they want a bot to talk back.
- Slack/Discord bot with persistent conversations (per which two-way option was selected)
- Platform adapter pattern for extensibility
- Key files, estimated complexity: High

**Phase 9: Security Hardening**
- Sanitize all external data (3-layer defense)
- Command guardrails based on their Security Boundaries answers
- API key isolation (Python CLI wrapper pattern)
- **Personal-info pre-commit lint** (only if Section 8 = Collaborative AND wiki is shared): pre-commit hook in the wiki repo that scans staged content for the patterns selected in 8e (emails, tokens, filesystem paths, account IDs, team-defined patterns). Blocks the commit on match. This is a backstop, not a substitute for the schema instructing the LLM to use role-based language.
- Key files, estimated complexity: Medium

**Phase 10: Deployment**
- Based on their Infrastructure answers (§9)
- Local: OS scheduler setup (Windows Task Scheduler / cron / launchd) — schedules use §4b/4c values, no defaults
- If VPS: server setup, vault sync, SSH tunnel
- **Backup wiring** based on §9's backup-strategy answer:
  - "Already covered" → no action; just confirm the path is included in the user's existing backup
  - "Cloud sync" → instructions to point the cloud folder at `~/.claude/SecondBrain/` (symlink if needed)
  - "Auto-commit git repo" → scaffold a daily `git -C ~/.claude/SecondBrain commit -am ...` + `git push` job in the OS scheduler
  - "Later" / "Other" → flag prominently in the PRD as an open item with risk language
- **Do not include a marginal cost estimate.** Most users are on Claude Max where heartbeat/audit costs are subscription-covered. If the user explicitly asks for a cost projection later, surface it as a separate `/cost-estimate` task — not part of the PRD.

**Each phase includes:**
- What to build (1-2 sentences)
- Key files to create (with paths)
- Dependencies (which phases must come first)
- Estimated complexity (Low / Medium / High)
- Personalization notes (how their specific answers shape this phase)

**Footer:**
- Recommended build order (phases are mostly sequential but some can parallel)
- "This PRD was generated from your requirements. Revisit and update as your system evolves."

6. **Confirm output** — Tell the user where the PRD was saved (the output path) and suggest they start with Phase 1.

## Personalization Rules

- Use THEIR platform names everywhere (not generic "email" — use "Gmail" if that's what they chose)
- Map §4a (proactivity level) to concrete behaviors below; map §4b (active hours) and §4c (cadence) directly into the Phase 7 heartbeat schedule and the Phase 10 scheduler entries (launchd/cron/Task Scheduler). Use the user's exact values — never substitute a default.
- §4d (notification channels) drives Phase 7 — scaffold one delivery path per checked channel; "None" means no proactive ping
- §4e (two-way chat) is the **only** gate for Phase 8. Slack in §2 ≠ Phase 8. Default behavior: skip Phase 8.
- §4f (habits) gates Phase 7.4. Default behavior: include. Skip only if explicitly Disabled.
- §9 backup-strategy answer drives Phase 10's "Backup wiring" subsection — no defaults, just wire what the user picked
  - Observer → heartbeat notifications only, no drafting, no habit tracking
  - Advisor → heartbeat + draft emails/messages for review, habit tracking with suggestions but no auto-check
  - Assistant → heartbeat + drafts + auto-organize files + auto-log, habit auto-detection for objective pillars
  - Partner → all of the above + send low-risk messages + auto-complete routine tasks + full habit auto-detection
- Map their security boundaries directly into Phase 9 guardrail rules
- Use their memory categories to structure the vault folders in Phase 1
- Their integration priority determines Phase 5 order
- Use their Wiki use cases (7b — **multi-select**) to shape Phase 2: one domain folder per selected use case (work/, personal/, research/, reading/, team/), with a unified schema and per-domain extensions
- Use their expected scale (7f) to decide **only** whether hierarchical indexes are scaffolded day-one. Day-one default for **Small / Moderate** is a single flat `index.md` for the whole wiki *and* a flat `_index.md` per domain folder — the linter watches the entry counts and surfaces a warning when `index.md` crosses ~200 entries or a domain `_index.md` crosses ~100. At that point the agent escalates to a hierarchical structure (split the offending index into sub-indexes). For **Large** scale, scaffold the hierarchical structure at Phase 2 time. The point: escalation is *mechanical and linter-driven*, not a planning decision the user makes upfront. Phase 2 wires this threshold into the linter (Phase 7).
- Use their source types (7d) to define per-source-type ingest sub-workflows in the wiki schema — a paper ingest looks different from a Slack-thread ingest looks different from a PR review
- Use their ingest style (7e) to set the default supervision level in the schema
- If they declined a Wiki, skip Phase 2 and the wiki-related parts of Phases 4/6/7, and renumber phases accordingly
- Map **Section 8 (Collaboration Mode)** answers concretely:
  - 8a = Personal only → `<wiki-folder>/` is gitignored by default; user can opt to commit later
  - 8a = Collaborative → wiki folder is committed; Phase 2 encodes the 8c review policy in the schema and adds per-user annotation pattern; Phase 9 adds the personal-info pre-commit lint with patterns from 8d. **Scope the lint based on repo visibility** (see *architecture-reference.md → Personal-info pre-commit lint*): if the project repo is private to the team (default for engineering wikis), use the narrow credentials-only scope and ignore the broader patterns even if the user checked them in 8d — they create false-positive friction in normal team workflows. If the repo is public (or might become public), use the full §8d-checked set. When in doubt, ask the user explicitly during Phase 2 generation rather than guessing.
  - The Memory Layer is always at `~/.claude/SecondBrain/` regardless of 8a — structurally unable to leak into the project repo, so no toggle needed
  - Use the wiki folder name from 8b throughout (default `Wiki/`)
- Use the **light project discovery** (workflow step 3) findings to make Phase 2 concrete: propose specific seed-page candidates by name with the existing docs cited as sources. Do not include doc *contents* in the PRD — the agent reads them directly when implementing. The PRD just names the candidates.
