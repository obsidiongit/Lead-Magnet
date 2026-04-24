# Design System — Visual Spec for the Dev

This translates the reference's visual aesthetic into a design system you can implement in Cursor/Anti-Gravity. The look pairs Claude-adjacent warm coral with a clean cream/black base, modern bold sans typography, and a lot of whitespace.

**Legal note on Claude's brand:** the Claude name and logo are Anthropic trademarks. You can describe your product as "built to work with Claude" but avoid using Anthropic's actual logo, wordmark, or proprietary fonts. The *palette direction* (warm coral, cream, black) is not copyrightable; specific brand assets are. Keep your marketing clearly differentiated so there's no implied endorsement.

---

## Color palette

```
--color-coral-primary:    #D97757   /* warm coral — primary accent, CTAs on dark, pill labels */
--color-coral-hover:      #C56842   /* -10% lightness for hover states */
--color-coral-soft:       #F4DDD0   /* soft tinted coral for backgrounds/cards */

--color-black:            #1A1A1A   /* primary text + primary CTA backgrounds */
--color-black-hover:      #000000   /* CTA hover */

--color-cream:            #FAF7F2   /* page background, cards on dark sections */
--color-cream-alt:        #F0EBE1   /* alternating section background */

--color-gray-900:         #2A2A2A
--color-gray-700:         #4A4A4A
--color-gray-500:         #8A8A8A   /* risk-reversal microcopy */
--color-gray-300:         #D4D4D4
--color-gray-100:         #EFEFEF

--color-green-soft:       #D4E8DC   /* benefits-card icon tile, mint pastel */
--color-blue-soft:        #C7DDEA   /* benefits-card icon tile, powder blue */
--color-purple-soft:      #D4CFE8   /* benefits-card icon tile, soft lavender */
```

Full-bleed dark section uses `--color-black`; full-bleed coral section uses `--color-coral-primary`.

---

## Typography

```
--font-display:   'Styrene A Web', 'Inter', system-ui, sans-serif;   /* headlines */
--font-body:      'Inter', system-ui, sans-serif;                    /* body */
--font-mono:      'JetBrains Mono', ui-monospace, monospace;         /* eyebrow labels */
```

Notes:
- **Styrene A Web** is Anthropic's display font — it is *not* free to license. If you want a similar geometric-sans feel without the license cost, use **Inter** for display (600/700 weight) or pay for a license of **Söhne** or **Graphik** if you want a closer match.
- For eyebrow labels (small caps, letter-spaced), use `font-family: var(--font-body)` with `font-size: 13px; letter-spacing: 0.12em; text-transform: uppercase; font-weight: 600`. The visual feel of "monospace eyebrow" is optional — the reference actually uses small caps on a geometric sans.

**Type scale (desktop / mobile):**

| Role | Desktop | Mobile | Weight |
|---|---|---|---|
| H1 hero | 64px / 1.1 | 36px / 1.15 | 700 |
| H2 section | 44px / 1.15 | 30px / 1.2 | 700 |
| H3 block | 32px / 1.2 | 24px / 1.25 | 700 |
| H4 card | 18px / 1.3 | 17px / 1.3 | 700 |
| Body lg | 20px / 1.55 | 17px / 1.55 | 400 |
| Body | 17px / 1.6 | 16px / 1.6 | 400 |
| Eyebrow | 13px / 1 | 12px / 1 | 600 small-caps |
| Button | 18px / 1.2 | 17px / 1.2 | 700 |
| Microcopy | 14px / 1.5 | 13px / 1.5 | 400 |

---

## Spacing & layout

**Container max-widths:**
- Text hero: 720px
- Standard content: 1120px
- Wide (product mockup side-by-side): 1280px

**Vertical section padding:**
- Desktop: 120px top / 100px bottom
- Mobile: 72px top / 64px bottom
- Reduce by 30% when two same-flavor sections are adjacent (e.g., hero → introducing)

**Grid:**
- 12-column, 24px gutter, 80px edge margin on desktop
- Single-column on mobile, 20px edge margin

---

## Component specs

### CTA button (primary, dark)

```
background: var(--color-black);
color: white;
padding: 20px 36px;
border-radius: 8px;
font-weight: 700;
min-width: 280px;
transition: all 0.15s ease;
```

- Hover: `background: var(--color-black-hover); transform: translateY(-2px); box-shadow: 0 8px 24px rgba(0,0,0,0.15);`
- Label can be single-line ("Yes, I Need This!") or two-line (add price on line 2 in smaller weight)

### CTA button (primary, on dark backgrounds)

Same specs, swap:
```
background: var(--color-coral-primary);
```
Hover → `var(--color-coral-hover)`.

### Section eyebrow

```
color: var(--color-coral-primary);
font-size: 13px;
font-weight: 600;
letter-spacing: 0.12em;
text-transform: uppercase;
margin-bottom: 16px;
```

### Pill subhead

```
background: var(--color-cream-alt);
border-radius: 999px;
padding: 10px 24px;
font-size: 16px;
color: var(--color-gray-700);
display: inline-block;
```

### Benefits-grid card

```
background: white;
border-radius: 16px;
padding: 32px;
box-shadow: 0 2px 8px rgba(0,0,0,0.04);
display: flex;
flex-direction: column;
gap: 20px;
```

With the pastel icon tile sized at 240px on desktop / 200px on mobile, square, rounded-corners 12px, flat minimalist line icon centered inside.

### Pricing card

```
background: white;
border-radius: 20px;
padding: 48px 40px;
box-shadow: 0 12px 40px rgba(0,0,0,0.08);
max-width: 440px;
```

Tier 2 card gets a subtle coral border (`2px solid var(--color-coral-primary)`) and an "POPULAR" ribbon in the top-right corner.

### Accordion (FAQ)

```
border-bottom: 1px solid var(--color-gray-300);
padding: 20px 0;
```

Question in bold 17px, chevron icon on the right that rotates 180° when open. Answer reveals with a 0.25s ease-out height transition.

---

## Illustration & imagery direction

The reference uses pixel-art-style agent "characters" — small colorful isometric creatures. **Don't copy that.** It's distinctive and reproducing it is both legally and aesthetically a bad idea.

Use one of these directions instead:

**Option A — Clean product mockups (recommended):**
UI screenshots of your actual agents running inside Claude. Frame them in stylized laptop/tablet/phone bezels on warm coral backgrounds. Apple-ad aesthetic. Hire a designer on Dribbble or use Figma mockup templates from Shots.so.

**Option B — Isometric line illustrations:**
Flat-style line illustrations with a consistent 2–3 color palette (black + coral + one pastel accent). Good sources: Iconscout, unDraw (customize the color), or commission a set on Dribbble.

**Option C — Minimalist card system:**
Each agent gets a colored card with a single icon + the agent's name in a consistent layout. Think Notion's Home icon set: simple, on-brand, infinitely extensible. This ages the best.

**Don't use:**
- Stock photography of people pointing at laptops
- Generic "AI brain" or "robot handshake" imagery
- Midjourney renders of fantasy business people — they read as spammy

---

## Motion & interactions

Keep motion restrained. Conversion landing pages don't need much.

- Scroll-triggered fade-ins on H2s and cards (opacity 0 → 1, translateY 20px → 0, 0.5s ease)
- Hover lift on all buttons and pricing cards (translateY -2px, subtle shadow)
- Accordion expand/collapse with height transition
- No auto-playing video in hero
- No parallax
- No scroll-jacked animations

---

## Mobile-specific

- Sticky bottom CTA bar after hero-scroll, full-width, coral background, white text, price visible
- Pricing cards stack vertically; tier 2 on top (because it's the upsell and people see the "POPULAR" badge first)
- Social proof bar may auto-scroll horizontally if using logos
- FAQ accordion defaults closed; first-tap expands

---

## Performance budget

- LCP: <1.8s
- Total page weight: <1.5MB (images included)
- All hero images WebP/AVIF, lazy-load everything below fold
- No Google Fonts blocking render — self-host Inter, subset to Latin extended
- Ship a critical-CSS payload for the hero and first scroll
