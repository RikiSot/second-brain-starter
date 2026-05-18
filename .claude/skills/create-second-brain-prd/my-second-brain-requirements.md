# My Second Brain - Requirements Template

> Fill this out during the workshop (Section 1.4). Your answers feed directly into the `/create-second-brain-prd <path to this file>` command, which generates your personalized build plan.

---

## 1. About You

- **Name:** ___
- **Role/Title:** ___
- **What I do daily** (1-2 sentences): ___
- **Timezone:** ___

---

## 2. Your Platforms

Check every platform you actively use and fill in the specific tool:

- [x] Email (e.g., Gmail, Outlook): Gmail
- [x] Calendar (e.g., Google Calendar, Outlook Calendar): Google Calendar
- [x] Task Management (e.g., Asana, Linear, Todoist, Jira): Linear
- [x] Chat/Messaging (e.g., Slack, Discord, Teams): Slack
- [x] Notes/Documents (e.g., Notion, Obsidian, Google Docs): Obsidian
- [x] Cloud Storage (e.g., Google Drive, Dropbox, OneDrive): Google Drive
- [x] Code Hosting (e.g., GitHub, GitLab): GitHub
- [ ] Community (e.g., Circle, Discord server, Mighty Networks): ___
- [ ] CRM (e.g., HubSpot, Salesforce, Pipedrive): ___
- [ ] Other: ___

---

## 3. Top Tasks for AI

List 3-5 tasks you'd want your second brain to handle proactively:

Examples:
- Draft email replies to important messages
- Track deadlines and remind me before they're due
- Summarize what happened in Slack while I was away
- Monitor community for questions that need my attention
- Keep my meeting notes organized and searchable

**My list:**

1. ___
2. ___

---

## 4. Proactivity Level

How bold should your agent be? Pick one:

- [ ] **Observer** - Notify only, never take action
- [x] **Advisor** - Draft things for my review, but never send or post
- [ ] **Assistant** - Act on low-risk items (log notes, organize files), ask for high-risk
- [ ] **Partner** - Act autonomously on most things, ask only for irreversible actions

---

## 5. Security Boundaries

What should your agent NEVER do without explicit permission?

- [x] Send emails or messages on my behalf
- [x] Post to social media
- [x] Modify files outside the memory vault
- [x] Access financial data or make purchases
- [x] Delete anything
- [ ] Other: ___

---

## 6. Memory Categories

What types of knowledge matter most to you? Check all that apply and add your own:

- [x] Meeting notes and decisions
- [x] Project status and progress
- [ ] Client/customer information
- [x] Research and learning notes
- [x] Personal goals and habits
- [x] Content ideas and drafts
- [x] Team context (who does what, preferences, timezones)
- [x] New architectural improvements and findings. How to be a better developer, new techniques found, harness.

---

## 7. Wiki / Knowledge Repository

The Wiki is a separate layer from MEMORY.md. Memory is always-loaded working context (small, hot). The Wiki is a persistent, LLM-maintained repository of pages, summaries, and entity files — queried on demand via an index, not auto-loaded. Use it for knowledge that compounds over time but shouldn't bloat your conversation context.

### 7a. Do you want a Wiki layer?

- [ ] Yes — I want a persistent knowledge repository the agent maintains
- [ ] No — skip the Wiki and keep everything in the Memory Layer

If **No**, skip the rest of section 7 and continue to section 8.

### 7b. Use cases (check **all** that apply — multi-purpose is supported)

Each checked use case becomes its own domain folder under `Wiki/` (e.g. `Wiki/work/`, `Wiki/personal/`). One wiki, one schema, partitioned by folder + tags. Don't worry about picking "the right one" — pick everything you'll actually use:

- [ ] **Research deep-dive** (`research/`) — going deep on a topic over weeks/months, evolving thesis
- [ ] **Project / domain knowledge** (`work/`) — accumulating findings, decisions, techniques, harness improvements for ongoing work
- [ ] **Book / course companion** (`reading/`) — building a rich wiki as you read or take a course (characters, themes, concepts)
- [ ] **Personal / self-improvement** (`personal/`) — goals, health, psychology, journal synthesis
- [ ] **Team / business** (`team/`) — shared internal wiki fed by meetings, threads, docs
- [ ] **Other:** ___ (suggest a folder name: `___/`)

### 7c. Initial topic areas

List 3-7 entities, concepts, or categories the wiki should track from day one. The agent will seed an empty page for each. Examples:
- For a research wiki: "Transformers", "Mixture-of-Experts", "Scaling Laws"
- For a project wiki: "Backend architecture", "Database tuning", "Auth flow"
- For a book wiki: "Characters", "Themes", "Plot threads"

**My list:**

1. ___
2. ___
3. ___
4. ___
5. ___

### 7d. Source types you'll ingest

Check all that apply — this shapes the ingest workflow:

- [ ] Articles / blog posts
- [ ] Academic papers (PDFs)
- [ ] Podcast / video transcripts
- [ ] Books / book chapters
- [ ] Slack threads / meeting transcripts
- [ ] Code reviews, PRs, or design docs
- [ ] Other: ___

### 7e. Ingest style

Pick one:

- [ ] **Supervised, one at a time** — I'll drop a source and discuss it with the agent before it files anything (recommended for research/personal)
- [ ] **Batch, less supervision** — I'll dump many sources at once and let the agent process them (faster, less curated)

### 7f. Expected scale (rough estimate)

This determines whether the wiki uses a flat index or a hierarchical one:

- [ ] **Small** — under ~50 pages expected (flat `index.md` is fine)
- [ ] **Moderate** — 50-300 pages (flat `index.md` still works, but plan for category indexes)
- [ ] **Large** — 300+ pages expected (hierarchical indexes from day one)

---

## 8. Collaboration Mode

**Layer locations are fixed and not configurable here:**
- Memory Layer lives at `~/.claude/SecondBrain/` (your home folder). It is **structurally outside** any project repo and cannot be shared — there is no toggle.
- Wiki lives at `<project>/<wiki-folder>/` (inside the project where you run the agent). This is the only layer that can be shared with a team, by committing it to the project repo.

This section configures only the Wiki's sharing behavior.

### 8a. Wiki sharing mode

- [ ] **Personal only** (default) — wiki folder may be gitignored or kept locally; not shared with anyone. Skip 8b–8d.
- [ ] **Collaborative** — wiki folder is committed to the project repo and shared with your team

### 8b. Wiki folder name (any mode)

Where inside the project the wiki should live. Default `Wiki/`. Custom names useful when the project repo already has conventions:

- [ ] **`Wiki/`** (default)
- [ ] **`docs/wiki/`** — co-located with existing docs
- [ ] **`.knowledge/`** — keeps it visually out of the way
- [ ] **Other:** ___

### 8c. Ingest review policy (collaborative mode only)

How strict should the team be about wiki changes?

- [ ] **Strict** — every ingest goes through a PR + reviewer before merging to main (recommended for teams >3 people or regulated environments)
- [ ] **Optimistic** — agents commit directly to main; schema-defined conflict resolution handles collisions; reviewers audit `log.md` periodically (faster, fits small trusted teams)

### 8d. Personal-info patterns to block in shared commits (collaborative mode only)

The generator will scaffold a pre-commit lint that scans staged wiki content for these patterns and blocks the commit if any are found. Memory Layer can't leak (it's outside the repo), but the LLM may still write personal info *into* a wiki page — this is the defense-in-depth backstop. Defaults are good starting points:

- [ ] Email addresses
- [ ] Integration tokens / API keys
- [ ] Absolute filesystem paths (e.g. `/Users/<you>/...`)
- [ ] Account IDs from `~/.claude/SecondBrain/USER.md`
- [ ] Other patterns: ___

---

## 9. Infrastructure

- **Operating System:** [ ] Windows [x] macOS [ ] Linux
- **Deployment:** [x] Local only [ ] Local + cloud server (VPS)
- **Existing tools I already have set up:** ___

  (e.g., "I already use Obsidian", "I have a DigitalOcean droplet", "I'm comfortable with the terminal")

---

## 10. Integration Priority

Rank your top 3 integrations to build first (from your answers in Section 2):

1. Linear (task management)
2. Slack (chat/messaging)

---

> After filling this out, run: `/create-second-brain-prd <path to this file>`
