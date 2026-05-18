# My Second Brain - Requirements Template (FILLED EXAMPLE)

> This is an example showing how an engineering manager might fill out the template. Use it as a reference, not as your own answers — copy the blank template (`my-second-brain-requirements.md`) and fill it in yourself.

---

## 1. About You

- **Name:** Alex Rivera
- **Role/Title:** Engineering Manager
- **What I do daily** (1-2 sentences): I lead a cross-functional team building a SaaS product, splitting my time between technical planning, team coordination, and stakeholder communication.
- **Timezone:** America/New_York (Eastern US)

---

## 2. Your Platforms

- [x] Email (e.g., Gmail, Outlook): Gmail
- [x] Calendar (e.g., Google Calendar, Outlook Calendar): Google Calendar
- [x] Task Management (e.g., Asana, Linear, Todoist, Jira): Linear
- [x] Chat/Messaging (e.g., Slack, Discord, Teams): Slack
- [x] Notes/Documents (e.g., Notion, Obsidian, Google Docs): Obsidian
- [ ] Cloud Storage: ___
- [x] Code Hosting (e.g., GitHub, GitLab): GitHub
- [ ] Community: ___
- [ ] CRM: ___
- [ ] Other: ___

---

## 3. Top Tasks for AI

**My list:**

1. Draft email replies to important messages from stakeholders
2. Summarize what happened in Slack while I was in meetings
3. Monitor Slack for direct questions from my team that need a response
4. Do the initial review sweep for PRs assigned to me, flagging things worth my time
5. Surface architectural decisions and design rationale from PR discussions across the team
6. Keep my 1:1 notes organized and surface follow-ups before each meeting

---

## 4. Proactivity Level

### 4a. How bold should your agent be?

- [ ] Observer
- [x] Advisor
- [ ] Assistant
- [ ] Partner

### 4b. Active hours

- **Start:** `08:00`
- **End:** `19:00`
- **Days:** [x] Weekdays only [ ] Every day [ ] Custom: ___

### 4c. Heartbeat cadence

- [ ] Every 15 minutes
- [x] Every 30 minutes (default)
- [ ] Every 60 minutes
- [ ] Custom interval: ___

### 4d. How should the agent reach you?

- [x] OS notification
- [x] Slack DM
- [ ] Email digest
- [ ] None

### 4e. Two-way chat interface?

- [ ] Notify only
- [x] Two-way Slack
- [ ] Two-way Discord / Teams / other: ___

### 4f. Daily habit tracking?

- [x] Enabled (default)
- [ ] Disabled

---

## 5. Security Boundaries

- [x] Send emails or messages on my behalf
- [x] Post to social media
- [ ] Modify files outside the memory vault
- [x] Access financial data or make purchases
- [x] Delete anything
- [x] Other: Send messages on Slack (drafts only — Advisor mode)

---

## 6. Memory Categories

- [x] Meeting notes and decisions
- [x] Project status and progress
- [ ] Client/customer information
- [x] Research and learning notes
- [x] Personal goals and habits
- [x] Content ideas and drafts
- [x] Team context (who does what, preferences, timezones)
- [ ] Other: ___

---

## 7. Wiki / Knowledge Repository

### 7a. Do you want a Wiki layer?

- [x] Yes
- [ ] No

### 7b. Use cases (multi-select)

- [ ] Research deep-dive (`research/`)
- [x] Project / domain knowledge (`work/`)
- [ ] Book / course companion (`reading/`)
- [ ] Personal / self-improvement (`personal/`)
- [x] Team / business (`team/`)
- [ ] Other: ___

### 7c. Initial topic areas

1. Product roadmap and milestones
2. Team members (preferences, areas of ownership, current load)
3. Recurring architectural patterns / ADRs
4. Active initiatives and their decision history
5. Recurring incidents and their post-mortems

### 7d. Source types you'll ingest

- [x] Articles / blog posts
- [ ] Academic papers (PDFs)
- [ ] Podcast / video transcripts
- [ ] Books / book chapters
- [x] Slack threads / meeting transcripts
- [x] Code reviews, PRs, or design docs
- [ ] Other: ___

### 7e. Ingest style

- [x] Supervised, one at a time
- [ ] Batch, less supervision

### 7f. Expected scale

- [ ] Small (<50)
- [x] Moderate (50-300)
- [ ] Large (300+)

---

## 8. Collaboration Mode

### 8a. Wiki sharing mode

- [ ] Personal only
- [x] Collaborative

### 8b. Wiki folder name

- [ ] `Wiki/`
- [x] `docs/wiki/`
- [ ] `.knowledge/`
- [ ] Other: ___

### 8c. Ingest review policy

- [x] Strict (PR-gated)
- [ ] Optimistic (direct-to-main)

### 8d. Personal-info patterns to block in shared commits

- [x] Email addresses
- [x] Integration tokens / API keys
- [x] Absolute filesystem paths
- [x] Account IDs from USER.md
- [ ] Other patterns: ___

---

## 9. Infrastructure

- **Operating System:** [x] Windows [ ] macOS [ ] Linux
- **Deployment:** [ ] Local only [x] Local + cloud server (VPS)
- **Existing tools I already have set up:** Obsidian, DigitalOcean droplet, GitHub and Linear accounts active.

- **Backup strategy for `~/.claude/SecondBrain/`**:
  - [ ] Already covered by an existing whole-home backup
  - [ ] Sync to a cloud folder — specify which: ___
  - [x] Auto-commit to a private git repo — repo URL: `github.com/alex-rivera/secondbrain-private`
  - [ ] I'll set this up later
  - [ ] Other: ___

---

## 10. Integration Priority

1. Gmail
2. Slack
3. GitHub

---

> After filling out your own copy of `my-second-brain-requirements.md`, run: `/create-second-brain-prd <path to your filled file>`
