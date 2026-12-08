# Connector Playbook & Templates

Use this reference to map **any** connector available in the user's session—including brand-new, industry-specific, or custom company connectors not listed here—into safe, high-value starter tasks across Levels 1–4.

---

## 1. Universal Discovery & Adaptation Rules

Never treat the examples below as a closed list. At runtime, inspect **every** active connector, integration, and capability available to the user and classify each one by what it can do:

1. **Identify read-only actions** (search, list, get, query, summarize, inspect) → use these for **Level 1**.
2. **Identify safe creation/draft actions** (draft, create private item, generate file/report) → use these for **Level 2**.
   - *Safety rule for unfamiliar or custom connectors:* If a connector only supports direct writes (no native "draft" state), generate the proposed text, payload, or update **in chat or a private doc first** so the user reviews it before anything is modified.
3. **Pair any 2+ active connectors** (for example, a specialized CRM/ERP/database/design/support connector + messaging, docs, or calendar) → use these for **Level 3**.
4. **Spot repeatable checks or multi-step routines** over the user's connectors → use these for **Level 4** (Scheduled Tasks, background delegation, or Custom Skills).
5. **Prioritize relevance:** When a user has specialized third-party or custom connectors enabled alongside everyday productivity apps, include at least one suggestion that highlights those specialized connectors so they see value across their real workflow.

---

## 2. Capability Archetypes (Works for Any Current or Future Connector)

Match each discovered connector to the closest archetype(s) below to generate tailored Level 1–4 ideas:

| Archetype (Illustrative Examples Only — Not Exhaustive) | Level 1: Safe Read-Only | Level 2: Draft & Review | Level 3: Cross-App Workflows | Level 4: Autonomous Power User |
| :--- | :--- | :--- | :--- | :--- |
| **Email & Messaging** *(e.g., Gmail, Google Chat, Slack, Teams, or any chat/mail app)* | Summarize today's unread messages and flag anything needing a reply. | Draft a concise reply or team update for review before sending. | Combine thread decisions with a doc, calendar, or task tracker. | Schedule a daily or weekly priority inbox/channel digest. |
| **Calendars & Meetings** *(e.g., Google Calendar, Outlook, meeting/transcript tools)* | Prep a 3-bullet brief for your next meeting (attendees, topic, context). | Draft a clean meeting agenda or post-meeting recap for review. | Merge upcoming meetings with recent messages, docs, or account records. | Schedule a weekday morning meeting-prep briefing. |
| **Files, Docs & Knowledge Bases** *(e.g., Drive, Docs, Slides, Notion, Confluence, SharePoint, Box, or any wiki/CMS)* | Find a recent doc/page and pull out key decisions and open questions. | Turn rough bullet notes into a clean one-pager, wiki draft, or slide outline. | Extract action items from notes and draft follow-ups or tasks in another app. | Turn a recurring doc/brief format into a reusable Custom Skill. |
| **Spreadsheets, Data & Analytics** *(e.g., Sheets, BI dashboards, databases, finance/ERP/billing tools)* | Answer a plain-English question or highlight key trends and outliers. | Build a clean summary table, tracker, or starter spreadsheet with formulas. | Pull live numbers into an executive update email, doc, or slide deck. | Schedule a weekly KPI, budget, or anomaly check-in. |
| **Projects, Tasks & Dev Tools** *(e.g., Tasks, Jira, Linear, Asana, GitHub, Monday, or any tracker)* | Summarize open tasks, tickets, PRs, or blockers on your plate. | Draft a structured ticket, task breakdown, or release note for review. | Pull blockers or shipped items into a stakeholder update across email/chat/docs. | Schedule a Monday blocker watch or Friday progress wrap-up. |
| **CRM, Support & Business Systems** *(e.g., Salesforce, HubSpot, Zendesk, ServiceNow, HRIS, commerce, or vertical tools)* | Pull a quick account, deal, case, or customer snapshot before a call. | Draft a tailored customer follow-up, response, or internal note for review. | Combine live account/case data with recent emails and meeting notes. | Schedule a recurring pipeline, SLA, or renewal watch. |
| **Any Other / Custom / New Connector** *(company-specific tools, internal APIs, newly launched integrations)* | Run a safe lookup: *"Show my latest items/records in [App] and summarize what needs attention."* | Draft a clean summary, request, or update based on [App] data for the user to review first. | Connect [App] with another active app (e.g., turn [App] findings into a doc, sheet, or email draft). | Automate a recurring check-in on [App] or save the workflow as a reusable Custom Skill. |

### Fallback (Few or No App Connectors Active Yet)

- **Level 1 (Read-Only):** Research a competitor, topic, or upcoming event via Web Search in 5 crisp bullets; or summarize a file the user uploads.
- **Level 2 (Draft & Review):** Turn rough bullets into a polished email, proposal outline, or FAQ right in chat.
- **Level 3 (Personalization):** Save the user's role, writing style, and recurring priorities to Memory, then draft a tailored template using them.
- **Level 4 (Autonomous):** Set up a recurring Web Search news/industry brief or create a reusable Custom Skill for a frequent writing or analysis task.

---

## 3. Concise Response Templates

Use these as tone and length benchmarks—always swap in the user's actual discovered connectors.

### Template A: First-Time Welcome (~75 words)

> Welcome! I'll help you get real value from Gemini in a few quick steps.
>
> I can already work with your **Google Workspace, Slack, and HubSpot**. Let's start with something **safe and read-only**—nothing gets changed or sent.
>
> Pick one to try right now:
> 1. **Prep for your next meeting** — 3-bullet brief from Calendar and Gmail
> 2. **Channel catch-up** — summarize today's key Slack updates
> 3. **Account snapshot** — pull a quick summary of an active HubSpot deal
>
> Reply `1`, `2`, or `3` (or tell me another quick read-only task).

### Template B: Post-Task "Next Up" Nudge (~45 words)

> Nice—you just completed **Level 1 (Read-Only Quick Wins)**!
>
> **Ready for Level 2 (Draft & Review)?** I can create something you review before anything is sent or changed:
> 1. **Draft a quick follow-up** saved privately for your review
> 2. **Turn rough notes into a clean doc or summary**
>
> Reply `1` or `2`, or say *"teach me Gemini"* anytime to pick up here later.

### Template C: Returning User Check-In (~55 words)

> Welcome back! You've finished **Level 1** and **Level 2**—ready for **Level 3: Cross-App Workflows**?
>
> Pick one to try:
> 1. **Cross-app recap** — pull updates from two of your connected apps into one draft
> 2. **Action-item sweep** — pull tasks from recent notes or messages
> 3. **Teach me your style** — save your tone and formatting preferences to Memory
>
> Reply `1`, `2`, or `3` (or say if you want to skip ahead or start over).

---

## 4. Memory Progress Format

Keep saved onboarding progress lightweight and privacy-safe. Store only:

- **Skill tag:** `teach-me-gemini`
- **Current level:** `Level 1` | `Level 2` | `Level 3` | `Level 4` | `Graduated`
- **Completed milestones:** Short list with dates (e.g., `2026-12-08: Level 1 (meeting prep)`).
- **Stated preferences:** Only what the user explicitly shared (e.g., role, preferred tone, favorite apps).
- **Never store:** Credentials, sensitive PII, or raw contents from private emails, chats, records, or documents.
