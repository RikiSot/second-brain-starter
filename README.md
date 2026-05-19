# Build Your AI Second Brain with Claude Code

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that turns a short requirements template into a **personalized, phased build plan** for your own AI second brain — a proactive, persistent assistant that knows your context, remembers across sessions, and can be either fully personal or shared with a team.

> Built on the foundation of [Cole Medin's second-brain-starter](https://github.com/coleam00/second-brain-starter) and extended with a separate Knowledge / Wiki layer, collaboration mode, an explicit research checklist, and tighter scheduling controls — drawing on [Karpathy's gist on personal AI assistants](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). See [Credits](#credits--inspiration) for full attribution.

---

## What this kit adds on top of the original

If you've seen Cole's starter, here's what's different here:

- **Two-layer architecture.** The original kit had a single Memory layer. This fork promotes the wiki into its own **Knowledge Layer**, with index-driven navigation and a controlled tag vocabulary. Memory = hot context (always loaded); Knowledge = synthesized state (queried on demand).
- **Location split.** Memory Layer lives at `~/.claude/SecondBrain/` (user-global, structurally unable to leak into any project repo). Wiki lives at `<project>/Wiki/` (per-project, optionally team-shared).
- **Collaboration mode** (new §8). Personal-only wikis are gitignored by default. Team wikis are committed, gain a PR review policy, per-user annotations, and a pre-commit personal-info lint as defense in depth.
- **Per-platform research checklist.** The PRD now contains a mandatory five-row table per platform (auth / SDK / endpoints / gotchas / rate limits) so the generated plan is implementation-ready, not generic.
- **Scheduling is user-driven, not defaulted.** Active hours (§4b), heartbeat cadence (§4c), notification channels (§4d), two-way chat opt-in (§4e), and habit tracking (§4f) are explicit. The PRD wires the user's exact values into Phase 7 (heartbeat) and Phase 10 (scheduler).
- **Chat interface is gated on intent, not stack.** Having Slack in §2 no longer auto-enables a chatbot — Phase 8 is skipped unless §4e opts in.
- **Backup strategy is explicit** (§9): already-covered / cloud-sync / git auto-commit / decide-later. Phase 10 wires whichever you pick.
- **10 sections in the template, 10 phases in the PRD** (was 8 / 9).

---

## Architecture at a Glance

![Architecture](SecondBrainArchitecture.png)

```
Memory Layer  —  ~/.claude/SecondBrain/  (hot context, always loaded)
    SOUL.md        Agent personality, values, boundaries
    USER.md        Your profile, accounts, preferences
    MEMORY.md      Key decisions, lessons, active projects
    HEARTBEAT.md   Proactive monitoring state
    HABITS.md      Daily pillars (optional, §4f)
    daily/         Timestamped session logs
    drafts/        active / sent / expired

Knowledge Layer  —  <project>/Wiki/  (synthesized state, queried on demand)
    index.md       Curated table of contents (the agent reads this first)
    _schema.md     Schema: domain folders, tag vocab, ingest workflow
                   (named with _ to avoid clashing with the auto-loaded CLAUDE.md)
    <domains>/     One folder per use case (work, research, reading, team…)
    _review_queue.md, _lint_report.md, _audit_report.md

Hooks            SessionStart / PreCompact / SessionEnd
Integrations     Python CLI wrappers — LLM never sees API keys
Heartbeat        Python gathers data → Claude reasons → notifications
Search           Hybrid RAG (FastEmbed + SQLite/Postgres) over Memory
                 Index-driven navigation over Knowledge
```

See `WhyBuildYourOwnSecondBrain.png` for the security argument (lethal trifecta, why a personal system).

---

## Quick Start

### 1. Get the skill

```bash
# Clone this repo
git clone https://github.com/rikisot/second-brain-starter.git

# Or copy just the skill into an existing project:
cp -r second-brain-starter/.claude/skills/create-second-brain-prd \
      your-project/.claude/skills/create-second-brain-prd
```

### 2. Fill out the requirements template

```bash
cp .claude/skills/create-second-brain-prd/my-second-brain-requirements.md \
   ./my-second-brain-requirements.md
```

The template has **10 sections**:

| § | Section | What it controls |
|---|---|---|
| 1 | About You | Name, role, timezone |
| 2 | Platforms | Which tools (Gmail, Slack, Linear, GitHub…) |
| 3 | Top Tasks | 3–5 things you want handled proactively |
| 4 | Proactivity & Schedule | a) level, b) hours, c) cadence, d) channels, e) two-way chat, f) habits |
| 5 | Security Boundaries | What the agent can never do without permission |
| 6 | Memory Categories | What types of knowledge matter to you |
| 7 | Wiki / Knowledge Layer | a) include?, b) use cases, c) sources, d) ingest style, e) scale |
| 8 | Collaboration Mode | a) personal vs shared, b) folder name, c) review policy, d) personal-info patterns |
| 9 | Infrastructure | OS, local vs VPS, backup strategy |
| 10 | Integration Priority | Which 3 to build first |

A fully-loaded example (team-lead persona, collaborative wiki, two-way Slack, git backup) is at `.claude/skills/create-second-brain-prd/example-my-second-brain-requirements.md`.

### 3. Generate your PRD

In Claude Code:

```
/create-second-brain-prd ./my-second-brain-requirements.md
```

The skill will:

1. Read your requirements.
2. Do a light scan of the current project (only if you opted into a wiki) to suggest seed pages that **synthesize** existing docs rather than duplicate them.
3. Research every tool in your stack via web search and emit a **Per-Platform Research Findings** table (auth / SDK / endpoints / gotchas / rate limits).
4. Write a phased PRD to `.agent/plans/second-brain-prd.md`.

### 4. Build it

The generated PRD has **10 phases**:

| # | Phase | Complexity |
|---|---|---|
| 1 | Memory Layer (`~/.claude/SecondBrain/`) | Low |
| 2 | Knowledge Layer / Wiki (skipped if §7a = No) | Low–Medium |
| 3 | Hooks (SessionStart, PreCompact, SessionEnd) | Medium |
| 4 | Search & Retrieval (Memory RAG + Wiki navigation) | Medium |
| 5 | Integrations (your top 3 first) | Medium each |
| 6 | Skills (vault + `/recall`, `/wiki-ingest`, `/wiki-query`, `/wiki-file`) | Low–Medium |
| 7 | Proactive Systems (heartbeat, reflection, wiki lint/audit, drafts, habits) | High |
| 8 | Chat Interface (only if §4e opted in) | High |
| 9 | Security Hardening (sanitization, guardrails, personal-info lint if shared) | Medium |
| 10 | Deployment (scheduler + backup wiring) | Medium |

Each phase includes what to build, key file paths, dependencies, complexity, and personalization notes derived from your answers.

---

## Personal vs. Team Mode

The fork's biggest addition. You pick in §8a:

| Mode | Wiki Location | Git | Review | Personal Info Lint |
|---|---|---|---|---|
| **Personal only** | `<project>/Wiki/` | gitignored | none | n/a |
| **Collaborative** | `<project>/Wiki/` | committed | policy from §8c (PR-gated or optimistic) | pre-commit hook from §8d patterns |

The **Memory Layer is always personal** — it lives at `~/.claude/SecondBrain/` regardless. There's no toggle, because it's structurally outside any project repo.

---

## Proactivity Levels (§4a)

| Level | What it does |
|---|---|
| **Observer** | Notify only. Never takes action. |
| **Advisor** | Drafts emails/messages for review. Habit suggestions, no auto-check. |
| **Assistant** | Auto-organizes files, auto-logs decisions, auto-checks objective habits. Asks for anything external. |
| **Partner** | Sends low-risk messages, completes routine tasks. Asks only for irreversible actions. |

§4a is mapped to concrete heartbeat behaviors in Phase 7.

---

## What the Skill Does Not Do

This is a **generator**, not the second brain itself. It produces a PRD; you (or your coding agent) implement the phases. The four wiki skills the PRD references (`/recall`, `/wiki-ingest`, `/wiki-query`, `/wiki-file`) get built **inside your generated system** in Phase 6 — they aren't part of this starter kit.

---

## Credits & Inspiration

- **Original starter kit this is built on:** [Cole Medin](https://github.com/coleam00) — [coleam00/second-brain-starter](https://github.com/coleam00/second-brain-starter). The foundation: memory layer, hooks pattern, integration wrapper pattern, heartbeat concept. The original `create-second-brain-prd` skill scaffold (template + PRD generator workflow) is Cole's; this repo extends it.
- **Extensions in this repo** by [@rikisot](https://github.com/rikisot): Knowledge Layer / Wiki, collaboration mode, location split (Memory at `~/.claude/SecondBrain/` vs Wiki at `<project>/Wiki/`), per-platform research checklist, explicit scheduling controls (§4b–§4f), backup wiring (§9), and the four wiki sub-skills the generated system gets (`/recall`, `/wiki-ingest`, `/wiki-query`, `/wiki-file`).
- **Conceptual inspiration:** [Karpathy's personal AI assistant gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) for the index-driven knowledge-base pattern and the synthesis-over-duplication principle that underpins the Knowledge Layer.
- **Workshop:** [Dynamous community](https://dynamous.ai) — 4-hour hands-on workshop covering every module.
- **Underlying tools:** [Claude Agent SDK](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/sdk), [Obsidian](https://obsidian.md), [FastEmbed](https://github.com/qdrant/fastembed).
