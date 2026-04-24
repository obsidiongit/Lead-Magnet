# Strategy Brief — B2B Claude Ops Bundle

A one-page strategy doc to orient the dev/designer/copy editor before anyone touches the landing page. Everything downstream (page structure, copy, bundle contents) derives from this.

---

## The competitive context

A B2C creator-economy operator is running a long-form single-page offer at $37/$67 selling "Claude builds you a digital product to sell." It's reported to be doing 3–4x ROAS on paid traffic and ~$1k/day. The page works because the structure is disciplined: pain-led hook, aggressive value-stack, license-gated upsell, repeat CTAs, risk-reversal under every button, explicit ads-compliance footer.

We are **not** cloning that page. We're applying the same proven conversion architecture to a **different buyer with a different pain** and building an original product and page around it.

---

## The buyer we're selling to

**Primary:** SMB owners (10–100 employees), mid-market operators, and franchise owners/operators.
**Secondary:** Consultants and fractional operators who serve those businesses.

**Why this buyer, not the B2C creator:**

- B2B buyers are less price-sensitive at sub-$100 tickets. The same hook that converts at $37 for B2C converts at $47 for B2B with little friction.
- B2B email lists are more valuable long-term. A $47 buyer who stays on the list gets remarketed to with higher-ticket products and services later.
- The product genuinely solves a broader, more painful problem for B2B operators than for solo creators.

**What this buyer feels every day:**

1. "I'm still doing too much in the weeds of my own business."
2. "My ops team is buried. Hiring more is expensive and slow."
3. "I'm paying for 8 SaaS tools and still writing proposals by hand on Sunday nights."
4. "I know AI can help but I don't have time to figure out how."
5. "ChatGPT gives me mediocre drafts. I need outputs I can actually ship."

That last line is the wedge. Give them outputs they can ship without rewriting.

---

## The hook

**Headline direction:** "Stop being the bottleneck in your own business."

**Subhead direction:** 10 plug-and-play Claude agents that handle client intake, proposals, meeting prep, SOPs, support, hiring, and reporting — so you stop doing the work and start running the business.

**Why this hook beats the alternatives:**

- "Save time with AI" → too generic, no pain.
- "Replace your SaaS stack" → too feature-y, doesn't sell outcome.
- "Stop being the bottleneck" → names the exact feeling SMB owners have at 9pm on Sunday. Pain + identity + implicit aspiration.

---

## The offer structure

Same 7 + 3 architecture as the reference (7 core + 3 bonuses = "10 agents" in the marketing), but different contents:

**Core agents (7):**
Client Intake • Proposal Builder • Meeting Intelligence • SOP Generator • Support Response • Hiring & Onboarding • Ops Reporter

**Bonuses (3):**
Operations Orchestrator (sequences the 7) • Custom Agent Builder Template (extensibility) • Lifetime Free Updates

Full contents spec in `07-agent-catalog.md`.

---

## Pricing architecture

Single tier. Simple.

| Detail | Value |
|---|---|
| **Price** | $47 (one-time) |
| **Anchor price** | ~$197 (shown as "Regular $197 — Save $150") |
| **Guarantee** | 14-day money-back, no questions asked |
| **Delivery** | Instant digital access after Stripe checkout |

**Rationale:**

- B2B buyers don't flinch at sub-$50 for a "proven ROI" pitch.
- Single tier eliminates decision friction on the page — one button, one price, one action.
- If ad testing shows resistance, drop to $37 — do not go below. $37 is the Facebook/Meta sweet spot for impulse checkout.

> **No agency funnel. No strategy call. No multi-tier upsell.** The product stands alone. Revenue comes from volume + the email list built from checkout.

---

## What we are explicitly NOT doing

- Not copying the reference's copy, headlines, or body text. Structure inspires; wording is ours.
- Not using the reference's pixel-art agent characters or specific imagery. We'll use a clean product-mockup aesthetic (Notion/Claude-style UI screenshots).
- Not claiming "passive income" or "make money while you sleep" — that's B2C creator-economy territory and triggers Meta ad rejections in the B2B vertical.
- Not running without a visible earnings/results disclaimer. Keep the ads-compliance footer.

---

## Success metrics

- **Primary:** ROAS on cold paid traffic. Target 2.5x in week 1, 3x+ by week 4.
- **Secondary:** Email list growth rate — every checkout = one email captured.
- **Conversion rate:** Cold traffic → checkout. Target 2–4% on landing page.
- **Refund rate:** Target <5% within the 14-day window.

---

## File map

- `00-strategy-brief.md` — this doc
- `01-page-structure.md` — section-by-section IA spec for the dev
- `02-landing-copy.md` — all copy, section by section, ready to paste
- `04-faq.md` — FAQs
- `05-design-system.md` — colors, typography, layout grid
- `07-agent-catalog.md` — the 10 agents in full detail (canonical spec)
- `product-brief.md` — product overview and business context
- `project_requirements.md` — technical requirements for the build
- `style_guide.md` — visual design system
