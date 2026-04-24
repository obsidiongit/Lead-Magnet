# Project Requirements

---

## Overview

Single-page long-form landing page for a $47 AI agent bundle. Built with Next.js (React), deployed on Vercel. Front-end only — no backend, no payment integration, no email capture wiring in this phase.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js (App Router) |
| Language | TypeScript |
| Styling | Vanilla CSS (CSS Modules or global stylesheet) |
| Fonts | Self-hosted Inter (Latin subset) — no Google Fonts render-blocking |
| Deployment | Vercel |
| Images | WebP/AVIF, lazy-loaded below fold |

**No Tailwind. No UI libraries. No external component frameworks.**

---

## Page Structure — 17 Sections in Order

The page is a single vertical scroll. No navigation, no routing, no multi-page structure. One conversion action: buy button.

| # | Section | Background | Layout | CTA |
|---|---|---|---|---|
| 1 | Urgency Bar | Coral | Full-width thin band, sticky desktop | No |
| 2 | Hero | White | Centered single column, ~680px | Yes |
| 3 | Social Proof Bar | Dark/Black | Full-width logos or trust text | No |
| 4 | Product Reveal ("Introducing") | White | Centered column + product mockup | Yes |
| 5a | Ease Block — Install | White | 2-col: image left, text right | Yes |
| 5b | Ease Block — Any Niche | Cream | 2-col: text left, image right | Yes |
| 5c | Ease Block — Customize | White | 2-col: image left, text right | Yes |
| 6 | How It Works (3 steps) | Dark | 3 white cards, horizontal row | No |
| 7 | "This Is For You If…" | White | 2-col: text left, image right | No |
| 8 | Benefits Grid (6 cards) | White/Cream | 3×2 grid | No |
| 9 | "Just Imagine…" | Cream | 2-col: text left, mockup right | No |
| 10 | Mid-Page CTA Block | White | Centered column + mockup | Yes |
| 11 | What's Included (7 agents) | Alternating | 7 × 2-col alternating rows | Yes (each) |
| 12 | Bonuses (3) | Coral | 3 white cards on coral background | Yes |
| 13 | Avatar Confirm List | White | Centered H2 + 2×3 checklist grid | No |
| 14 | Pricing Card | Coral | Single centered white card | Yes |
| 15 | Guarantee | White | 2-col: badge left, text right | No |
| 16 | FAQ | White | 2-col: headline+CTA left, accordion right | Yes |
| 17 | Legal Footer | Dark | Full-width disclaimers + links | No |

---

## Functional Requirements

### CTA Buttons
- Every CTA links to the same destination (placeholder `#checkout` for now — Stripe link wired later)
- Primary CTA label: two-line — `Yes, I Need This!` + `Get Instant Access For Only $47`
- Secondary CTA label: single-line — `Yes, I Need This!`
- Risk-reversal microcopy (`Risk-free 14-day money-back guarantee`) appears under every CTA

### Sticky Mobile CTA
- Full-width coral bar at bottom of viewport
- Appears after scrolling past the hero section
- Label: `Get Instant Access — $47`
- Links to `#checkout`

### FAQ Accordion
- 8 questions, all collapsed by default
- Click to expand/collapse with smooth height transition
- Chevron icon rotates 180° on open
- Proper accordion group behavior (only one open at a time optional — test both)

### Scroll Animations
- Fade-in on H2 headings and card groups (opacity 0→1, translateY 20px→0, 0.5s ease)
- Triggered on scroll into viewport (IntersectionObserver)
- No parallax. No scroll-jacking. No auto-play video.

### Urgency Bar
- Sticky on desktop (stays at top on scroll)
- Hidden on mobile (saves viewport space)

---

## Responsive Behavior

| Element | Desktop | Mobile |
|---|---|---|
| Urgency bar | Sticky visible | Hidden |
| 2-column sections | Side-by-side | Stacked (text first) |
| Benefits grid | 3×2 | 1-column stack |
| Pricing card | Centered, max-width 440px | Full-width with padding |
| Sticky CTA bar | Hidden | Visible after hero scroll |
| FAQ | 2-column (CTA left, accordion right) | Stacked |

**Breakpoints:**
- Desktop: ≥1024px
- Tablet: 768–1023px
- Mobile: <768px

---

## Performance Budget

| Metric | Target |
|---|---|
| LCP | <1.8s |
| Total page weight | <1.5MB |
| Hero images | None (text-only hero) |
| Below-fold images | Lazy-loaded, WebP/AVIF |
| Fonts | Self-hosted Inter, Latin subset, preloaded |
| Critical CSS | Inline for hero + first scroll viewport |

---

## SEO & Compliance

### Meta Tags
- Descriptive `<title>` with product name and value proposition
- `<meta name="description">` with compelling summary
- Open Graph tags (og:title, og:description, og:image)
- `<meta name="robots" content="index, follow">`

### Semantic HTML
- Single `<h1>` in hero section
- Proper heading hierarchy (H1 → H2 → H3 → H4)
- Semantic elements: `<header>`, `<main>`, `<section>`, `<footer>`
- Every interactive element has a unique `id`

### Ads Compliance (Legal Footer)
- Meta/Facebook platform disclaimer
- Earnings/results disclaimer
- Anthropic/Claude non-affiliation disclaimer
- Copyright line with current year
- Links to: Privacy Policy, Refund Policy, Terms & Conditions, Cookie Policy, Earnings Disclaimer
- Support email

---

## Content & Imagery

### Copy
- All section copy is defined in `02-landing-copy.md` — single-tier $47 pricing, no agency funnel references. Agent specs in `07-agent-catalog.md`.
- Tone: plain-spoken, second person, punchy, no hype
- Product name is a placeholder — keep it easy to swap

### Images
- **Product mockup:** composite image showing Claude workspace with agent cards — will be generated or provided separately
- **Agent cards:** clean card-style illustrations for each of the 10 agents — minimalist, consistent style
- **Device frames:** laptop/tablet bezels for product shots
- **Icons:** simple line-art icons for benefits grid (on pastel tile backgrounds)
- **No stock photos. No AI-generated people. No generic "robot handshake" imagery.**

### Social Proof
- Use anonymized trust language until real testimonials are available: `TRUSTED BY 100+ BUSINESS OWNERS` or similar
- Do NOT fabricate publication logos or fake "As Seen In" badges

---

## What Is NOT In Scope (This Phase)

- ❌ Stripe checkout integration (placeholder links only)
- ❌ Email capture functionality
- ❌ Backend / API / database
- ❌ Authentication or user accounts
- ❌ Product delivery system
- ❌ Post-purchase pages (thank you, onboarding)
- ❌ Analytics / tracking scripts
- ❌ A/B testing infrastructure
- ❌ Exit-intent popups
