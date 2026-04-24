# Page Structure — Section-by-Section Spec

Hand this to your dev in Cursor/Anti-Gravity. This is a structural/IA spec — it tells the dev what sections exist, what each one is for, what content blocks live inside it, and how they stack. Copy lives in `02-landing-copy.md`. Agent specs live in `07-agent-catalog.md`.

**Stack assumption:** single-page long-form landing page, mobile-first responsive, no top nav, single conversion action (buy button). Anchor links from CTAs are optional; sticky-on-scroll bottom CTA on mobile is recommended.

---

## Section 1 — Urgency Bar (sticky top)

**Role:** immediate price anchor + urgency cue.
**Layout:** full-width thin band, ~48px tall, coral background, white centered text.
**Content:** discount claim ("LIMITED TIME: FOUNDING MEMBER PRICING").
**Behavior:** sticky on scroll (desktop only; hide on mobile to save viewport).

---

## Section 2 — Hero

**Role:** hook + qualify + first CTA in <5 seconds.
**Layout:** centered single column, ~680px max-width, generous vertical padding (120px top, 80px bottom on desktop).

**Stack:**
1. Eyebrow line — small caps, coral (~14px, letter-spacing 0.1em)
2. H1 headline — bold, 56–64px desktop / 36px mobile
3. Subhead — regular weight, 18–20px, 1.5 line height, muted-black
4. Primary CTA button (see CTA spec below)
5. Risk-reversal microcopy — 14px gray text under button

**No hero image.** Keep it text-only so the fold is fast and stays focused on the hook. The product visual comes immediately after.

---

## Section 3 — Social Proof Bar (dark)

**Role:** credibility signal.
**Layout:** full-width, black background, white text, ~72px tall.
**Content:** "AS SEEN IN" label + 4–6 logos (publications, podcasts, or client logos). If you have none yet, use "TRUSTED BY OPERATORS AT" with anonymized company-size language ("25+ franchise groups", "40+ agencies", etc.) instead of logos. Never fabricate publication logos.

---

## Section 4 — Introducing (product reveal)

**Role:** name the product, show the artifact.
**Layout:** centered column.

**Stack:**
1. Eyebrow — "INTRODUCING"
2. H2 — product name (e.g., "The Claude Operator Bundle") with one colored word (coral) for emphasis
3. One-sentence promise, 18px
4. **Product hero image** — composite mockup: a laptop showing a Claude conversation, with the bundle's 10 agent "cards" arranged around it. Style: clean, minimalist, warm coral accent tones. No pixel art.
5. Primary CTA repeat
6. Stripe/payment logos strip (small, centered, gray)

---

## Section 5 — Three "With Ease" Blocks

**Role:** address the three objections in order — "can I install it?", "will it work for my business?", "can I customize it?"

**Layout:** three alternating 2-column rows, each ~400px tall on desktop.
- Row 1: image-left, text-right
- Row 2: text-left, image-right
- Row 3: image-left, text-right

**Block template:**
- Eyebrow (small caps coral)
- H3 (32–40px)
- 2–3 sentence body
- Secondary CTA button
- Risk-reversal microcopy

**Section titles:**
1. "Install In 1 Command, Run In 5 Minutes" — installation simplicity
2. "Built For Every Kind Of Operator" — breadth/applicability
3. "Your Brand, Your Voice, Your Workflow" — customizability

Each block has its own visual: mockup of the install, an animated grid of industries/verticals, a before/after of a branded output.

---

## Section 6 — How It Works (dark, 3 steps)

**Role:** show the low-effort flow.
**Layout:** full-width dark (#111) section, centered H2, then 3 white cards in a horizontal row (stack vertically on mobile).

**Cards:**
1. Step One: Install
2. Step Two: Describe Your Business
3. Step Three: Run & Review

Each card: coral "STEP ONE/TWO/THREE" label, bold card title, 2-sentence description.

---

## Section 7 — "This Is For You If…"

**Role:** avatar qualification + pain echo.
**Layout:** 2-column on desktop (text-left, image-right), single column on mobile.

**Stack (left column):**
- H2: "This Is For You If…"
- Subhead in pill-shaped gray box: one continuation sentence
- 4 checkmark bullets (each 2–3 sentences, pain-focused)

**Right column:** a stacked screenshot mockup — a tablet/phone showing an agent output, half-behind a card grid of the 10 agents.

---

## Section 8 — Benefits Grid (6 cards)

**Role:** reframe features as ROI/outcome claims.
**Layout:** 3-column × 2-row grid on desktop, 1-column stack on mobile.

**Each card:**
- Pastel-colored square icon tile (~240px on desktop): light green, light blue, light purple — rotate the three colors in a pattern
- Simple line-art icon (stopwatch, chart, cube, pen, funnel, magnifier — same aesthetic as reference)
- H4 card title (bold, 18px)
- 4–5 line body copy

Section titled with H2 "What If Your Ops Team Ran Itself?" + subhead pointing to "6 things that shift the moment you plug this in."

---

## Section 9 — "Just Imagine…" (future-pacing)

**Role:** emotional aspirational pivot.
**Layout:** 2-column (text left, product mockup right). Light cream background.

**Stack (left):**
- Small H2 "Just Imagine For A Minute…"
- Pill subhead
- 4 checkmark bullets, each painting a future-state scene ("Imagine walking into Monday with every proposal already drafted…")

---

## Section 10 — Primary Offer CTA Block

**Role:** mid-page conversion moment. Re-hook before the long "What's Included" breakdown.
**Layout:** centered column, eyebrow + H2 + product mockup + CTA + Stripe logos.

This is essentially a repeat of the Introducing section with fresh framing copy. Critical — don't skip it; it catches the scroller who wants to buy before reading every agent description.

---

## Section 11 — "What's Included?" Long Breakdown

**Role:** value-stack reveal. One full section per agent.
**Layout:** dark H2 banner at the top, then 7 alternating 2-column rows (one per core agent), same pattern as Section 5.

**Row pattern:**
- Image side: agent "card" mockup — a stylized UI card with the agent's name and a visual motif
- Text side: eyebrow ("AGENT NAME"), H3 (outcome-framed title), 3-sentence description, secondary CTA, risk-reversal microcopy

The seven core agents:
1. Client Intake Agent → "Turn every inquiry into a qualified, triaged lead"
2. Proposal Builder Agent → "Ship polished proposals in 10 minutes, not 2 hours"
3. Meeting Intelligence Agent → "Walk into every meeting 10 minutes prepared"
4. SOP Generator Agent → "Document your business faster than you can explain it"
5. Support Response Agent → "Handle inbound support at 3x speed without losing your tone"
6. Hiring & Onboarding Agent → "Go from 'we need to hire' to 'first interview scheduled' in one afternoon"
7. Ops Reporter Agent → "Know what's happening in your business before Monday morning"

Full copy in `02-landing-copy.md`.

---

## Section 12 — Bonuses (coral background)

**Role:** stack perceived value with high-impact bonuses.
**Layout:** full-width coral section. H2 headline + subhead. Then 3 stacked bonus rows in white cards (full-width, each card has image-left + text-right inside).

**Bonuses:**
1. Operations Orchestrator Agent — "Run your whole ops stack on autopilot"
2. Custom Agent Builder Template — "Build agents for problems we didn't predict"
3. Lifetime Free Updates — "Every new agent and refinement, pushed to you automatically"

---

## Section 13 — Avatar Confirm List

**Role:** secondary identity echo before pricing.
**Layout:** centered H2 + 2 rows × 3 columns of checkmark labels.

**H2:** "So if you're one of the following:"
**6 labels:**
- Franchise Owners, Multi-Unit Operators
- Agency Owners, Consultants
- SMB Founders, Owner-Operators
- Service Business Leaders
- COOs, Operations Directors
- Fractional Operators, Integrators

Closing line below: "…then leaving this page could cost you another quarter of doing the work yourself."

---

## Section 14 — Pricing (coral background, single card)

**Role:** conversion.
**Layout:** full-width coral background. H2 headline. Optional review quote below H2. Then a single large centered white card (max-width 440px, full-width on mobile).

**Card contents:**
- Coral pill "Regular $197 (Save $150)" at the top
- Sub-label: "Run Your Own Business"
- Huge price: $47
- Feature list (checkmarks) — all 7 core agents + 3 bonuses
- CTA button: "YES, I NEED THIS!"
- Risk-reversal microcopy: "Risk-free 14-day money-back guarantee"
- Stripe/payment logos strip below

---

## Section 15 — Guarantee Badge (optional full-width)

**Role:** hammer home risk-reversal right before the FAQ.
**Layout:** 2-column — left: circular "14-Day Guarantee" badge graphic; right: 3-paragraph guarantee statement signed by the founder.

---

## Section 16 — FAQ

**Role:** handle last-mile objections.
**Layout:** 2-column. Left: "You've Got Questions? We've Got Answers." H2 + short body + CTA + risk-reversal. Right: 8-question accordion (collapsed by default, expand on click).

Full Q&A in `04-faq.md`.

---

## Section 17 — Legal Footer

**Role:** ads compliance.
**Layout:** full-width dark section.

**Contents:**
- Platform disclaimers (Meta/Facebook not endorsed)
- Earnings disclaimer (multi-paragraph, standard ads-compliance language)
- Copyright line with current year
- Legal links: Privacy, Terms, Refund Policy, Cookie Policy, Earnings Disclaimer
- Support email

**This section is non-negotiable if you're running Meta/Google paid ads.**

---

## CTA button spec (applies to every button on the page)

- Shape: pill or slightly rounded rect (~8px radius)
- Color: black background, white text on light sections; coral background, white text on dark sections
- Size: padding 20px vertical × 36px horizontal, min-width 280px
- Primary label format: two lines — "Yes, I Need This!" on line 1, "Get Instant Access For Only $47" on line 2 (smaller, lighter weight)
- Secondary label format (inline buttons mid-page): single line, "Yes, I Need This!" only
- Hover: darken 10%, translate -2px Y, soft shadow
- Active: translate 0, shadow removed

---

## Risk-reversal microcopy (applies under every CTA)

- Text: "Risk-free 14-day money-back guarantee"
- Color: gray-600
- Size: 14px
- Spacing: 12px below button

---

## Conversion-critical rules

1. **Every section must have a CTA** except the urgency bar, social proof bar, and FAQ.
2. **Risk-reversal under every CTA.** No exceptions.
3. **Price visible in ≥3 buttons** on the page (hero, mid-page, pricing).
4. **Mobile: sticky bottom CTA bar** that appears after hero-scroll. Label: "Get Instant Access — $47".
5. **Page load: <2s LCP.** No heavy hero video. Lazy-load all below-fold images.
6. **Exit-intent popup (desktop only):** optional but worth testing — offer a free PDF ("The 7 Ops Bottlenecks Killing Your Business") for email capture on pages they bounce from.
