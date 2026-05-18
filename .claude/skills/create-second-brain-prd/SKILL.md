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
   - One-sentence project description ("Python+FastAPI backend for an backend service; recently active on auth and Postgres tuning")
   - 3–7 candidate seed entities (the agent-level concepts the wiki should index — auth, billing, postgres, etc.)
   - Existing docs that should be cited as sources by those seed pages

   **Important**: do *not* propose duplicating any doc into a wiki page. The wiki page for "Auth flow" cites `README.md` and `docs/auth.md` as sources but exists to capture *what those docs don't*: decisions over time, contradictions surfaced, external sources synthesized. If a topic has comprehensive docs and no synthesis value to add, do not propose a seed page for it.

   If the user is *not* in a project directory (e.g., they ran the skill from their home folder), skip this step.

4. **Research ALL tools and APIs** — Do not assume familiarity with any platform or library. Even common APIs like Gmail or Slack have nuances, rate limits, and SDK-specific patterns that matter for implementation. For every tool in the user's stack, do web research to ensure the PRD contains accurate, specific guidance.

   **Always research these core dependencies:**
   - **Claude Agent SDK** — How to create conversations, system_prompt presets, setting_sources, allowed_tools, streaming responses, credential handling
   - **FastEmbed** — ONNX model loading, batch embedding API, model cache configuration, supported models
   - **Hook system** — Claude Code hook types (PreToolUse, PostToolUse, etc.), callback signatures, settings.json configuration

   **For every platform the user selected (Gmail, Slack, Linear, HubSpot, etc.):**
   - Authentication method (OAuth2 flow, API tokens, bot tokens, etc.)
   - Key SDK/library to use (e.g., google-api-python-client, slack_sdk, etc.)
   - The specific API endpoints needed for the user's top tasks
   - Platform-specific setup requirements (e.g., Slack Socket Mode needs an App Token + Bot Token, Gmail needs OAuth consent screen published to Production for custom domains)
   - Rate limits, pagination patterns, and common gotchas

   **The goal:** Every phase in the PRD should contain enough technical specificity that a coding agent can implement it without guessing. Don't bloat the PRD with raw research - distill it into actionable implementation notes per phase.

5. **Generate the PRD** — Create a phased build plan at the output path ($1, or `.agent/plans/second-brain-prd.md` if not specified) with these sections:

### PRD Structure

The output PRD should have:

**Header:**
- Project name (personalized: "[User's Name]'s Second Brain")
- Date generated
- Summary: 1-2 sentences based on their top tasks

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
- **Schema (`<wiki-folder>/CLAUDE.md`)**: encode every discipline from *architecture-reference.md → Knowledge Layer → Schema disciplines*, tailored by the user's answers:
  - Domain folders mirror 7b multi-select (one folder per checked use case)
  - Ingest workflow tailored to 7e (supervised vs batch)
  - Per-source-type workflows when 7d has multiple checks (papers ≠ Slack threads ≠ PRs)
  - Controlled tag vocabulary listed explicitly (the linter enforces this list)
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
- Use their "Integration Priority" rankings
- For each: auth setup, API module, registry entry, query.py subcommand
- Reference the integration_template.py pattern
- Key files per integration, estimated complexity: Medium per integration

**Phase 6: Skills (Starter Pack)**
- Vault structure skill (teach agent their file organization, including Wiki conventions if Phase 2 was included)
- If Phase 2 was included, a quartet of wiki skills:
  - **`/wiki-ingest <source-path>`** — codifies the ingest workflow (read source → discuss takeaways → write summary page → update index → touch related pages → append log entry → commit)
  - **`/wiki-query <question>`** — codifies the navigation discipline (read `index.md` → pick 1–3 candidates → read them → follow links if needed, capped at ~5–7 pages → answer with citations). Without this skill the agent improvises every time.
  - **`/wiki-file`** — files the current conversation back into the wiki as a new page (a comparison, synthesis, or analysis). This is what makes exploration compound.
  - **`/recall <topic>`** — unified retrieval entry point that hits both layers: Memory Search (RAG) for recent activity + Wiki Navigation (index) for synthesized current state. Returns a merged view and flags gaps ("N daily-log mentions but no wiki page — candidate for `/wiki-file`"). Encapsulates the SOUL.md decision rule so the user doesn't have to think about which layer to query.
- At least one custom skill based on their "Top Tasks"
- Skill anatomy: SKILL.md + scripts/ + references/
- Key files, estimated complexity: Low-Medium

**Phase 7: Proactive Systems (Heartbeat + Reflection + Wiki Maintenance)**
- Heartbeat: gather data from integrations → Claude reasons → notify
- Set schedule based on their proactivity level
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
- **Habits tracking**: HABITS.md with customizable pillars, auto-detection rules for objective achievements, daily reset by heartbeat, late-day nudges for unchecked pillars
- Key files, estimated complexity: High

**Phase 8: Chat Interface (Optional)**
- Only include if they checked Chat/Messaging in platforms
- Slack/Discord bot with persistent conversations
- Platform adapter pattern for extensibility
- Key files, estimated complexity: High

**Phase 9: Security Hardening**
- Sanitize all external data (3-layer defense)
- Command guardrails based on their Security Boundaries answers
- API key isolation (Python CLI wrapper pattern)
- **Personal-info pre-commit lint** (only if Section 8 = Collaborative AND wiki is shared): pre-commit hook in the wiki repo that scans staged content for the patterns selected in 8e (emails, tokens, filesystem paths, account IDs, team-defined patterns). Blocks the commit on match. This is a backstop, not a substitute for the schema instructing the LLM to use role-based language.
- Key files, estimated complexity: Medium

**Phase 10: Deployment**
- Based on their Infrastructure answers
- Local: OS scheduler setup (Windows Task Scheduler / cron / launchd)
- If VPS: server setup, vault sync, SSH tunnel
- Cost estimate based on their choices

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
- Map their proactivity level to concrete behaviors:
  - Observer → heartbeat notifications only, no drafting, no habit tracking
  - Advisor → heartbeat + draft emails/messages for review, habit tracking with suggestions but no auto-check
  - Assistant → heartbeat + drafts + auto-organize files + auto-log, habit auto-detection for objective pillars
  - Partner → all of the above + send low-risk messages + auto-complete routine tasks + full habit auto-detection
- Map their security boundaries directly into Phase 9 guardrail rules
- Use their memory categories to structure the vault folders in Phase 1
- Their integration priority determines Phase 5 order
- Use their Wiki use cases (7b — **multi-select**) to shape Phase 2: one domain folder per selected use case (work/, personal/, research/, reading/, team/), with a unified schema and per-domain extensions
- Use their expected scale (7f) to choose flat vs hierarchical index in Phase 2 (Small/Moderate → flat `index.md`; Large → scaffold hierarchical indexes from day one)
- Use their source types (7d) to define per-source-type ingest sub-workflows in the wiki schema — a paper ingest looks different from a Slack-thread ingest looks different from a PR review
- Use their ingest style (7e) to set the default supervision level in the schema
- If they declined a Wiki, skip Phase 2 and the wiki-related parts of Phases 4/6/7, and renumber phases accordingly
- Map **Section 8 (Collaboration Mode)** answers concretely:
  - 8a = Personal only → `<wiki-folder>/` is gitignored by default; user can opt to commit later
  - 8a = Collaborative → wiki folder is committed; Phase 2 encodes the 8c review policy in the schema and adds per-user annotation pattern; Phase 9 adds the personal-info pre-commit lint with patterns from 8d
  - The Memory Layer is always at `~/.claude/SecondBrain/` regardless of 8a — structurally unable to leak into the project repo, so no toggle needed
  - Use the wiki folder name from 8b throughout (default `Wiki/`)
- Use the **light project discovery** (workflow step 3) findings to make Phase 2 concrete: propose specific seed-page candidates by name with the existing docs cited as sources. Do not include doc *contents* in the PRD — the agent reads them directly when implementing. The PRD just names the candidates.
