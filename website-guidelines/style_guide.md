# Style Guide

---

## Design Philosophy

Clean, modern, conversion-focused. The page should feel **premium and trustworthy** — like a well-made product page, not a hype-driven sales letter. Generous whitespace, disciplined typography, and a warm coral accent that draws the eye without overwhelming.

**Three words:** Clean. Warm. Confident.

---

## Color Palette

### Primary
```css
--color-coral:            #DE7356;   /* Primary accent — eyebrows, urgency bar, bonus bg, pricing bg */
--color-coral-hover:      #C8603E;   /* Hover state for coral buttons */
--color-coral-soft:       #F6DDD4;   /* Soft tinted background for cards on coral */
```

### Neutrals
```css
--color-black:            #1A1A1A;   /* Headlines, primary CTA background */
--color-black-hover:      #000000;   /* CTA hover state */
--color-white:            #FFFFFF;   /* Page background, card backgrounds */
--color-cream:            #FAF7F2;   /* Alternating section background */
--color-cream-alt:        #F0EBE1;   /* Pill subheads, subtle differentiation */
```

### Grays
```css
--color-gray-900:         #2A2A2A;   /* Dark body text on light backgrounds */
--color-gray-700:         #4A4A4A;   /* Secondary body text */
--color-gray-500:         #8A8A8A;   /* Risk-reversal microcopy, muted text */
--color-gray-300:         #D4D4D4;   /* Borders, dividers */
--color-gray-100:         #EFEFEF;   /* Subtle backgrounds */
```

### Accent Pastels (Benefits Grid Icon Tiles)
```css
--color-green-soft:       #D4E8DC;   /* Mint pastel */
--color-blue-soft:        #C7DDEA;   /* Powder blue */
--color-purple-soft:      #D4CFE8;   /* Soft lavender */
```

### Section Background Rules
| Section Type | Background |
|---|---|
| Default | `--color-white` |
| Alternating (every other) | `--color-cream` |
| Dark sections (How It Works, footer) | `--color-black` |
| Coral sections (Bonuses, Pricing) | `--color-coral` |

---

## Typography

### Font Stack
```css
--font-display:  'Inter', system-ui, -apple-system, sans-serif;  /* Headlines */
--font-body:     'Inter', system-ui, -apple-system, sans-serif;  /* Body */
```

Single font family (Inter) at different weights. Self-hosted, Latin subset, preloaded.

### Type Scale

| Role | Desktop | Mobile | Weight | Line Height |
|---|---|---|---|---|
| H1 (hero only) | 56–64px | 36px | 700 | 1.1 |
| H2 (section heads) | 44px | 30px | 700 | 1.15 |
| H3 (block titles) | 32px | 24px | 700 | 1.2 |
| H4 (card titles) | 18px | 17px | 700 | 1.3 |
| Body (large) | 20px | 17px | 400 | 1.55 |
| Body | 17px | 16px | 400 | 1.6 |
| Eyebrow | 13px | 12px | 600 | 1.0 |
| Button label | 18px | 17px | 700 | 1.2 |
| Microcopy | 14px | 13px | 400 | 1.5 |

### Eyebrow Treatment
```css
.eyebrow {
  color: var(--color-coral);
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  margin-bottom: 16px;
}
```

---

## Spacing & Layout

### Container Widths
```css
--width-narrow:   720px;    /* Text-only hero, centered copy blocks */
--width-standard: 1120px;   /* Default content container */
--width-wide:     1280px;   /* 2-column sections with large images */
```

### Section Padding
```css
/* Desktop */
--section-pad-top:    120px;
--section-pad-bottom: 100px;

/* Mobile */
--section-pad-top-m:    72px;
--section-pad-bottom-m: 64px;
```

### Grid
- 12-column grid, 24px gutters, 80px edge margins (desktop)
- Single column, 20px edge margins (mobile)

---

## Component Specs

### CTA Button — Primary (on light backgrounds)
```css
.cta-primary {
  background: var(--color-black);
  color: white;
  padding: 20px 36px;
  border-radius: 8px;
  font-size: 18px;
  font-weight: 700;
  min-width: 280px;
  border: none;
  cursor: pointer;
  text-align: center;
  transition: all 0.15s ease;
}

.cta-primary:hover {
  background: var(--color-black-hover);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);
}

.cta-primary:active {
  transform: translateY(0);
  box-shadow: none;
}
```

### CTA Button — Primary (on dark/coral backgrounds)
```css
.cta-primary-inverted {
  background: var(--color-coral);
  color: white;
  /* All other properties same as .cta-primary */
}

.cta-primary-inverted:hover {
  background: var(--color-coral-hover);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
}
```

### CTA Label Format
- **Two-line (main CTAs):** Line 1 bold `Yes, I Need This!` — Line 2 smaller weight `Get Instant Access For Only $47`
- **Single-line (mid-section CTAs):** `Yes, I Need This!`

### Risk-Reversal Microcopy
```css
.risk-reversal {
  color: var(--color-gray-500);
  font-size: 14px;
  margin-top: 12px;
  text-align: center;
}
```
Text: `Risk-free 14-day money-back guarantee`  
Appears under every CTA button. No exceptions.

### Pill Subhead
```css
.pill {
  background: var(--color-cream-alt);
  border-radius: 999px;
  padding: 10px 24px;
  font-size: 16px;
  color: var(--color-gray-700);
  display: inline-block;
}
```

### Benefits Grid Card
```css
.benefit-card {
  background: white;
  border-radius: 16px;
  padding: 32px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  display: flex;
  flex-direction: column;
  gap: 20px;
}
```
- Icon tile: pastel-colored square, 240px desktop / 200px mobile, border-radius 12px
- Icon: simple line-art, centered inside the tile
- Rotate through `--color-green-soft`, `--color-blue-soft`, `--color-purple-soft`

### Pricing Card
```css
.pricing-card {
  background: white;
  border-radius: 20px;
  padding: 48px 40px;
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.08);
  max-width: 440px;
  margin: 0 auto;
  text-align: center;
}
```
Single card, centered. Contains: price anchor pill, tier label, large price, feature checklist, CTA, risk-reversal, payment badges.

### FAQ Accordion
```css
.faq-item {
  border-bottom: 1px solid var(--color-gray-300);
  padding: 20px 0;
}

.faq-question {
  font-size: 17px;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.faq-chevron {
  transition: transform 0.25s ease-out;
}

.faq-chevron.open {
  transform: rotate(180deg);
}

.faq-answer {
  overflow: hidden;
  transition: max-height 0.25s ease-out;
}
```

---

## Imagery Direction

### DO Use
- **Clean product mockups** — UI screenshots of Claude workspace with agent cards, framed in minimal device bezels (laptop, tablet)
- **Minimalist agent cards** — consistent colored cards with simple icon + agent name. Think Notion's icon aesthetic: flat, geometric, on-brand
- **Simple line-art icons** — for benefits grid tiles. Thin stroke, single color, on pastel backgrounds
- **Payment trust badges** — Stripe, Visa, Mastercard, etc. Small, gray, centered under CTAs

### DO NOT Use
- Stock photography of any kind
- AI-generated people or faces
- "Robot handshake" / "AI brain" generic imagery
- Pixel art (that's the competitor's thing)
- Founder photos or personal branding
- Competitor brand references

---

## Motion & Animation

### Scroll-Triggered Fade-In
```css
.fade-in {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.5s ease, transform 0.5s ease;
}

.fade-in.visible {
  opacity: 1;
  transform: translateY(0);
}
```
Applied to: H2 headings, card groups, feature blocks. Triggered via IntersectionObserver.

### Button Hover
Lift -2px on Y axis + shadow (defined in CTA specs above).

### Accordion
Height transition on expand/collapse, chevron rotation.

### Rules
- No parallax
- No scroll-jacking
- No auto-playing video
- No loading spinners or skeleton screens (page is static)
- Keep all transitions under 0.5s

---

## Mobile Overrides

### Sticky Bottom CTA Bar
```css
.sticky-cta {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: var(--color-coral);
  color: white;
  padding: 16px 24px;
  font-weight: 700;
  font-size: 16px;
  text-align: center;
  z-index: 100;
  box-shadow: 0 -4px 12px rgba(0, 0, 0, 0.1);
}
```
- Visible only on mobile (<768px)
- Appears after scrolling past hero section
- Label: `Get Instant Access — $47`

### Urgency Bar
- Hidden on mobile (saves viewport for content)

### Stacking
- All 2-column layouts stack to single column
- Text block always appears before image block when stacked
- Benefits grid: single column
- Pricing card: full-width with side padding
