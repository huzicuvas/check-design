---
name: check-design
description: Art-director review gate for every design the user ships — website, client demo, portfolio, carousel, poster, ad creative, app screen, banner. Score /100 across hierarchy, typography, spacing, colour, contrast/accessibility, alignment, imagery, CTA, mobile, anti-slop, brand fit, conversion. Prioritised fixes, pass/fail gate before delivery. International standards gate: WCAG 2.2 AA, Core Web Vitals, Nielsen heuristics, Material/HIG spacing, breakpoints, SEO/meta, performance budgets. Use before sending any demo/design to the user or a prospect, and when they ask review this design, check this, art director, design feedback.
license: MIT
author: Huzaifa Imran (github.com/huzicuvas)
version: 1.1.0
---

# Check Design

An art-director review gate for AI-built design: score honestly, name the top fixes in priority order, fix or flag before delivery.

Core idea: no design leaves without a review pass. The agent is the art
director, not a yes-man. Score honestly, name the top fixes in priority
order, fix or flag before delivery.

## When to run (mandatory)

- Before delivering ANY demo, site, portfolio concept, carousel, poster,
  banner, ad creative to the user or a prospect.
- After a major revision (layout visibly changed).
- When the user sends a design/screenshot and asks what do you think.
- Skip only for throwaway internal mockups he asked to see rough.

## Inputs to gather first

1. The artifact itself: screenshot(s) desktop + mobile (390px), or file.
   Never review from description alone. If only one viewport, say so.
2. Context: who sees it (prospect/client/public), goal (sell, click,
   save, trust), brand lane (the project's brand colours, or colours drawn from the subject).
3. Verified facts only: prices, hours, testimonials must be real or
   labelled concept/demo. Invented proof = automatic fail.

## Scorecard /100

Score each, give one-line evidence per category. No category skipped;
mark N/A with reason and rescale.

| # | Category | / | Check |
|---|---|---|---|
| 1 | Hierarchy | 12 | Eye lands on ONE thing first in 2s. Size/weight/colour order matches importance. Headline > sub > body > meta. |
| 2 | Typography | 10 | Display face has personality (not Inter/Geist default). Scale ratio clear, line-height 1.1 display / 1.5 body, measure 45-75ch, no orphans/widows in headlines. |
| 3 | Spacing | 10 | Consistent spacing scale (4/8pt). Breathing room around hero/CTA. Sections separated by space, not boxes everywhere. Density matches premium vs info. |
| 4 | Colour | 8 | One primary, one accent, neutrals. Colour from subject/brand. No rainbow, no neon trio, no purple-black AI palette. |
| 5 | Contrast & accessibility | 10 | Body text 4.5:1, large text 3:1. Focus visible, tap targets 44px, alt text, reduced-motion respected, text not baked into images. |
| 6 | Alignment & grid | 8 | Shared left edge / grid columns. Optical alignment checked. Nothing floats 3px off. Corner radius consistent. |
| 7 | Imagery | 8 | Real product/dish/person where possible. Stock labelled stand-in. No generic AI people, no glowing orbs/dot grids/sparkles. Crop intentional, subject not cut. |
| 8 | CTA | 8 | One primary CTA per screen, verb + outcome, findable in 3s, does something (no dead buttons). Secondary visibly quieter. |
| 9 | Mobile | 10 | 390px checked: no horizontal scroll, hero fits, type not tiny, thumb reach, one swipe = one stage for scroll pieces, sticky CTA not covering content. |
| 10 | Anti-slop | 8 | Run the 30 rules: gradients, identical cards, emojis, glass, side strips, bento default, fake stats/testimonials, checkmark walls, em-dash copy. Deliberate choice = ok, default = flag. |
| 11 | Brand fit | 4 | Correct lane colours/type. Brand lanes never mixed. Client demo colour from subject. |
| 12 | Conversion / goal | 4 | Proof near CTA, risk reversal where selling, price/starting-at clear or deliberately hidden, contact route visible, next step obvious. |

## Pass/fail gate

- **85-100 Ship.** Minor polish only.
- **70-84 Ship after top fixes.** Fix P1 items, re-check those only.
- **50-69 Revise.** Do not send to prospect. Structural fixes needed.
- **Below 50 Rebuild direction.** Show the user 2 options before more polish.
- **Automatic fail regardless of score:** invented price/testimonial/result,
  dead primary CTA, mobile horizontal scroll, unreadable body contrast,
  wrong brand lane, concept presented as client work.

## Output format (always this shape)

```
ART-DIRECTOR REVIEW — [artifact] — [score]/100 — [SHIP / FIX THEN SHIP / REVISE / REBUILD]
First impression (2s): [what eye hits, feeling]
Scores: Hierarchy x/12 · Type x/10 · Spacing x/10 · Colour x/8 ·
Contrast x/10 · Alignment x/8 · Imagery x/8 · CTA x/8 · Mobile x/10 ·
Anti-slop x/8 · Brand x/4 · Conversion x/4
What works: [2-3 specific strengths, evidence]
P1 fixes (blockers): [numbered, exact change + why]
P2 fixes (polish): [numbered]
Anti-slop flags: [rule numbers hit, or none]
Verdict: [one line, next action owner]
```

Rules for feedback quality:
- Specific, never vague. Not "improve spacing" but "hero bottom padding
  24px -> 64px, headline touches subhead".
- Every criticism carries the fix. Max 3 P1, max 5 P2. Longer list =
  prioritise harder.
- Praise what is genuinely strong; the user's taste is exacting and
  empty praise reads fake.
- Compare against the right standard: the standard the user set for that surface; formal/public work =
  flat 2-3 colours, no emojis/gradients.
- If the user comments on a design, do NOT auto-change it .
  Review, then ask what to do.
- Revision counts only if layout visibly changes. Rename file / visible
  version label so he opens the new one, not cache.

## International standards gate (no gated prompts, all public standards)

Review against these named standards, cite the failing item by name/number
in P1/P2 fixes. A design that looks good but fails these is not ship-ready
for international clients.

### WCAG 2.2 AA (accessibility, non-negotiable)
- Contrast: text 4.5:1, large text/UI components 3:1 (1.4.3, 1.4.11).
- Target size minimum 24x24px, aim 44px touch (2.5.8 AA, Apple HIG).
- Focus visible and not obscured by sticky headers (2.4.7, 2.4.11).
- No information by colour alone (1.4.1); error/status has text/icon too.
- Text resize 200% without loss, reflow at 320px width (1.4.4, 1.4.10).
- Motion: prefers-reduced-motion respected, no auto-playing motion
  over 5s without pause (2.2.2, 2.3.3).
- Alt text for meaningful images, decorative marked empty (1.1.1).
- Labels on every input, error identification in text (3.3.1, 3.3.2).
- Consistent navigation/identification across pages (3.2.3, 3.2.4).
- Language of page set, headings in logical order (3.1.1, 1.3.1).

### Core Web Vitals + performance budgets
- LCP under 2.5s, INP under 200ms, CLS under 0.1 (75th percentile).
- Budgets for demo/portfolio pages: HTML+CSS+JS under 300KB gzipped
  before images, hero image under 200KB, total page under 1.5MB,
  fonts max 2 families / 4 weights, subset + font-display swap.
- Images: WebP/AVIF, width/height set (CLS), lazy-load below fold,
  srcset for mobile. Video: poster frame, compressed, no autoplay
  with sound, background audio very low or removed (the user rule).
- Animation: transform/opacity only, pause off-screen, no scroll
  hijack, one easing system. Test on mid-range Android, not just desktop.

### Nielsen 10 usability heuristics (scan every design)
1 Visibility of system status. 2 Match real world language.
3 User control/freedom (back, undo, close). 4 Consistency/standards.
5 Error prevention. 6 Recognition over recall (visible options).
7 Flexibility/efficiency (shortcuts for repeat users).
8 Aesthetic/minimalist (no competing info). 9 Help users recover
from errors (plain language fix). 10 Help/documentation findable.
Flag heuristic by number in fixes, e.g. "Nielsen 6: nav hides services
behind icon, label it".

### Spacing, type, breakpoints (Material 3 + Apple HIG)
- 4/8pt spacing scale; touch targets 44pt iOS / 48dp Material.
- Type scale ratio 1.2-1.333; body 16px minimum mobile, line-height
  1.5 body / 1.1 display; measure 45-75 characters.
- Breakpoints check: 360 (small Android), 390 (iPhone), 768 (tablet),
  1024, 1440. No horizontal scroll at any. Fluid type with clamp(),
  container max-width, safe-area padding on notched phones.
- Dark mode: check both if site supports it; never pure black text
  on pure white glare for long reading, off-white/warm base preferred.

### SEO / meta / sharing (every public page)
- Unique title under 60 chars, meta description 140-160, one H1,
  semantic header/nav/main/footer, descriptive link text (no click here).
- Open Graph + Twitter card image 1200x630, canonical URL, favicon,
  lang attribute, schema.org LocalBusiness/Person where relevant.
- AI visibility: clear who/what/where in first screen text (not only
  in images/canvas), honest labels, crawlable case-study text.
- Privacy policy + contact route present on client sites (trust signal).

### Scoring impact
- WCAG AA contrast/target/focus failure = P1, caps score at 69.
- LCP/CLS budget blown on mobile = P1 for client demos.
- Missing title/meta/OG on public page = P2 (P1 if launch day).
- Nielsen 1/5/9 failure on a form/checkout = P1.

## Quick checks before scoring

- Squint test: blur/zoom out, hierarchy still reads?
- 2-second test: who, what, for whom, next step?
- Thumb test mobile: primary CTA reachable, nothing under sticky bars?
- Greyscale test: hierarchy survives without colour?
- Copy scan: em dashes, "not X, it's Y", fake numbers, TODOs left in?
