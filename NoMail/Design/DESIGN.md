---
name: NoMail Liquid Glass
colors:
  background: '#F3F5FA'
  on-background: '#0B0C0F'
  surface: '#F3F5FA'
  surface-dim: '#EDEFF4'
  surface-bright: '#FFFFFF'
  surface-container-lowest: '#FFFFFF'
  surface-container-low: '#FBFBFD'
  surface-container: '#F7F8FB'
  surface-container-high: '#F1F2F6'
  surface-container-highest: '#EAECF1'
  surface-variant: '#EFEFF1'
  surface-tint: '#15171B'
  on-surface: '#0B0C0F'
  on-surface-variant: '#87878D'
  inverse-surface: '#15171B'
  inverse-on-surface: '#F2F3F5'
  outline: '#87878D'
  outline-variant: '#E6E6E9'
  primary: '#15171B'
  on-primary: '#FFFFFF'
  primary-container: '#15171B'
  on-primary-container: '#FFFFFF'
  inverse-primary: '#F2F3F5'
  secondary: '#87878D'
  on-secondary: '#FFFFFF'
  secondary-container: '#EFEFF1'
  on-secondary-container: '#0B0C0F'
  tertiary: '#87878D'
  on-tertiary: '#FFFFFF'
  tertiary-container: '#EFEFF1'
  on-tertiary-container: '#0B0C0F'
  error: '#FF3B30'
  on-error: '#FFFFFF'
  error-container: '#FFE5E3'
  on-error-container: '#7A0F0A'
  urgency-overdue: '#FF3B30'
  urgency-soon: '#FF9500'
  glass-fill-top: '#FBFBFD'
  glass-fill-bottom: '#F5F6F9'
  glass-border: '#FDFDFE'
  badge-fill: '#EFEFF1'
  hairline: '#E6E6E9'
  track: '#EDEDEF'
typography:
  money-hero:
    fontFamily: Inter
    fontSize: 44px
    fontWeight: '800'
    lineHeight: 46px
    letterSpacing: -0.02em
  display-lg:
    fontFamily: Inter
    fontSize: 34px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.024em
  display-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.019em
  stat-lg:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '800'
    lineHeight: 30px
    letterSpacing: -0.014em
  headline-md:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: '600'
    lineHeight: 29px
    letterSpacing: -0.014em
  title-sm:
    fontFamily: Inter
    fontSize: 19px
    fontWeight: '700'
    lineHeight: 23px
    letterSpacing: -0.016em
  body-lg:
    fontFamily: Inter
    fontSize: 17px
    fontWeight: '400'
    lineHeight: 21px
    letterSpacing: -0.024em
  value-lg:
    fontFamily: Inter
    fontSize: 17px
    fontWeight: '600'
    lineHeight: 21px
    letterSpacing: -0.024em
  body-md:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 21px
  caption-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  pill-xs:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 15px
rounded:
  sm: 0.25rem
  DEFAULT: 1rem
  md: 1rem
  lg: 1.375rem
  xl: 1.375rem
  full: 9999px
spacing:
  gutter: 20px
  row-x: 18px
  row-y: 12px
  badge-gap: 14px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
  section-gap: 26px
  dock-clearance: 118px
  touch-min: 44px
---

## Brand & Style

NoMail reads a Gmail mailbox and renders only the things that need doing. The
design exists to make a *glance* replace *reading* — so it is engineered for
legibility under time pressure, not for delight. A user opens the app at 8am
with thirty seconds of attention; anything competing with the first row is a
defect.

The aesthetic is **iOS liquid glass over a quiet wash**: one soft vertical
gradient backdrop with two barely-there monochrome glows, and frosted cards
floating on it. Cards are near-white, translucent, hairline-bordered, softly
shadowed. The material does the decorating; nothing else is allowed to.

The palette is **monochrome ink**. One accent — near-black `#15171B` — used only
for primary buttons, the active tab, and data-viz shades. There is no brand hue.
Premium here means restraint, in the manner of Uber or Linear, not colour.

## Colour discipline — strict

- **Red `#FF3B30` and orange `#FF9500` appear only as caption text**, meaning
  overdue and due-soon. Never as a fill, never as an icon tint, never as a
  border. An error card is neutral glass containing red *text*.
- No coloured category chips, no coloured badges, no coloured illustrations.
- Icons are `on-surface-variant` grey unless the row is semantically special,
  and then they take the ink accent.
- Gradients: only the backdrop wash and the card fill. Nothing else.

## Layout

- 20px gutters. 4px spacing rhythm. Content reserves 118px above the floating
  tab bar.
- Cards: `lg` radius (22px), fill `glass-fill-top` → `glass-fill-bottom`, 1px
  `glass-border`, shadow `#101828` at 7% with 26px blur and +10px y.
- Buttons: `DEFAULT` radius (16px). Primary is a 54px-tall ink fill with white
  label, at most one per screen. Secondary is a glass card with ink label.
- Pills and chips: `full` radius, 44px minimum touch target.
- Never nest a glass card inside a glass card.

## The list row — the app's most important component

38px circular `badge-fill` icon badge · 14px gap · title `body-lg` over subtitle
`body-md` in `on-surface-variant` · right-aligned value `value-lg` over a
`caption-sm` caption that carries the urgency colour. Row is about 60px tall at
default type but never fixed-height. Hairline dividers inset 70px from the left.
Numbers always use tabular figures, so amounts line up in a column.

Overdue captions render as a small `pill-xs` pill; everything else is plain
caption text.

## Motion

Press feedback is opacity only — 0.5 in 40ms down, back up in 180ms — so nothing
reflows under the finger. Nothing else animates above 500ms. Count-ups run 450ms
and are skipped entirely when Reduce Motion is on. There is exactly one
celebratory moment in the product, after the first sync.

## Never

- Illustrations or decorative imagery, including in empty states. An empty state
  is a 72px icon badge, a `title-sm` title, a centred `caption-sm` line, and the
  way forward as a quiet glass button.
- Marketing copy, exclamation marks, or benefit claims. Every string is plain
  and specific.
- A number the product could not defend if asked how it got it.
- Spinners for anything over a second — use skeleton rows shaped like the
  content that is coming.
