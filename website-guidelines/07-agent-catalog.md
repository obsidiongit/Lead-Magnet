# Agent Catalog — The 10 Agents

> **Source of truth** for every agent in the bundle. All other docs (copy, page structure, FAQ) should reference this file when describing agent functionality.

**Delivery format:** Each agent is a Claude Skill — a pre-built system prompt + structured input form + example outputs + usage instructions. Buyers import them into Claude via the desktop app or web app in one action.

**Bundle structure:** 7 core agents + 3 bonuses = "10 agents" in the marketing.

---

## Core Agent 1 — Client Intake Agent

**One-liner:** Turn every inquiry into a qualified, triaged lead.

**What it does:** Converts inbound leads into qualified, triaged, CRM-ready records with a suggested next action and a draft follow-up.

**Inputs:** A lead email, form submission, LinkedIn DM, or discovery-call transcript. Optionally, the buyer's qualification criteria (industry, deal-size minimum, geography, etc.).

**Outputs:**
- Structured CRM record (name, company, role, contact info, source, notes)
- Qualification score (A/B/C or 1–10) with reasoning
- Suggested next step (auto-qualify, request more info, route to sales, archive)
- Draft follow-up email in the buyer's voice

**Why they want it:** Every SMB leader loses leads because intake is manual and slow. This cuts the inquiry-to-follow-up loop from days to minutes.

**Sample trigger:**
```
Run the Intake Agent on this email:
[paste email]

Use my qualification criteria from my profile.
Output the CRM record, score, next step, and follow-up draft.
```

---

## Core Agent 2 — Proposal Builder Agent

**One-liner:** Ship polished proposals in 10 minutes, not 2 hours.

**What it does:** Drafts branded, client-specific proposals from discovery notes.

**Inputs:** Discovery-call notes or written brief, your service menu, your pricing rules, optional competitor context.

**Outputs:**
- Branded proposal doc: cover letter, problem summary, scope, approach, timeline, team, pricing, terms
- Pre-addressed objection-handling section based on cues in the discovery notes
- Separate "internal notes" memo flagging proposal risks and stretch-pricing opportunities

**Why they want it:** Custom proposals eat 2–4 hours per deal. Most owners either avoid bidding or ship rushed work. This gets proposal-out-the-door time under 15 minutes.

**Sample trigger:**
```
Draft a proposal for [client name] based on these notes:
[paste notes]

Service type: [type]
Pricing range: [range]
Include three scope tiers and flag any objections you expect.
```

---

## Core Agent 3 — Meeting Intelligence Agent

**One-liner:** Walk into every meeting 10 minutes prepared.

**What it does:** Two modes — pre-meeting briefing and post-meeting recap.

**Inputs (pre-meeting):** Meeting title, participants, optional calendar context, CRM link or account notes.
**Inputs (post-meeting):** Transcript (from Zoom/Fathom/Otter/Granola) or voice-memo dump.

**Outputs (pre):**
- One-page brief: account history, open threads, relevant news, talking points, questions to ask, risks to watch
- Opener/closer one-liner suggestions

**Outputs (post):**
- Clean action items with owners and dates
- Follow-up email draft
- CRM update strings (paste-ready)
- Calendar hold suggestions for any "next meeting" commitments

**Why they want it:** Owners and operators go into 8–15 meetings a week under-prepared. Post-meeting hygiene is worse. Fixing both is a compounding leverage win.

**Sample trigger:**
```
Pre-brief me for tomorrow's meeting with [client/person].
Here are my notes on the account: [paste notes]
Give me talking points, risks, and an opener.
```

---

## Core Agent 4 — SOP Generator Agent

**One-liner:** Document your business faster than you can explain it.

**What it does:** Turns rough explanations of a process into clean, shareable SOP docs.

**Inputs:** A voice memo, rough bullets, or a loose verbal walkthrough of the process.

**Outputs:**
- Formatted SOP: overview, when to run it, who owns it, tools required, numbered steps, checkpoints, failure modes, KPIs
- Quick-reference one-page version for the person actually running it
- Suggestions for which steps could be further automated

**Why they want it:** Documentation is the #1 thing SMBs promise to do and never ship. This removes the excuse.

**Sample trigger:**
```
Here's how we handle new employee setup:
[paste rough notes or transcript]

Turn this into a clean SOP with numbered steps, owner assignments, and checkpoints.
```

---

## Core Agent 5 — Support Response Agent

**One-liner:** Handle inbound support at 3x speed without losing your tone.

**What it does:** Drafts support responses matching tone and routing rules, flags edge cases.

**Inputs:** Inbound ticket or customer email, optional KB/FAQ reference docs, tone-of-voice guide.

**Outputs:**
- Draft reply (3 length options: short/standard/long)
- Confidence score — if low, routes to human with "here's what's unclear"
- KB gap flag if the same question comes up repeatedly
- Tagging/prioritization suggestions

**Why they want it:** Support eats CX team time disproportionately. This protects the tone while cutting reply time 3x.

**Sample trigger:**
```
Draft a reply to this support ticket:
[paste ticket]

Use my brand voice guide. Flag if you're less than 80% confident on the answer.
```

---

## Core Agent 6 — Hiring & Onboarding Agent

**One-liner:** Go from "we need to hire" to "first interview scheduled" in one afternoon.

**What it does:** Full pre-hire and onboarding package from a role description.

**Inputs:** Rough description of the role, what "good" looks like, reporting structure.

**Outputs:**
- Job description (market-rate, honest tone, no HR-speak)
- Screening rubric (the 5–7 things that actually predict fit)
- 10 structured interview questions with scoring criteria
- 30-day / 60-day / 90-day onboarding plan
- Day 1 checklist (tools, access, people to meet, docs to read)

**Why they want it:** Hiring is the most expensive thing a small business does badly. This doesn't replace a hiring manager but it raises the floor of quality dramatically.

**Sample trigger:**
```
I need to hire a [role title] reporting to [manager].
Here's what "good" looks like: [description]

Give me the full package: JD, screening rubric, interview questions, and a 30/60/90 onboarding plan.
```

---

## Core Agent 7 — Ops Reporter Agent

**One-liner:** Know what's happening in your business before Monday morning.

**What it does:** Weekly executive ops report.

**Inputs:** Access to CRM, email, calendar, and optionally finance/Slack. Buyer sets the KPI list once.

**Outputs:**
- One-page weekly report: key metrics with week-over-week delta, anomalies, wins, risks, decisions needed, staff updates
- Short "what to do this week" action list ranked by impact
- Optional "what to tell the team" paragraph for all-hands

**Why they want it:** Most SMB owners operate in a fog. A disciplined weekly pulse is worth more than any single agent on the list.

**Sample trigger:**
```
Run the weekly ops report.
Pull from: [CRM], [email], [calendar], [Slack].
KPIs to track: [list].
Flag anything that changed more than 15% week-over-week.
```

---

## Bonus 1 — Operations Orchestrator Agent

**One-liner:** The meta-agent that runs your entire back office on a weekly rhythm.

**What it does:** Sequences the 7 core agents into an automated operating cadence.

**Inputs:** Buyer's desired operating rhythm (daily/weekly/monthly tasks, which agents run when, what triggers human review).

**Outputs:**
- Weekly operating cadence mapped to agents
- Triggered runs of downstream agents on schedule
- Exception flags — only pings the owner when something breaks the pattern

**Why they want it:** Ops work is rhythmic, not reactive. This is what turns a pile of individual agents into a functioning back office. Without it, the buyer has 7 tools; with it, they have a system.

**How it works in practice:**
- Friday: Compile the ops report
- Monday: Summarize last week's meetings, draft pending proposals
- Tuesday: Process new leads through intake
- Wednesday: Check support queue, flag SOP gaps
- Owner sets the cadence once; the Orchestrator runs it on autopilot

---

## Bonus 2 — Custom Agent Builder Template

**One-liner:** Build your own agents for problems we didn't predict — no prompt engineering required.

**What it does:** A plug-and-play framework for spinning up bespoke agents.

**Inputs:** Answers to 5 structured questions:
1. What's the task?
2. What's the input?
3. What's the output?
4. What's "good" vs "bad"?
5. What examples can you show?

**Outputs:**
- A new agent configured and ready to run
- Auto-generated system prompt
- Starter test cases
- Integration hooks into the Orchestrator

**Why they want it:** You're not just delivering 10 agents — you're delivering the ability to make infinite agents. The buyer who outgrows the bundle doesn't churn; they extend it. This is the highest perceived-value item in the bonus stack.

---

## Bonus 3 — Lifetime Free Updates

**One-liner:** Every new agent and every refinement, pushed to you automatically — forever.

**What it delivers:**
- Every time a new agent is shipped or an existing one is refined, the buyer gets the update automatically
- New agents added to the bundle as Claude's capabilities evolve
- Bug fixes and prompt improvements rolled out without buyer action

**Why they want it:** Converts a one-time $47 purchase into an ongoing relationship without subscription friction. Keeps the bundle relevant as AI capabilities evolve. Every update is a reason to re-engage.

**Why it matters for marketing:** This is the "insurance policy" bonus — it removes the objection "what if this gets outdated in 3 months?" and reframes the $47 as an investment with compounding returns.

---

## Agent Catalog — Summary Table

| # | Agent | Category | Core Pain It Solves |
|---|---|---|---|
| 1 | Client Intake Agent | Sales & CRM | Leads die because follow-up is too slow |
| 2 | Proposal Builder Agent | Sales & Revenue | Proposals take too long so deals get skipped |
| 3 | Meeting Intelligence Agent | Productivity | Under-prepared meetings, no follow-through |
| 4 | SOP Generator Agent | Operations | Processes live in the owner's head, not on paper |
| 5 | Support Response Agent | Customer Experience | Support replies are slow and inconsistent |
| 6 | Hiring & Onboarding Agent | People Ops | Hiring is expensive and poorly structured |
| 7 | Ops Reporter Agent | Executive Visibility | Owner operates blind without regular reporting |
| B1 | Operations Orchestrator | Systems & Automation | Agents exist but nobody runs them consistently |
| B2 | Custom Agent Builder | Extensibility | Buyer's unique workflows aren't covered |
| B3 | Lifetime Free Updates | Longevity | Fear of paying for something that gets outdated |

---

## Delivery Notes

- **Format:** Claude Skills (system prompt + structured input + examples + instructions)
- **Install:** One-click import via Claude desktop app or web app
- **Setup time:** Under 5 minutes for full bundle install; first useful output within 15 minutes
- **Customization:** Each agent learns the buyer's tone, templates, and approval gates on first use
- **No dependencies:** Works with whatever tools the buyer already uses (Gmail, Slack, CRM, etc.)
- **No API keys, no plugins, no terminal commands**
