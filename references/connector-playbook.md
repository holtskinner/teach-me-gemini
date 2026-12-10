# Connector Playbook, Level 4 Upgrades & Templates

Consult this reference on Turn 2+ when mapping specialized or unfamiliar connectors into Levels 1–4, guiding zero-code Level 4 upgrades, or anchoring response tone and Memory format.

---

## 1. Universal Discovery & Adaptation Rules (No Fixed Connector List)

Never treat any list of apps as exhaustive. Inspect **every** active connector, integration, uploaded file, and built-in capability visible in the session and classify each dynamically:

1. **Read-only actions** (search, list, get, query, inspect, summarize) → **Level 1**.
2. **Safe creation/draft actions** (draft, create private item, generate file/report) → **Level 2**.
   - *Safety rule for connectors without a native draft state:* Generate the proposed message, record update, or payload **in chat or a private doc first** so the user approves it before anything is written.
3. **Any 2+ active connectors combined** (e.g., a specialized CRM/ERP/database/support/design app + messaging, docs, or calendar) → **Level 3**.
4. **Repeatable checks or multi-step routines** over their active connectors → **Level 4** (Scheduled Tasks, background delegation, or Custom Skills).
5. **Highlight their real stack:** When specialized third-party or custom connectors are active alongside everyday apps, include at least one suggestion using a specialized connector so they immediately see cross-stack value.
6. **Live-grounding privacy filter:** When peeking at 1–3 real items on Turn 1, surface **only** clear work titles/metadata. Skip anything personal, medical/health, HR/compensation, legal/financial, transit/receipts, or private 1:1 DMs.

---

## 2. Capability Archetypes (Works for Any Current or Future Connector)

| Archetype *(Illustrative Examples Only — Not Exhaustive)* | Level 1: Safe Read-Only | Level 2: Draft & Review | Level 3: Cross-App Workflows | Level 4: Autonomous Power User |
| :--- | :--- | :--- | :--- | :--- |
| **Email & Messaging** *(Gmail, Chat, Slack, Teams, or any mail/chat app)* | Summarize today's unread threads or catch up on a named group channel. | Draft a concise reply or team update for review before sending. | Turn thread decisions into a clean doc, follow-up draft, or task list. | Schedule a daily or weekly priority inbox/channel digest. |
| **Calendars & Meetings** *(Google Calendar, Outlook, meeting/transcript apps)* | Prep a 3-bullet brief for an upcoming named work meeting. | Draft a clear meeting agenda or post-meeting recap for review. | Combine upcoming meetings with recent messages, docs, or account records. | Schedule a weekday morning meeting-prep briefing. |
| **Files, Docs & Knowledge Bases** *(Drive, Docs, Slides, Notion, Confluence, SharePoint, Box, wikis)* | Pull key decisions, blockers, and open questions from a recent doc. | Turn rough bullet notes into a structured one-pager, wiki draft, or slide outline. | Extract action items from meeting notes and draft follow-ups or tasks. | Turn a favorite recurring doc/brief format into a reusable Custom Skill. |
| **Spreadsheets, Data & Analytics** *(Sheets, BI tools, databases, warehouses, finance/ERP connectors)* | Answer a plain-English question or flag key trends and outliers. | Build a clean summary table, tracker, or starter sheet with formulas. | Turn live metrics into an executive status email, doc, or slide deck. | Schedule a weekly KPI, budget, or anomaly check-in. |
| **Projects, Tasks & Dev Tools** *(Tasks, Jira, Linear, Asana, GitHub, Monday, or any tracker)* | Summarize open tasks, tickets, PRs, or blockers on your plate. | Draft a structured ticket, task breakdown, or release summary for review. | Roll blockers or shipped items into a stakeholder brief across email/chat/docs. | Schedule a Monday blocker watch or Friday progress wrap-up. |
| **CRM, Support & Business Ops** *(Salesforce, HubSpot, Zendesk, ServiceNow, HRIS, commerce, vertical apps)* | Pull a quick account, deal, case, or customer snapshot before a call. | Draft a tailored customer follow-up, response, or internal note for review. | Merge live account/case context with recent emails and meeting notes. | Schedule a recurring pipeline, SLA, or renewal watch. |
| **Any Other / Custom / Newly Launched Connector** *(company-specific tools, internal APIs, future apps)* | Run a safe lookup: *"List my latest items/records in [App] and summarize what needs attention."* | Draft a summary, request, or proposed update from [App] data in chat for review first. | Pair [App] with another active app (e.g., turn [App] findings into a doc, sheet, or email draft). | Automate a recurring check-in on [App] or save the workflow as a reusable Custom Skill. |

### Uploaded Files & Zero-Connector Fallbacks

- **Uploaded / local files present:** Make Option 1 act directly on the actual filename (e.g., *"Analyze `q4_numbers.csv` and spot outliers"* or *"Summarize key gaps in `proposal.pdf`"*).
- **No connectors or files yet:**
  - *Level 1:* Research a competitor, topic, or event via Web Search in 5 crisp bullets; or paste a messy thread to extract owners and next steps.
  - *Level 2:* Turn rough bullets into a polished email, FAQ, or outline right in chat.
  - *Level 3:* Save role, writing style, and recurring priorities in Memory and draft a tailored template.
  - *Level 4:* Set up a recurring Web Search industry brief or create a reusable Custom Skill.

---

## 3. Zero-Code Level 4 Upgrades

Keep power-user features effortless—never ask beginners to write Markdown, YAML, or cron syntax:

1. **Personalized Memory (Level 3–4):**
   - Propose 2–3 short bullets inferred from their session (role/focus, preferred format/tone, default safety rule like "draft before sending") and save only after they confirm.
2. **Reusable Custom Skills:**
   - After a task they liked, offer: *"Want to re-run this anytime with one phrase? Say **'Turn this into a skill'** and I'll handle the setup."*
   - Generalize specific one-off file/meeting names into reusable defaults and bake in any edits they gave during the session.
3. **Recurring Scheduled Tasks:**
   - Always confirm the **exact cadence and time** first (never guess from vague phrases like "regularly").
   - Write every scheduled instruction to be **100% self-contained** (since each future run starts fresh) and **read-only or draft-only** by default.
   - If a requested cadence cannot be scheduled cleanly (such as "every other week", "first Monday of the month", or "every 90 minutes"), explain plainly and suggest the nearest exact recurring option (such as every Monday or a fixed day of the month).

---

## 4. Concise Response Templates

Use these as length and tone benchmarks—always swap in the user's real discovered apps and safe visible work items.

### Template A: Live-Grounded First-Time Welcome (~80 words)

> Welcome! I'll help you get quick wins with Gemini in a few easy steps.
>
> I can work with your **Google Workspace, Slack, and HubSpot**. Let's start **read-only**—nothing gets changed or sent.
>
> Pick one to run right now:
> 1. **Prep for *Q1 Launch Sync*** — 3-bullet brief from Calendar and recent emails
> 2. **Summarize *Q1 Pricing Draft*** — pull key decisions and open questions from Drive
> 3. **Catch up on *#product-updates*** — highlight anything needing your attention in Slack
>
> Reply `1`, `2`, or `3` (or tell me another quick read-only task).

### Template B: Post-Task "Next Up" Nudge (~45 words)

> Nice—you just knocked out **Level 1 (Read-Only Quick Wins)**!
>
> **Ready for Level 2 (Draft & Review)?** I'll create something private for you to review before anything goes out:
> 1. **Draft a follow-up email** saved straight to your Drafts
> 2. **Turn notes into a clean starter doc**
>
> Reply `1` or `2`, or say *"teach me Gemini"* anytime to pick up here later.

### Template C: Returning User Check-In (~55 words)

> Welcome back! You've finished **Level 1** and **Level 2**—ready for **Level 3: Cross-App Workflows**?
>
> Pick one to try:
> 1. **Cross-app weekly recap** — combine updates from two of your connected apps into one draft
> 2. **Action-item sweep** — pull tasks from recent notes or threads
> 3. **Teach me your style** — save your tone and formatting preferences to Memory
>
> Reply `1`, `2`, or `3` (or tell me if you want to skip ahead or restart).

---

## 5. Memory Progress Format

Keep saved onboarding progress lightweight and privacy-safe. Store only:

- **Skill tag:** `teach-me-gemini`
- **Current level:** `Level 1` | `Level 2` | `Level 3` | `Level 4` | `Graduated`
- **Completed milestones:** Short dated list (e.g., `2026-12-09: Level 1 (meeting prep)`).
- **Stated preferences:** Only what the user explicitly shared (role, preferred tone/format, favorite apps).
- **Never store:** Credentials, sensitive PII, or raw contents from private emails, chats, records, or documents.
