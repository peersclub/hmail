---
tags: [prd, design, design-system, stitch]
---

# Design PRD — NoMail

> Written 2026-08-10 against the code as it stands at `35b4dc9`. This is the
> **design-level** document: tokens, components, screen composition, states,
> motion, accessibility and copy rules — plus the Google Stitch prompts that
> generate each screen.
>
> It is the companion to [[PRD]], which is flow-level (what happens, in what
> order, and why). Where the two overlap, [[PRD]] owns behaviour and this
> document owns appearance. Where a surface is designed but not built it is
> marked **○ Not built**; where the current build violates a rule stated here it
> is marked **△ Debt** and cross-referenced to
> [[UX Backlog — ui-ux-pro-max audit]].
>
> **Design tool:** designs are generated in **Google Stitch**, reviewed against
> §11, then re-implemented in Flutter using the primitives in `lib/ui/glass/glass.dart`.
> Stitch output is a design decision, never a code drop — see §10.

---

## 1. What the design has to accomplish

NoMail's product claim is that a *glance* can replace *reading a mailbox*. That
puts almost the entire burden on the design: if the glance is not instantly
legible and instantly trustworthy, the app is just a second inbox with fewer
features.

So every design decision answers one of five questions, in this order:

| # | The user's question | The design's answer |
|---|---|---|
| 1 | What needs doing today? | One ranked list, urgency-tiered, no chronology |
| 2 | How urgent is this one? | Text colour and a pill — never a coloured fill |
| 3 | What is it going to cost me? | An amount, right-aligned, tabular, always the same place |
| 4 | Where will this tap take me? | A destination hint *before* the tap |
| 5 | Can I trust what you read? | Trust surfaces that show workings, not badges that assert quality |

**The design's job is legibility under time pressure, not delight.** A user
opens NoMail at 8am with 30 seconds of attention. Anything that competes with
the first row — a decorative illustration, a colour that means nothing, an
animation that must finish — is a defect.

### Design non-goals

| Not this | Why |
|---|---|
| A colourful category system | Colour is the app's scarcest signal and it is reserved for urgency. Categories are distinguished by icon and copy. |
| Dashboard-style data viz | One share bar in Money. Charts imply analysis; this app makes claims it can defend, and it cannot defend a trend line from one mailbox. |
| Illustrated empty states | Empty states are a badge, a title, a caption and the way forward. Illustration in an empty state is a cost with no journey gain. |
| A branded colour identity | The accent is ink (near-black / near-white). Brand comes from the *quality of the glass and the type*, not from a hue. |
| Marketing motion | Motion acknowledges input and explains change. Nothing celebrates except the one first-run money-shot. |

---

## 2. Design principles

These are already enforced in code; they are written down so Stitch output and
future screens can be judged against them.

1. **Neutral-first, one accent.** The accent is monochrome ink — used only for
   primary buttons, the active dock item, an attention badge and the data-viz
   ramp. `lib/core/palette.dart` is the single source of truth.
2. **Urgency is text, never fill.** Red means overdue, orange means within three
   days, secondary means everything else. Red and orange never appear as a
   background, an icon tint or a border. An error card is neutral glass with red
   *text* inside it.
3. **Glass over a wash, never glass over glass.** One ambient backdrop
   (gradient + two accent glows), then cards that blur it. Nesting a glass card
   inside a glass card destroys the material.
4. **Every surface is a composed primitive.** Screens use `GlassCard`,
   `GlassRow`, `GlassSection`, `GlassEmptyState`. A hand-rolled container is a
   bug, because it is the moment the app stops looking like one product.
5. **Destination before tap.** Any control that leaves the current context
   names where it goes — brand mark for a native app, globe for in-app, out-arrow
   for leaving.
6. **States are designed, not discovered.** Empty, loading, error and
   *partially-wrong* are specified per screen in §7. The states nobody designed
   are the ones that ship broken.
7. **Never render a number the app cannot defend.** If live pricing fails, the
   cost estimate shows nothing rather than a guess. Money says "vs before", not
   "saved".
8. **Text grows; layout yields.** Rows gain a line at accessibility text sizes
   rather than truncating. Nothing is a fixed height that contains scaling text.

---

## 3. Design tokens

Exact values, as implemented. Stitch needs the flat approximations in the right-hand
columns because it does not composite translucency the way Core Animation does.

### 3.1 Colour — light

| Token | Implemented | Flat value for Stitch | Used for |
|---|---|---|---|
| `backdropTop` | `#F3F5FA` | `#F3F5FA` | Top of the ambient wash |
| `backdropBottom` | `#EDEFF4` | `#EDEFF4` | Bottom of the ambient wash |
| `accent` | `#15171B` | `#15171B` | Primary button fill, active dock item, ramp base |
| `onAccent` | `#FFFFFF` | `#FFFFFF` | Label on an accent fill |
| `label` | `#000000` | `#0B0C0F` | Titles, amounts, primary text |
| `secondaryLabel` | `#3C3C43` @ 60% | `#87878D` | Subtitles, captions, section labels |
| `tertiaryLabel` | `#3C3C43` @ 30% | `#B9B9BE` | Reserved; prefer secondary for anything informational |
| Card fill | `#FFFFFF` 85% → 66% (135° gradient) | `#FBFBFD` → `#F5F6F9` | `GlassCard` |
| Card border | `#FFFFFF` @ 78%, 1px | `#FDFDFE` | Glass hairline edge |
| Card shadow | `#101828` @ 7%, blur 26, y +10 | same | Card lift |
| `badgeFill` | `#000000` @ 6% | `#EFEFF1` | Circular icon badge behind row icons |
| `hairline` | `#000000` @ 8% | `#E6E6E9` | Divider inside a card, stat-strip separator |
| `track` | `#000000` @ 6.7% | `#EDEDEF` | Share-bar / progress track, "Other" legend swatch |
| `destructive` | `#FF3B30` | `#FF3B30` | Destructive action labels, overdue text |
| Urgency — overdue | `#FF3B30` | `#FF3B30` | Caption text only |
| Urgency — ≤ 3 days | `#FF9500` | `#FF9500` | Caption text only |
| Accent glow | accent @ 5% | radial, 320/380px | Backdrop atmosphere |

### 3.2 Colour — dark

Dark is a **separate design**, not an inversion. Test it separately; the glass
fill drops from 85% to 14% and everything that relied on an opaque white card
changes character.

| Token | Implemented | Flat value for Stitch |
|---|---|---|
| `backdropTop` | `#0A0C12` | `#0A0C12` |
| `backdropBottom` | `#101319` | `#101319` |
| `accent` | `#F2F3F5` | `#F2F3F5` |
| `onAccent` | `#101214` | `#101214` |
| `label` | `#FFFFFF` | `#FFFFFF` |
| `secondaryLabel` | `#EBEBF5` @ 60% | `#9F9FA8` |
| Card fill | `#FFFFFF` 14% → 6% | `#2D2E34` → `#1B1D23` |
| Card border | `#FFFFFF` @ 15%, 1px | `#3A3B41` |
| Card shadow | `#000000` @ 35%, blur 26, y +10 | same |
| `badgeFill` | `#FFFFFF` @ 12% | `#31333A` |
| `hairline` | `#FFFFFF` @ 10% | `#2C2E35` |
| `track` | `#FFFFFF` @ 14% | `#34363D` |
| `destructive` / overdue | `#FF453A` | `#FF453A` |
| Urgency — ≤ 3 days | `#FF9F0A` | `#FF9F0A` |
| Accent glow | accent @ 10% / 7% | radial |

### 3.3 Type scale

The app ships **SF Pro** (system Cupertino, no bundled font). Stitch has no SF
Pro — specify **Inter**, which shares the metrics closely enough that layout
decisions transfer. Keep the negative tracking; it is what makes the type read
as iOS rather than as a web app.

| Role | Size | Weight | Tracking | Line height | Notes |
|---|---|---|---|---|---|
| Money hero | 44 | 800 | −1.0 | 1.0 | Tabular figures |
| Screen title | 34 | 700 | −0.8 | 1.05 | `GlassHeader`, max 2 lines |
| Sign-in title | 32 | 700 | −0.6 | 1.1 | First-run only |
| Stat value | 28 | 800 | −0.4 | 1.0 | Tabular figures |
| Brief headline | 22 | 600 | −0.3 | 1.3 | Max 4 lines, then the card is tapped |
| Section / state title | 19 | 700 | −0.3 | 1.2 | Empty state, scanning state |
| Row title | 17 | 400 | −0.4 | 1.2 | 1 line default, 2 for insights |
| Row trailing value | 17 | 600 | −0.4 | 1.2 | **Tabular figures, always** |
| Button label | 17 | 600 | 0 | 1.2 | Accent and quiet |
| Sign-in subtitle | 16 | 400 | 0 | 1.4 | |
| Row subtitle / body | 15 | 400 | 0 | 1.35 | Also the header eyebrow |
| Caption / section label | 13 | 400 | −0.1 | 1.35 | Section labels are UPPERCASE |
| Pill caption | 12 | 600 | 0 | 1.2 | Overdue pill, legend |

**Tabular figures are not optional** on anything that stacks vertically —
amounts, counts, dates. Proportional digits make a column of money look broken.

### 3.4 Space, radius, size

| Token | Value | Where |
|---|---|---|
| Rhythm | 4pt grid | Everything |
| Screen gutter | 20 | Card left/right margin |
| Header padding | 24 / 18 | `GlassHeader` |
| Section label padding | 32 / 26 top / 10 bottom | Above a card |
| Row padding | 18 horizontal / 12 vertical | `GlassRow` (≈60pt tall at default type) |
| Row internal gaps | 14 badge→text, 12 text→trailing | |
| Divider inset | 70 left, 0.7 thick | Aligns past the badge |
| Card radius | 22 | `GlassCard` |
| Button radius | 16 | Accent, quiet |
| Pill radius | 100 | Overdue pill, chips |
| Icon badge | 38 (icon 18), 72 in empty states | |
| Blur | σ 26 backdrop filter | Every card |
| Minimum touch target | 44 × 44 | Visual size may be smaller |
| Readable width | 560 | Caps content on iPad/landscape |
| Sheet width | 480 | Every bottom sheet, via `showSheet` |
| Dock clearance | 118 | Bottom padding every scroll view reserves |
| Text-scale clamp | 1.3 | **Dock only.** Content scales fully |

### 3.5 Motion

| Interaction | Spec |
|---|---|
| Row press down | Opacity → 0.5, 40ms, ease-out |
| Row press release | Opacity → 1.0, 180ms, ease-out |
| Money count-up | 450ms, ease-out; **0ms when Reduce Motion is on** |
| Sheet present | System Cupertino modal |
| Skeleton shimmer | Continuous, low contrast; replaced by content, never by a spinner |
| Ceiling | No transition over 500ms, anywhere |

**Reduce Motion is a hard requirement, not a nicety.** Gate on
`MediaQuery.disableAnimationsOf(context)`: count-ups show their final value,
celebrations render their end state. Press feedback stays — it is feedback, not
decoration.

### 3.6 Haptics

Confirmations only, and only these five: backup succeeded · restore applied ·
account connected · money-shot reveal · timeline chip reorder committed. Every
other tap is silent. Haptics that fire on navigation stop meaning anything.

---

## 4. Iconography

- **SF Symbols** for the system layer, via Cupertino icons: `sun.max`,
  `creditcard`, `square.stack.3d.up`, `gearshape` in the dock (filled variants
  when active); `sparkles`, `checkmark_circle`, `lock_shield`, `cube_box`,
  `airplane`, `calendar`, `book`, `person_crop_circle`, `doc_text` per domain.
- **Brand glyphs** (`lib/core/brand_icons.dart`) win over the domain icon
  whenever the sender is recognised. A row that shows Netflix's mark is
  recognised in a way "a credit-card icon" never is.
- Filled vs outline is **semantic, not decorative**: filled means *state
  achieved* (backed up, tab active). Never mix the two at the same hierarchy for
  aesthetic reasons.
- Icons inherit `secondaryLabel` by default. A tint is applied only when the row
  is semantically special — and then it is the accent, never a hue.
- Stitch will substitute Material icons. Accept the *placement*, replace the
  *glyph* at implementation time; note the intended SF Symbol in the design file.

---

## 5. Navigation model

```mermaid
flowchart TD
    S[Shell · IndexedStack + floating dock] --> T[Today]
    S --> M[Money]
    S --> L[Timeline]
    S --> G[Settings]
    T --> B[Brief]
    T --> P[Processing]
    G --> AI[AI · key, model, spend]
    G --> SC[Scanning · scope + cost]
    G --> K[Knowledge · learned recipes]
    G --> C[Corrections]
    G --> BK[Backup & Restore]
    G --> P
    T -. tap a row .-> AS[Action sheet]
    L -. tap a row .-> AS
    M -. tap a row .-> AS
    T -. long-press a row .-> EX[Explain sheet]
    AS --> W[In-app reader / WebView]
    AS --> EXT[Native app or iOS handoff]
```

**Rules.** Four tabs, never five. Tab state survives switching (`IndexedStack`).
Everything below a tab is a pushed Cupertino route with a back affordance —
nothing important lives only behind a gesture. Sheets are for *choices*; screens
are for *content*.

---

## 6. Component specifications

Each component is the design contract for every screen that uses it. Changing
one here changes the whole app on purpose — that is the point of having them.

### 6.1 `GlassBackground`

Vertical wash `backdropTop` → `backdropBottom`, plus two radial accent glows:
320px at top-right (offset −140 / −100) and 380px at bottom-left (offset −180 /
−120). Pointer-transparent. It exists so the glass has something to refract and
must never compete with content — if you can describe the background in a
usability test, it is too strong.

### 6.2 `GlassCard`

Blur σ 26 · 135° white gradient fill · 1px hairline border · soft ambient
shadow · radius 22. **Flutter-drawn, deliberately** — native glass platform
views composite on a separate layer and desync from scrolling children. Native
glass is reserved for static chrome (the dock).

Never nest. Never put a card inside a row.

### 6.3 `GlassHeader`

Optional eyebrow (15pt secondary, ≤2 lines) over a 34pt/700 title (≤2 lines),
with an optional trailing control. Today's eyebrow is the date
(`EEEE, d MMMM` → "Monday, 10 August"); its trailing slot is the account bubble,
or a sync badge while syncing.

Account bubble: 36pt circle, `badgeFill`, one uppercase initial at 15pt/700
secondary.

### 6.4 `GlassRow` — the app's most important component

```
┌────────────────────────────────────────────────────────────┐
│  ( ⬤ 38 )   Title 17/400                    ₹1,840  17/600 │
│    icon     Subtitle 15/400 secondary     Due tomorrow  13 │
└────────────────────────────────────────────────────────────┘
   18 ─ 14 ─ [ flex 2 ] ─ 12 ─ [ flex 1 ] ─ 18
```

| Property | Rule |
|---|---|
| Height | ~60pt at default type; grows, never fixed |
| Title | 1 line (2 for insights), ellipsis |
| Subtitle | 1 line (2 for insights), secondary |
| Trailing value | Right-aligned, 600 weight, tabular |
| Trailing caption | 13pt, urgency-coloured, or a 12pt/600 pill when overdue |
| Flex ratio | Title 2 : trailing 1 — the trailing column must ellipsize inside its third, not push the row apart |
| Accessibility | +1 line to every text budget once scaled 17pt ≥ 22pt |
| Semantics | Announces as one button, texts merged, long-press hint "explain" |

**The flex ratio is load-bearing.** A non-flexible trailing column takes its
full intrinsic width, and at 2× Dynamic Type "₹1,840 + Due 12 September"
overflowed the row — the single bug behind most of the app's old layout
complaints, since every screen is made of this widget.

### 6.5 `PressableRow` — the interaction contract

Every tappable row goes through it, so the whole app inherits: press feedback
within 100ms (opacity only — nothing reflows under the finger), down fast / up
gentle, button semantics for VoiceOver, optional long-press with a hint, and the
dim lifting when a long-press opens a sheet.

### 6.6 `GlassSection`

Optional UPPERCASE 13pt label, then one card of rows separated by inset
hairlines. Section labels in use: `Needs attention` · `Coming up` ·
`Price changes` · `Subscriptions` · `Bills` · plus per-domain labels in Timeline
when no chip filter is active.

### 6.7 Buttons

| Component | Spec | Use |
|---|---|---|
| `AccentButton` | 54pt tall, accent fill, radius 16, 17/600 `onAccent`, accent-@22% shadow (blur 18, y +8). Disabled = accent @ 40% | **One per screen, maximum** |
| `QuietButton` | Glass card, radius 16, 16pt vertical padding, 17/600 `label` | Secondary path, empty-state actions |
| Inline text button | 15/600 `label`, ≥44pt target | "Try again" beside an error |

### 6.8 `GlassEmptyState`

Vertical: 72pt icon badge · 18 · 19/700 title · 6 · 14/1.4 centred caption · 20
· optional `QuietButton`. Padding 60 vertical / 44 horizontal.

An empty state that explains itself but offers no way forward is a dead end —
if a scan would fix it, the action is `Scan`.

### 6.9 `SkeletonRows`

3–4 shimmering row silhouettes under the live activity line during a first scan.
**Skeletons, not spinners**, for anything over one second: a first scan runs for
minutes and a spinner cannot distinguish "working" from "hung".

### 6.10 `GlassDock`

Apple's native tab bar (`CNTabBar`) — the real Liquid Glass pill on iOS 26, not
an approximation. Four items with labels, accent tint, text scaling clamped to
1.3 (matching what iOS itself does), bottom inset 8 on devices without a home
indicator. Every scroll view reserves `kDockClearance` = 118.

### 6.11 Action sheet

Title (the insight), optional "From `<account>`" when several inboxes are
merged, then one row per action, each naming its destination:

| Destination | Affordance |
|---|---|
| Native app installed | Brand mark + app name |
| Public page | Globe — "opens in NoMail" |
| Payment or login | Out-arrow — "leaves NoMail" |

Correction row last (`Not a bill` / `Not a package` / `Not a subscription`),
visually separated, destructive styling reserved for genuinely destructive
things — a correction is reversible, so it is not red.

### 6.12 Explain sheet

Long-press a row → 2–3 sentences of plain language from the actual email, and
permission for the AI to contradict the app's own label. Offered only when it
can be answered (signed in, key present, `sourceEmailId` known). A gesture that
always apologises teaches the user to stop trying it.

### 6.13 Chips (Timeline)

Fixed `All` chip plus one per domain with a count; drag-reorderable by
long-press, and the order persists and drives section order. Active chip: accent
fill, `onAccent` label. Inactive: glass, `label` text. Pill radius, ≥44pt target.

### 6.14 Share bar (Money)

Single horizontal stacked bar, monochrome accent ramp at 92% / 64% / 42% / 24%,
`track` for "Other", with a 12pt legend beneath. Four services maximum, then
"Other". This is the only chart in the app.

---

## 7. Screens — composition, states, and what each must prove

Ordered by importance. Each entry gives the composition in render order, then
the states, then the Stitch prompt in §9.

### 7.1 Today — the glance

**Must prove:** the user can act without reading anything.

Composition, in order: header (date eyebrow + "Today" + account bubble / sync
badge) → demo footnote (demo mode only) → error row (inline, with "Try again"
beside it) → activity line (syncing, content present) → brief card → stat strip
→ `Needs attention` → `Coming up` → `All clear` row (when nothing is pressing) →
sync footnote → 118pt dock clearance.

- **Brief card.** 22/600 headline (≤4 lines) · 4pt bullets in secondary ·
  footer row: sparkles + "AI Brief" or "Daily brief" + accent "Read it all ›".
  Tappable *because* the headline is capped.
- **Stat strip.** One card, three tappable stats separated by 0.7pt hairlines:
  `Due Soon` → Money · `Subscriptions` → Money · `Arriving` → Timeline. 28/800
  tabular values over 13pt captions.
- **Needs attention** = `imminent` (< 6h or overdue). **Coming up** = `near`
  (≤ 72h). Ambient never appears here — it lives in Timeline.

| State | Design |
|---|---|
| Empty | `sparkles` · "No Insights Yet" · "Today gathers what matters from your Gmail — bills due, renewals, deliveries and a daily brief." · Scan button |
| First scan, empty snapshot | Centred spinner · "Scanning your Gmail" · live stage line ("Connecting to Google…" before the pipeline reports) · "Tap to watch the pipeline" · then `SkeletonRows` |
| Syncing with content | Slim glass activity line at top, chevron into Processing |
| Error | Neutral glass card, red 15pt text (≤2 lines), "Try again" inline |
| Nothing pressing | Single "All clear" row → Timeline |
| Demo | Footnote: "Demo data — sign in with Google for your own insights." |

### 7.2 Money — spend and price rises

**Must prove:** the user learns something about their money they did not know.

Composition: header "Money" → hero (44/800 monthly total, count-up 450ms, with
"vs before · `<n>` changes" caption) → share bar + legend → `Price changes` →
`Subscriptions` → `Bills` → dock clearance.

The hero says **"vs before"**, never "saved". The app can prove a price moved.
It cannot prove the user cancelled anything.

| State | Design |
|---|---|
| Empty | "No Money Insights Yet" + Scan |
| Loading | `SkeletonRows` |
| Price rise row | Old → new amount in the subtitle; the delta is the caption, urgency-neutral |

### 7.3 Timeline — everything, filtered

**Must prove:** nothing is lost, and finding one thing is fast.

Composition: header "Timeline" → chip row (All + per-domain counts,
drag-reorderable) → lazy `SliverList` of keyed domain sections → dock clearance.

| State | Design |
|---|---|
| Empty | "Nothing Yet" |
| Filter emptied while selected | Keep the chip visible, explain in place: "`<Domain>` is empty now — showing everything." |
| Long list | Virtualised slivers, `ValueKey(insight.id)` per row |

### 7.4 Settings — the trust surface

Grouped `GlassSection`s, each row a push. Accounts (multi-account, with an add
row) · AI · Scanning · Processing · Knowledge · Corrections · Backup & Restore ·
Notification time · Replay onboarding · About.

Every row that spends money or reads mail states its scope on the row, not only
on the screen behind it. See [[Settings Plan]].

### 7.5 Brief

Full daily summary — headline, bullets, and provenance ("written by AI from 412
emails" / "written from rules"). Empty: "No Brief Yet". **○ Not built:** brief
history (see D1 in [[PRD]]); when built, a segmented day picker at the top, last
7 days.

### 7.6 Processing — what the last sync did

Stage-by-stage list with counts, what the AI changed in plain language, and the
failure named exactly when something broke. Live while syncing. Empty: "No scan
yet".

This screen is the app's honesty made inspectable; it should read like a
receipt, not like a log.

### 7.7 AI — key, model, spend

Key state (Add / Replace / Remove, in-app, SecureStorage-backed), a live
"does it work right now" check, the model in use, and spend to date. States:
"Add your key" · "Checking…" · reason + retry on failure.

### 7.8 Scanning — scope and cost

How much mail, how far back, and **what it will cost**, priced from live
OpenRouter rates. When pricing is unavailable it shows nothing — "AI cost
unknown" — rather than a guess.

### 7.9 Knowledge — learned recipes

One row per recipe: what it recognises, how many insights it produced, and its
health. `Needs review` group for recipes with two thumbs-down and no successes.
Per-row disable / forget. Empty: "Nothing Learned Yet". **○ Not built:** "Forget
all learned recipes" (D3).

### 7.10 Corrections

Everything the user hid, each with Undo. Empty: "Nothing Hidden". Undo is
instant — filtering happens on the way out of the store, so nothing rescans.

### 7.11 Reader / WebView

In-app email and in-app web page. Spinner while loading, falls back to the web
version, ↗ to leave (≥44pt), and a feedback bar — "Did this work?" — whose
answer is recorded against the recipe. Login walls are excluded from the failure
count: a `WKWebView` carries no cookies and would convict correct recipes.

### 7.12 Onboarding, sign-in, money-shot

Three scenes, each demonstrating a capability rather than asserting a benefit:

| # | Headline | Shows |
|---|---|---|
| 1 | Your inbox, minus the inbox | Six real subjects sort themselves; three become insights, three fade |
| 2 | Money moves quietly | ₹1,737/mo across 6 subscriptions, one price rise marked |
| 3 | One tap, the right place | Three actions naming their destination before you tap |

Skip on every scene. Replayable from Settings. Scene 3 carries the scope line —
"NoMail will read your mail. It can never send, reply or delete." (recommended
in [[PRD]] §4.1; the disclosure moment is ours, not Google's).

Sign-in: 32/700 title, 16pt subtitle, `AccentButton` "Continue with Google",
`QuietButton` "Explore with sample data", 12pt legal footnote.

Money-shot (post-first-sync): the one celebratory moment in the app — what was
hiding in the inbox, revealed as counts and a total. Honours Reduce Motion by
rendering its end state.

### 7.13 Not built — designs needed

| Surface | Design requirement |
|---|---|
| **Home-screen widget** | Small: next thing due + its amount. Medium: three rows. Glass on the system wallpaper — no card-in-card. Never shows a number the app would not show in-app. |
| **Live Activity** | Delivery out-for-delivery only. One line, one tap target. |
| **Paywall** | Free = 1 account, rules only. Pro = multi-account, AI brief + audit, price alerts, backup (D5). On expiry, degrade to rules — never delete insights (D6). Price honestly; no countdown timers. |
| **Brief history** | Last 7 days, day picker (D1). |
| **Annual spend report** | One screen, one claim per section, no charts beyond the share bar. |

---

## 8. Accessibility requirements

These are acceptance criteria, not aspirations.

| Requirement | Rule | Status |
|---|---|---|
| Dynamic Type | Every row gains a line once scaled 17pt ≥ 22pt; no fixed heights around scaling text | Implemented; **△ visual pass on hardware at largest AX size still owed** |
| VoiceOver | Rows announce as buttons with merged labels; long-press hint "explain"; every icon-only button labelled | Implemented; **△ full walkthrough still owed** |
| Contrast | 4.5:1 for body and captions over the *blurred* card in both themes; informational text uses secondary, not tertiary | **△ spot-check on real glass still owed** |
| Touch targets | 44 × 44 minimum, visual size may be smaller | Implemented |
| Reduce Motion | Count-ups and celebrations render end state | Implemented |
| Dock scaling | Clamped to 1.3, matching iOS; long-press gives the system large-content viewer | Implemented |
| Colour independence | No information conveyed by colour alone — overdue also carries a pill and the word | Implemented |

Full audit trail: [[UX Backlog — ui-ux-pro-max audit]].

---

## 9. Copy rules

Design and copy are one deliverable here, because most of this UI *is* text.

- **Screen titles:** one word where possible — Today, Money, Timeline,
  Settings.
- **Section labels:** UPPERCASE, sentence-shaped — `Needs attention`, not
  `NEEDS_ATTENTION`.
- **Row titles name the party the user recognises**, not the payment rail.
  "CRED" names the gateway; the biller is the title. Getting this wrong is the
  most damaging copy defect in the app.
- **Subtitles say what the thing is**, in the user's words: "Electricity bill",
  "Annual renewal", "Out for delivery".
- **Captions say when it matters**: "Due tomorrow", "Overdue by 3 days",
  "Arrives Tuesday".
- **Amounts:** locale currency symbol, no decimals for whole amounts, tabular
  figures, right-aligned.
- **Dates:** `EEEE, d MMMM` for the header eyebrow; relative for captions
  ("tomorrow", "in 3 days") up to a week, then absolute.
- **Empty states:** title in Title Case, caption one sentence describing what
  will appear here, then the action.
- **Errors:** what failed, in the user's terms, plus the recovery beside it.
  Never an error code, never a stack trace, never a toast that covers a control.
- **Never claim what cannot be proved:** "vs before", not "saved"; "we read 412
  emails", not "we read everything".

---

## 10. Working with Google Stitch

**What Stitch is used for:** generating and iterating screen designs from
written prompts (and reference images), then exporting to Figma for annotation.
**What Stitch is not used for:** producing code that ships. NoMail's UI is
Flutter Cupertino composed from `glass.dart`; the exported HTML/CSS is a
description of a decision, not an implementation.

### 10.1 The loop

```mermaid
flowchart LR
    A[This document] --> B[Paste global theme prompt]
    B --> C[One screen per prompt · §11]
    C --> D[Attach reference screenshot]
    D --> E[Iterate: 1 change per turn]
    E --> F{Passes the §12 checklist?}
    F -- no --> E
    F -- yes --> G[Export to Figma · annotate]
    G --> H[Save under NoMail/Design/stitch/]
    H --> I[Implement with glass.dart primitives]
```

**One screen per prompt, one change per iteration.** Asking for four screens in
one prompt gives four half-designs with inconsistent spacing.

**Attach a reference screenshot** of the current build for any screen that
exists — capture from the simulator at iPhone 16 Pro size and hand it over with
the prompt. Stitch matches an existing look far better than it invents one that
matches a written description.

### 10.2 What Stitch will get wrong — and what to do about it

| Stitch behaviour | Do this |
|---|---|
| Renders "glass" as a flat translucent card, no real backdrop blur | Accept it. Judge *layout and hierarchy* from Stitch; the material comes from `GlassCard`. Ask for the flat card fills in §3.1/§3.2, not for blur. |
| Substitutes Material icons for SF Symbols | Accept placement, note the intended SF Symbol in the Figma annotation. |
| Has no SF Pro | Specify **Inter**, keep the negative tracking from §3.3. |
| Wants to add colour, gradients, coloured category chips | Reject. Restate: monochrome ink accent, colour only as urgency *text*. This is the most common drift. |
| Wants to add illustrations to empty states | Reject. §6.8 is the empty-state formula. |
| Renders a web-style bottom nav bar | Accept as a stand-in for the native pill; do not copy its geometry. |
| Uses proportional digits in amount columns | Reject and restate: tabular figures. |
| Invents copy | Reject. Every string in §11's prompts is real; Stitch must not paraphrase them. |
| Produces a light-only design | Ask for the dark variant explicitly, as a separate generation with §3.2 values. Dark is a design, not a filter. |

### 10.3 Global theme prompt — paste at the start of every Stitch session

```text
Design system for all screens in this project — apply to every generation:

Platform: iOS mobile app, 393 x 852 (iPhone 16 Pro). Native iOS feel, not web.
Font: Inter. Tight negative letter-spacing: -0.8 at 34px, -0.4 at 17px, -0.3 at 22px.
Numbers always use tabular figures.

Light theme:
  background: vertical gradient #F3F5FA (top) to #EDEFF4 (bottom)
  cards: gradient #FBFBFD to #F5F6F9, 1px #FDFDFE border, radius 22,
         shadow #101828 at 7%, blur 26, y+10
  primary text #0B0C0F, secondary text #87878D
  accent (buttons, active tab): #15171B with #FFFFFF label
  dividers #E6E6E9, icon badge circles #EFEFF1
Dark theme:
  background #0A0C12 to #101319, cards #2D2E34 to #1B1D23, 1px #3A3B41 border
  primary #FFFFFF, secondary #9F9FA8, accent #F2F3F5 with #101214 label
  dividers #2C2E35, icon badge circles #31333A

Colour discipline — this is strict:
  ONE accent, monochrome ink. No brand hue anywhere.
  Red #FF3B30 and orange #FF9500 appear ONLY as caption text (overdue / due soon).
  Never a coloured fill, never a coloured icon, never a coloured border.
  No coloured category chips, no gradients other than the ones specified.

Layout: 20px card gutters, 4px spacing rhythm, 22 card radius, 16 button radius,
100 pill radius. List rows are ~60px tall: 38px circular icon badge, 14px gap,
title 17px/400 over subtitle 15px/400 secondary, right-aligned value 17px/600
over a 13px caption. Divider hairlines inset 70px from the left.
Bottom: floating translucent tab bar with 4 labelled items
(Today, Money, Timeline, Settings). Content reserves 118px above it.

No illustrations. No decorative imagery. No marketing copy.
Use the exact strings I give you; do not paraphrase them.
```

### 10.4 Where files live

```
NoMail/Design/
  stitch/            exported HTML/CSS per screen, named <screen>-<light|dark>-v<n>
  figma/             annotated frames, one page per screen
  reference/         simulator screenshots fed to Stitch
  decisions.md       what was accepted, what was rejected, and why
```

`decisions.md` matters more than the exports. A rejected design with a recorded
reason stops the same drift being re-litigated three sessions later.

---

## 11. Stitch prompts, per screen

Paste §10.3 first, then one of these. Real copy strings throughout — the numbers
are plausible demo values, not claims.

### 11.1 Today

```text
Screen: "Today" — the app's home glance.

Header: small secondary line "Monday, 10 August", below it large 34px/700 title
"Today", and on the right a 36px circle with the letter "V" in it.

Then a large card, tappable:
  22px/600 headline "Three bills due this week, and Netflix went up ₹100."
  Three bulleted lines, 15px secondary, small round bullets:
    "₹4,120 across an electricity bill, a card payment and broadband"
    "Netflix renewed at ₹749, up from ₹649 last month"
    "Two parcels arriving Tuesday"
  Footer row: small sparkle icon + "AI Brief" in secondary, then, right of it,
  "Read it all ›" in the accent colour, 13px/600.

Then a short card split into three equal tappable stats separated by thin
vertical hairlines, each a 28px/800 number over a 13px secondary caption:
  "3" / "Due Soon"      "6" / "Subscriptions"      "2" / "Arriving"

Then an uppercase 13px secondary section label "NEEDS ATTENTION" and a card of
rows (icon badge, title, subtitle, right-aligned value, caption under it):
  BESCOM · "Electricity bill" · "₹2,340" · caption "Overdue by 2 days" as a small
    red pill
  HDFC Bank · "Credit card payment" · "₹1,780" · red caption "Due today"

Then "COMING UP" and a card of rows:
  Netflix · "Renews at the new price" · "₹749" · orange caption "In 2 days"
  Amazon · "Return window closes" · "" · orange caption "In 3 days"
  Blue Dart · "Out for delivery" · "" · secondary caption "Tomorrow"

Then a small centred 13px secondary footnote:
  "Synced 8:02 am · 412 emails scanned"

Leave 118px of clear space above the floating tab bar. Today is the active tab.
```

Follow-ups, one per turn: `Same screen, empty state:` … `Same screen, first-scan
loading state:` … `Same screen, sync error state:` … `Same screen, dark theme.`

### 11.2 Today — empty, loading, error

```text
Same screen, three variants, one per frame:

1. EMPTY: header as before, then a centred block — 72px circular badge with a
   sparkle icon, 19px/700 "No Insights Yet", then centred 14px secondary
   "Today gathers what matters from your Gmail — bills due, renewals,
   deliveries and a daily brief.", then a full-width quiet glass button "Scan".

2. FIRST SCAN: header, then a centred block — small iOS activity spinner,
   19px/700 "Scanning your Gmail", 15px secondary "Reading bills…", 13px
   secondary "Tap to watch the pipeline". Below it, three grey placeholder rows
   in the shape of list rows (circle + two bars + a short right-aligned bar),
   low contrast, as loading skeletons. No progress bar.

3. ERROR: header, then a neutral card (NOT red) containing 15px red text
   "Couldn't reach Gmail. Check your connection." with a "Try again" text
   button on the right of the same card. Normal content below it.
```

### 11.3 Money

```text
Screen: "Money".

Header: 34px/700 "Money".

Hero card, centred: 15px secondary label "Monthly subscriptions", then a very
large 44px/800 tabular number "₹1,737", then 13px secondary "vs before · 2
changes".

Below it inside the same card: one thin horizontal stacked bar, 8px tall, fully
rounded, made of four shades of the accent ink (92%, 64%, 42%, 24% opacity) plus
a light grey segment for "Other". Under the bar, a single 12px legend row: small
rounded colour swatch + service name for "Netflix", "Spotify", "iCloud",
"Prime", "Other".

Section "PRICE CHANGES", card of rows:
  Netflix · "₹649 → ₹749 monthly" · "+₹100" · caption "Since 2 August"
  Spotify · "₹119 → ₹149 monthly" · "+₹30" · caption "Since 28 July"

Section "SUBSCRIPTIONS", card of rows, each with a right-aligned amount and a
secondary caption of its renewal date:
  Netflix ₹749 "Renews 12 Aug" · Spotify ₹149 "Renews 18 Aug" ·
  iCloud ₹219 "Renews 21 Aug" · Prime ₹179 "Renews 30 Aug"

Section "BILLS", card of rows:
  BESCOM · "Electricity" · "₹2,340" · red caption "Overdue by 2 days"
  ACT Fibernet · "Broadband" · "₹1,180" · orange caption "Due in 2 days"

118px clear above the tab bar. Money is the active tab.
```

### 11.4 Timeline

```text
Screen: "Timeline".

Header: 34px/700 "Timeline".

Below it a horizontally scrolling row of pill chips, 44px tall targets. First
chip "All" is active: filled with the accent ink, label in the inverse colour.
The rest are translucent glass pills with a count after the label:
"Money 14", "Deliveries 6", "Travel 3", "Work 9", "Reads 22", "Security 2",
"Identity 1".

Then uppercase section labels, each with a card of rows beneath:
  "MONEY" — BESCOM "Electricity bill" ₹2,340 red "Overdue by 2 days";
            Netflix "Renews at the new price" ₹749 orange "In 2 days"
  "DELIVERIES" — Blue Dart "Out for delivery" caption "Tomorrow";
                 Amazon "Return window closes" orange "In 3 days"
  "TRAVEL" — IndiGo "Check-in open" caption "Fri, 14 Aug"
  "READS" — Stratechery "3 new pieces" caption "This week"

118px clear above the tab bar. Timeline is the active tab.
```

### 11.5 Settings

```text
Screen: "Settings" — this is the app's trust surface, so every row states its
scope rather than hiding it.

Header: 34px/700 "Settings".

Section "ACCOUNTS", card of rows with a circular initial avatar on the left:
  "victor@gmail.com" · subtitle "412 emails scanned today" · caption "Primary"
  "work@company.com" · subtitle "88 emails scanned today"
  "Add another account" with a plus icon badge

Section "INTELLIGENCE", card of rows, each with a chevron:
  "AI" · subtitle "Key set · Claude Opus 5" · right caption "$0.42 this month"
  "Scanning" · subtitle "Last 30 days, 7 queries" · right caption "~$0.02 a scan"
  "Processing" · subtitle "What the last scan read and changed"
  "Knowledge" · subtitle "9 rules the app wrote itself" · right caption
    "1 needs review"
  "Corrections" · subtitle "4 things you hid"

Section "DATA", card of rows:
  "Backup & Restore" · subtitle "iCloud · last backup 2 days ago"
  "Daily brief" · subtitle "Every morning" · right value "8:00 am"

Section "ABOUT", card of rows:
  "Replay onboarding", "Privacy", "Version 1.4.0 (86)" with no chevron.

118px clear above the tab bar. Settings is the active tab.
```

### 11.6 Action sheet

```text
An iOS bottom sheet over a dimmed Today screen, max 480px wide, centred.

Sheet title 17px/600 "BESCOM — electricity bill", below it 13px secondary
"From victor@gmail.com".

Then action rows, 56px tall, each with a leading 38px badge and a trailing hint
that says where the tap goes:
  "Pay in Google Pay" · trailing small out-arrow + 12px secondary "leaves NoMail"
  "View the bill" · trailing globe icon + 12px secondary "opens in NoMail"
  "Read the original email" · trailing globe icon + "opens in NoMail"
Separated below by a gap:
  "Not a bill" · plain label, no red, 13px secondary subtitle "Hides bills like
  this. Undo any time in Settings."

Bottom: a full-width "Cancel" row in a separate rounded group.
```

### 11.7 Knowledge

```text
Screen: "Knowledge" — pushed screen with a back chevron and the title
"Knowledge" as a 34px/700 header.

Intro footnote, 13px secondary, centred, 2 lines:
"Rules NoMail wrote for itself after seeing the same shape of email more than
once. They run free and offline. Disable or forget any of them."

Section "NEEDS REVIEW", card of one row:
  "Swiggy order updates" · subtitle "Its links went nowhere twice" ·
  right caption "3 insights" · row has a chevron

Section "WORKING", card of rows:
  "Zerodha contract notes" · "Learned 2 Aug" · "18 insights"
  "BESCOM bill notices" · "Learned 28 July" · "6 insights"
  "Cult.fit renewals" · "Learned 26 July" · "4 insights"

Bottom: a quiet glass button "Forget all learned rules", and under it a 13px
secondary footnote "NoMail will relearn them as the mail arrives."
```

### 11.8 Processing

```text
Screen: "Processing" — pushed screen, 34px/700 header "Processing", eyebrow
above it 15px secondary "Last scan · 8:02 am".

A card of stage rows, each with a small filled checkmark badge on the left, a
17px title, a 15px secondary subtitle and a right-aligned tabular count:
  "Fetched" · "7 Gmail queries" · "412"
  "Extracted" · "Hand-written rules" · "38"
  "Recognised" · "9 learned rules" · "11"
  "Watched prices" · "2 changes found" · "2"
  "Merged" · "Duplicates collapsed" · "44"
  "Audited by AI" · "3 dropped, 2 renamed" · "44"
  "Learned" · "1 new rule written" · "1"

Then section "WHAT THE AI CHANGED", card of rows with plain-language lines:
  "Renamed 'CRED' to 'HDFC Bank credit card'"
  "Dropped a promotional email read as a bill"
  "Dropped a newsletter read as a delivery"

Then a 13px secondary footnote: "Scanned 412 emails in 1 min 48 s · $0.018".
```

### 11.9 Onboarding — scene 1 of 3

Sent to Stitch 2026-08-10; generated screen recorded in [[Design/decisions]].

```text
Onboarding screen 1 of 3 for NoMail, an iOS app that reads a Gmail mailbox and
shows only the things that need doing. Mobile, 390x844, native iOS feel — not a
web page.

Top bar: on the left a 13px grey line "1 of 3"; on the right a 15px grey text
button "Skip".

The demonstration, and the biggest element on screen — a tall frosted glass
card, 22px radius. Its top half shows three structured rows: a 38px grey
circular icon badge on the left, a 17px title, a 15px grey subtitle, and a
right-aligned 17px semibold amount:
  "BESCOM" / "Electricity bill" / "₹2,340", 13px red caption "Due in 2 days"
  "Netflix" / "Renews at the new price" / "₹749", orange caption "In 2 days"
  "Blue Dart" / "Out for delivery", grey caption "Tomorrow"
Then a hairline divider inset 70px from the left, and below it three raw email
subject lines as plain unstructured 15px text with a tiny grey sender line under
each, all faded to about 25% opacity to show they were discarded:
  "Your weekly newsletter is here" / "Stratechery"
  "50% off everything, ends tonight" / "Myntra"
  "Re: lunch tomorrow?" / "Anil"

Below the card: a 32px bold headline with tight negative letter-spacing, "Your
inbox, minus the inbox", then two lines of 16px grey body text: "NoMail sorts
your mail into things that need doing, and everything else. You only ever see
the first kind."

Bottom: three page dots, the first filled with the ink accent, then a full-width
54px ink-filled button, 16px corner radius (NOT a pill), white 17px semibold
label "Next".

Strict rules: no illustrations, no photos, no gradients except the background
wash and the card fill. Red and orange appear ONLY as those caption texts.
Amounts use tabular figures. No marketing copy.
```

### 11.10 Onboarding — scene 2 of 3

```text
Onboarding screen 2 of 3. This screen demonstrates that the app finds money the
user has lost track of.

Top bar: "2 of 3" left, "Skip" right.

A frosted glass card, 22px radius, 20px padding, as the hero:
  15px grey label "Monthly subscriptions"
  a very large 44px extra-bold tabular number "₹1,737"
  13px grey line "across 6 subscriptions · 1 price rise"
  one thin 8px-tall fully-rounded stacked bar made only of shades of the ink
    accent at 92%, 64%, 42% and 24% opacity plus one light grey segment
  a single 12px legend row: "Netflix", "Spotify", "iCloud", "Prime", "Other"

A second card of three rows, hairline dividers inset 70px:
  "Netflix" / "₹649 → ₹749 monthly" / "+₹100" / grey "Since 2 August"
  "Spotify" / "₹119 → ₹149 monthly" / "+₹30" / grey "Since 28 July"
  "iCloud" / "200 GB storage" / "₹219" / grey "Renews 21 Aug"

Below: a 32px bold headline, visibly the largest text after the ₹1,737, "Money
moves quietly", then two lines of 16px grey body: "NoMail totals what you
actually pay each month, and tells you when a price goes up without asking."

Bottom: three page dots with the second filled, then a full-width 54px
ink-filled button, 16px radius, label "Next".

Strict rules: no charts other than that single stacked bar. The bar and legend
are monochrome ink shades only. Tabular figures. No marketing copy.
```

### 11.11 Onboarding — scene 3 of 3

```text
Full-screen onboarding scene, no tab bar. Centred column.

Small 13px secondary progress line "3 of 3" at the top, and a 15px "Skip" text
button in the top-right.

Middle: a stack of three demo action rows inside a glass card, each naming its
destination — "Pay in Google Pay · leaves NoMail", "Track this parcel · opens in
NoMail", "Manage this subscription · leaves NoMail" — with small trailing icons.

Below the card: 32px/700 headline "One tap, the right place", then 16px secondary
body, two lines: "Every action says where it lands before you tap it. NoMail will
read your mail. It can never send, reply or delete."

Bottom: full-width accent button "Continue with Google", below it a quiet glass
button "Explore with sample data", below that a 12px secondary centred footnote
"Read-only access. Your insights stay on this device."
```

### 11.12 Sign-in

```text
The sign-in screen — what a returning user sees when they skipped onboarding, so
it must carry the whole promise on its own. Content weighted to the lower half.

Upper area, left-aligned: a 32px bold headline on two lines, "Your inbox, minus
the inbox", then a 16px grey subtitle on three lines: "NoMail reads your Gmail
and shows only the things that need doing — bills, renewals, parcels, meetings —
each with the tap that finishes it."

Middle: a frosted glass card holding three compact scope rows, hairline dividers
inset 70px, each a 38px grey icon badge + 17px title + 15px grey subtitle:
  "Reads your mail" / "Only to find what needs doing"
  "Never sends or deletes" / "The app has no way to do either"
  "Stays on this device" / "There is no NoMail account"

Lower block: a full-width 54px ink-filled button, 16px radius, label "Continue
with Google"; directly below it a full-width 54px frosted glass secondary button
with a hairline border and ink label "Explore with sample data"; then a centred
12px grey footnote on two lines "Read-only Gmail access. You can disconnect any
time in Settings."

Strict rules: no logo lockup, no Google logo, entirely monochrome ink and grey,
exactly one filled ink button, no feature bragging.
```

### 11.13 First-sync reveal (money-shot)

```text
The first-sync reveal — appears once, immediately after the first scan finishes,
and is the only celebratory moment in the product. No top bar, no back button.

A 13px grey centred line "Scanned 412 emails in 1 min 48 s".
A 32px bold centred headline "Here's what was hiding in your inbox".

A frosted glass card split into a 2x2 grid of four stats separated by hairlines,
each a 28px extra-bold tabular number over a 13px grey caption:
  "44" / "Things that need doing"      "₹1,737" / "Monthly subscriptions"
  "3" / "Bills due this week"          "2" / "Price rises found"

A second card listing the three most pressing items as rows:
  "BESCOM" / "Electricity bill" / "₹2,340" / red "Overdue by 2 days"
  "HDFC Bank" / "Credit card payment" / "₹1,780" / red "Due today"
  "Netflix" / "Renews at the new price" / "₹749" / orange "In 2 days"

Bottom: a full-width 54px ink-filled button, 16px radius, "See my day", and
under it a 13px grey centred footnote "Nothing was changed in your mailbox."

Strict rules: no confetti, no illustrations, no badges. Celebration is conveyed
only by the size of the numbers and the calm of the layout. Red and orange only
as those caption texts. No exclamation marks.
```

### 11.14 Widget — ○ Not built

```text
Two iOS home-screen widgets on a neutral wallpaper, translucent glass style.

Small (2x2): 13px secondary "Due tomorrow", 22px/700 "BESCOM", 28px/800 tabular
"₹2,340". Nothing else.

Medium (4x2): 13px secondary header "Today · 3 need attention", then three
compact rows, each a small circular badge, a 15px title, and a right-aligned
15px/600 value: "BESCOM ₹2,340" with a red "Overdue" caption, "HDFC Bank ₹1,780"
with a red "Today" caption, "Netflix ₹749" with an orange "In 2 days" caption.

Monochrome. No coloured fills. No chart. No app logo lockup.
```

---

## 12. Design acceptance checklist

Run before accepting any Stitch frame or merging any UI change.

- [ ] Backdrop is the wash; every card blurs it; no card inside a card.
- [ ] One accent only. No hue anywhere except red/orange **as caption text**.
- [ ] At most one `AccentButton` on the screen.
- [ ] Every amount and count uses tabular figures and sits in the same column.
- [ ] Every row that leaves the app names its destination first.
- [ ] Empty, loading and error states all exist and all offer a way forward.
- [ ] Loading over one second is a skeleton, not a spinner.
- [ ] 118pt reserved above the dock; nothing hides behind it.
- [ ] Section labels UPPERCASE 13pt; screen title 34/700 with a −0.8 track.
- [ ] Nothing is a fixed height around text that scales.
- [ ] Checked at largest accessibility text size — rows grew, nothing truncated.
- [ ] Checked in dark theme as its own design, not as an inversion.
- [ ] Reduce Motion honoured: count-ups and celebrations render end state.
- [ ] Every icon-only control has an accessibility label and a 44pt target.
- [ ] No number on screen the app could not defend if asked how it got it.
- [ ] Copy is the exact strings from this document — no paraphrase, no marketing.

---

## 13. Open design decisions

Product decisions live in [[PRD]] §8 (D1–D8). These are the design-side calls
still open; recommendation given, the call is yours.

| # | Decision | Recommendation |
|---|---|---|
| DS1 | Learned insights are visually identical to hand-written ones. Should a learned card be marked? | **No badge, but a line in the explain sheet** — "recognised by a rule NoMail wrote on 2 Aug". A badge invites distrust of the app's own output; the explain sheet answers it on demand. |
| DS2 | Demoted learned cards (D8: 3 ignored appearances) need a visual state | Move to a `Quieter` section at the bottom of Timeline, no styling change. Dimming implies broken. |
| DS3 | The accent is ink, so the active dock item and a primary button share one colour | Keep. It is the discipline that makes the app look premium. Revisit only if a usability test shows the dock reads as disabled. |
| DS4 | Brand marks are 31 entries; unknown senders fall back to a domain icon | Add a lettered fallback (first initial on `badgeFill`) before adding more marks. A repeated generic icon is what makes a list look machine-made. |
| DS5 | Money's share bar caps at 4 services + Other | Keep 4. Five monochrome shades stop being distinguishable. |
| DS6 | Paywall placement | After the money-shot, never before first value. The reveal *is* the pitch. |
| DS7 | iPad gets a 560pt column, not a two-pane layout | Keep for now; a master–detail split needs a real iPad usage signal first. |

---

## 14. Status

**Implemented and matching this document:** tokens · all §6 components · Today,
Money, Timeline, Settings, Brief, Processing, AI, Scanning, Knowledge,
Corrections, Reader, WebView, onboarding, sign-in, money-shot · press feedback ·
skeletons · Reduce Motion gating · row semantics · 44pt targets · iPad readable
width.

**△ Debt, needs a human on hardware:** Dynamic-Type visual pass at the largest
accessibility size · VoiceOver walkthrough · contrast spot-check over real glass
blur. All three are listed as still-open in
[[UX Backlog — ui-ux-pro-max audit]].

**○ Not built, design needed:** widget · Live Activity · paywall · brief history
· annual spend report · "Forget all learned rules".

---

Related: [[PRD]] · [[One App Vision]] · [[UX Backlog — ui-ux-pro-max audit]] ·
[[Settings Plan]] · [[Actions API]] · [[Architecture]] · [[Roadmap]] ·
[[Skills/animated-onboarding/SKILL]]
