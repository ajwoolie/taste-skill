---
name: web-design-guidelines
description: Style-agnostic web design standards for any interface, including product UI, dashboards, and forms that other taste skills put out of scope. Measurable rules for layout, spacing, type scale, contrast, interactive states, data display, motion, responsive behavior, accessibility (WCAG 2.2 AA), and performance budgets. Use when building to spec or auditing an existing UI. Pairs with any aesthetic skill.
---

# Web Design Guidelines

> The craft floor for any web interface. Style-agnostic, measurable, checkable.
> This skill does not choose an aesthetic. It defines what "correct" means once an aesthetic is chosen.

Every rule below is either a **number** or a **binary condition**. If a rule cannot be verified by
measuring something or by answering yes/no, it does not belong in this file. Taste lives in the other
skills; this one is the part you can fail.

---

## 0. HOW TO USE THIS SKILL

### 0.A Two modes

**BUILD mode** (default) - you are writing new UI. Apply Sections 2-14 as you write, then run the
pre-ship checklist in Section 16 before declaring the work done.

**AUDIT mode** - you are reviewing existing UI. Follow the review protocol in Section 15. Produce a
severity-ranked report. Do not silently rewrite code you were asked to review.

Declare the mode in one line before starting: *"Web design guidelines: BUILD mode, applying to the
checkout flow"* or *"Web design guidelines: AUDIT mode, reviewing src/app/dashboard."*

### 0.B What this skill pairs with

| Pair with | For |
| --- | --- |
| `design-taste-frontend` (taste-skill) | Landing pages and portfolios. It picks the visual language, this file holds the floor. |
| `minimalist-ui` / `high-end-visual-design` / `industrial-brutalist-ui` | The aesthetic is already chosen. This file keeps it shippable. |
| `redesign-existing-projects` | Redesign work. That skill finds the generic patterns, this one supplies the pass/fail thresholds. |
| `full-output-enforcement` | Long builds where the agent truncates. |

This skill also covers the surfaces taste-skill declares out of scope: dashboards, dense product UI,
data tables, multi-step forms, settings screens, admin panels.

### 0.C Precedence

1. **Accessibility and performance rules are floors, not defaults.** An existing design system does
   not override them. A brand guideline does not override them. If the brand's blue fails contrast on
   white, the brand's blue does not go on white as body text.
2. **A real design system beats this file's defaults.** If the project uses Material, Fluent, Carbon,
   Polaris, Radix, or shadcn/ui, use their scale, spacing, and tokens. This file fills gaps and
   arbitrates conflicts; it does not replace a system that is already installed.
3. **This file's defaults beat improvisation.** Where nothing is specified, use the numbers here
   rather than inventing per-component values.

### 0.D Framework neutrality

Values are given in CSS units. Tailwind equivalents appear in parentheses where they help. Nothing
here requires React, Tailwind, or any specific stack. Every rule applies equally to vanilla CSS,
Vue, Svelte, Astro, Rails views, and server-rendered HTML.

---

## 1. THE TEN NON-NEGOTIABLES

Fail any one of these and the interface is not shippable, regardless of how it looks.

1. **Contrast.** Body text >= 4.5:1, large text (>= 24px, or >= 18.66px bold) >= 3:1, interactive
   boundaries and meaningful icons >= 3:1. (Section 5.C)
2. **Visible focus.** Every focusable element shows a `:focus-visible` indicator with >= 3:1 contrast
   against both the element and the surrounding surface. Never `outline: none` without a replacement.
   (Section 6.B)
3. **Keyboard reach.** Every interactive element is reachable and operable by keyboard, in a logical
   order, with no traps and no hidden-but-focusable elements. (Section 13.C)
4. **Hit targets.** >= 24x24 CSS px minimum (WCAG 2.2 SC 2.5.8), 44x44 target on touch surfaces.
   (Section 6.D)
5. **Reflow.** The layout works at 320 CSS px wide and at 200% zoom with no horizontal scrolling of
   the page and no clipped content. (Section 11.D)
6. **Labels.** Every form control has a programmatic label. Placeholder is never the label.
   (Section 7.A)
7. **Alt text.** Every `<img>` has an `alt` attribute: descriptive for meaningful images, `alt=""`
   for decorative ones. (Section 9.E)
8. **Reduced motion.** Everything that moves collapses to static or near-static under
   `prefers-reduced-motion: reduce`. (Section 12.E)
9. **Reserved space.** Images, embeds, ads, and late-loading content have their space reserved before
   they arrive. CLS <= 0.1. (Section 14.C)
10. **Full state coverage.** Every surface that loads, submits, or can be empty has explicit loading,
    empty, and error states. The success path alone is half a feature. (Section 6.E)

---

## 2. LAYOUT AND GRID

### 2.A Breakpoints (defaults)

| Name | Min width | Columns | Page gutter |
| --- | --- | --- | --- |
| base | 0 | 1 | 16px |
| sm | 640px | 1 | 24px |
| md | 768px | 2 (or 8-col grid) | 24px |
| lg | 1024px | 3-4 (12-col grid), sidebar appears | 32px |
| xl | 1280px | 12-col, container caps | 40px |
| 2xl | 1536px | 12-col, whitespace grows, content does not | 40px |

* **Mobile-first.** Write the base rule for the narrow case, add `min-width` queries upward. Never
  write a desktop layout and then undo it with `max-width` overrides.
* **Never add a breakpoint for one component.** Use a container query instead (Section 11.F).
* **Standardize once per project.** Two competing breakpoint sets in one codebase is a defect.

### 2.B Container and content widths

| Surface | Max width |
| --- | --- |
| Marketing page container | 1200-1440px |
| App shell content area | 1200px, or fluid with a min 24px gutter |
| Long-form article body | 640-720px |
| Single-column form | 480-560px |
| Standard modal | 480-640px |
| Confirmation dialog | 400-480px |
| Toast / snackbar | 320-420px |

Content never runs edge to edge on a 27-inch monitor. If a section is deliberately full-bleed
(imagery, color band), the **text inside it** still respects the container.

### 2.C Grid rules

* **CSS Grid for structure, Flexbox for a single axis of items.** Multi-column layouts built from
  flex percentage math (`width: calc(33.333% - 1rem)`) are a defect: they break at the third
  breakpoint every time.
* **Gutters come from `gap`,** never from margins on children. Margin-based gutters produce the
  leading or trailing gap bug.
* **Column counts halve, they do not scramble.** 12 -> 6 -> 3, or 4 -> 2 -> 1. Do not go 4 -> 3 -> 2 -> 1
  through four breakpoints; each extra step is another layout to maintain and test.
* **Declare the narrow-viewport collapse in the same place as the wide layout.** "Tailwind will
  handle it" is not a collapse strategy.

### 2.D Alignment

* **One alignment axis per block.** A left-aligned headline over centered body text over a
  right-aligned CTA is three decisions where there should be one.
* **Edges align across sections.** The container's left edge is the same x-coordinate in every
  section of a page. Section-specific padding that shifts the text edge by 8px reads as a bug.
* **Optical alignment overrides mathematical alignment** in exactly these cases, and no others:
  * Icons next to text: align by optical mass, not bounding box.
  * Play triangles inside circles: shift right by 5-8% of the circle diameter.
  * Punctuation and quote marks at the start of a line: hang them outside the text edge.
  * Large type: negative letter-spacing plus a small negative left offset to align the glyph, not
    the sidebearing.
* **Baseline alignment for side-by-side content.** Cards in a row align their titles, their bodies,
  and their CTAs on shared lines. If content lengths vary, pin the CTA to the card bottom
  (`margin-top: auto` in a flex column) so the buttons form one horizontal line.

---

## 3. SPACING SYSTEM

### 3.A The scale

Base unit **4px**. Allowed values only:

```
4  8  12  16  24  32  48  64  96  128  160
```

* Anything not on the scale is a defect unless it is an optical correction with a comment explaining
  it (`/* -2px optical: icon sits high in its box */`).
* Below 16px the scale is dense (4/8/12) because component-internal spacing needs resolution. Above
  32px it grows geometrically because section rhythm does not need 40 vs 44.
* **One scale per project.** Do not run a 4px scale in components and an 8px scale in layout.

### 3.B Proximity is the rule that does the work

**Space inside a group is always smaller than space around the group.** Most "unpolished" UI is a
proximity failure, not a taste failure.

| Relationship | Gap |
| --- | --- |
| Label to its input | 6-8px |
| Input to its error text | 4-6px |
| Icon to its label | 8px |
| Title to its body copy | 8-12px |
| Between form fields | 16-24px |
| Between field groups / fieldsets | 32-40px |
| Between cards in a grid | 16-24px |
| Between subsections | 48-64px |
| Between page sections | 64-96px (dense), 96-160px (airy) |

If the gap between a heading and its own paragraph equals the gap to the next heading, the hierarchy
is broken no matter how good the type is.

### 3.C Component padding

| Component | Padding |
| --- | --- |
| Button (small / default / large) | 8px 12px / 10px 16px / 14px 24px |
| Input field | 10px 12px (44px total height on touch) |
| Card | 16px (compact), 24px (default), 32-40px (feature) |
| Modal body | 24px, header/footer 16-24px |
| Table cell | 12px 16px (default density) |
| Page section vertical | 48-64px mobile, 64-128px desktop |

### 3.D Margin discipline

* **Prefer `gap` over margins.** Gap cannot collapse, cannot double up, and cannot leak.
* When margins are unavoidable, use **one direction only** across the whole project (bottom-only is
  the common choice). Mixing `margin-bottom` on some components and `margin-top` on others produces
  unpredictable collapse.
* **Components own their internal spacing; layouts own the space between components.** A card that
  sets its own `margin-bottom` cannot be reused in a grid.

---

## 4. TYPOGRAPHY

### 4.A Type scale

Modular scale on a 16px base. Common ratios: 1.125 (major second), 1.2 (minor third), 1.25 (major
third), 1.333 (perfect fourth), 1.5 (perfect fifth). **Use 1.2 for dense product UI, 1.25 for
general web, 1.333+ only when the display sizes are genuinely large.**

Default scale (1.25):

| Token | rem | px | line-height | tracking | Use |
| --- | --- | --- | --- | --- | --- |
| xs | 0.75 | 12 | 1.4 | +0.01em | Legal, table meta, timestamps |
| sm | 0.875 | 14 | 1.45 | 0 | Secondary UI, helper text, captions |
| base | 1 | 16 | 1.5-1.6 | 0 | Body copy, inputs |
| lg | 1.25 | 20 | 1.45 | -0.005em | Lead paragraph, card title |
| xl | 1.5 | 24 | 1.35 | -0.01em | h3 |
| 2xl | 1.875 | 30 | 1.25 | -0.015em | h2 |
| 3xl | 2.25 | 36 | 1.2 | -0.02em | h1 on small screens |
| 4xl | 3 | 48 | 1.1 | -0.025em | h1 desktop |
| 5xl | 3.75 | 60 | 1.05 | -0.03em | Display |
| 6xl | 4.5 | 72 | 1.0 | -0.035em | Display large |

**Maximum 6 steps in active use on one page.** A page using nine distinct sizes has no hierarchy, it
has a font-size soup.

### 4.B The two inverse rules

* **Line-height falls as size rises.** 1.5-1.6 at body size, 1.4 at 20-24px, 1.2 at 36px, 1.0-1.1 at
  display sizes. A 48px headline at `line-height: 1.5` looks like an accident.
* **Tracking falls as size rises.** 0 at body, negative above 20px (down to -0.035em at display),
  positive (+0.04 to +0.12em) only for small uppercase labels. Never apply negative tracking below
  16px; it destroys legibility.

**Exception, mandatory:** italic display type containing a descender (`y g j p q`) needs
`line-height: 1.1` minimum plus 4-8px bottom reserve on the wrapper, or the descender clips.

### 4.C Measure (line length)

| Content | Measure |
| --- | --- |
| Long-form article body | 60-75ch |
| UI paragraph, section description | 45-65ch |
| Card body, tooltip | 35-50ch |
| Display headline | 20-30ch, max 2-3 lines |
| Label, caption | <= 40ch |

Set it with `max-width` in `ch` units, not by hoping the container is the right size.

### 4.D Fluid type

Use `clamp()` for anything above 24px so the display scale does not jump at breakpoints:

```css
/* clamp(min, preferred, max) - preferred pairs a rem base with a vw slope */
--text-display: clamp(2.25rem, 1.5rem + 3.75vw, 4.5rem);   /* 36px -> 72px */
--text-h2:      clamp(1.5rem,  1.2rem + 1.5vw,  1.875rem);  /* 24px -> 30px */
--text-body:    1rem;                                        /* body stays fixed */
```

* **Never fluid-scale body copy.** Users set their base size for a reason; scaling it with the
  viewport fights them.
* **Always include a `rem` term in the preferred value.** A pure `vw` preferred value breaks zoom
  (WCAG 1.4.4).

### 4.E Hard typographic rules

* **Minimum body size 16px.** On iOS Safari, an input with `font-size` below 16px triggers an
  automatic zoom on focus. Inputs are 16px minimum, always.
* **Minimum any-text size 12px,** and 12px is reserved for genuinely secondary metadata.
* **Sentence case for everything** except small tracked uppercase labels (Section 9.A).
* **Weights: use 3, not 6.** A regular (400), a medium (500) or semibold (600), and one display
  weight is enough. Never synthesize: if the family has no 600, load 600 or use 500, do not let the
  browser fake it.
* **Tabular figures for anything that changes or aligns:** `font-variant-numeric: tabular-nums` on
  tables, counters, timers, prices in a column, dashboard metrics. Proportional figures cause
  visible jitter on live values.
* **`text-wrap: balance` on headings** (short text, browser caps it around 6 lines),
  **`text-wrap: pretty` on body copy** to kill orphans. Both degrade harmlessly where unsupported.
* **Truncation needs a full string somewhere.** If you truncate with `text-overflow: ellipsis` or
  line-clamp, the full value is available on hover (`title`) or on the detail view. Never truncate
  the only copy of an important value.
* **No text in images** except logos. It does not scale, translate, or get read aloud.

### 4.F Font loading

* **Self-host, `woff2`, `font-display: swap`.** No render-blocking third-party font stylesheet in
  production.
* **Preload only the fonts used above the fold,** typically one weight of one family.
* **Match the fallback metrics** to prevent layout shift:

```css
@font-face {
  font-family: "Body Fallback";
  src: local("Arial");
  size-adjust: 107%;      /* tune per family */
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

* **Two families maximum** (one display, one text) plus an optional mono for data. A third family is
  a decision that needs a reason.

---

## 5. COLOR AND CONTRAST

### 5.A Token architecture

Three layers, in this order. Components never reference layer 1.

1. **Primitives** - raw ramps. `--blue-500`, `--neutral-900`. No meaning attached.
2. **Semantic** - meaning attached, theme-swappable. `--surface`, `--surface-raised`, `--border`,
   `--text-primary`, `--text-secondary`, `--text-on-accent`, `--accent`, `--accent-hover`,
   `--focus-ring`, `--danger`, `--warning`, `--success`, `--info`.
3. **Component** - only when a component genuinely diverges. `--button-primary-bg`.

**Minimum viable semantic set** for any project: `surface`, `surface-raised`, `surface-sunken`,
`border`, `border-strong`, `text-primary`, `text-secondary`, `text-disabled`, `accent`,
`text-on-accent`, `focus-ring`, plus the four status colors with a background and a foreground each.

### 5.B Palette discipline

* **One accent.** Two accents means neither is the accent. Status colors (danger/warning/success)
  are not accents; they are semantics and appear only where they mean something.
* **One neutral temperature.** Warm greys and cool greys in the same interface look like two
  stylesheets collided. Pick one and tint the whole ramp.
* **Never pure `#000` or pure `#fff` as a large surface.** Off-black (`#0a0a0b` to `#141416`) and
  off-white (`#fafaf9` to `#fcfcfc`) keep depth and reduce halation.
* **Tint shadows toward the background hue.** A pure-black shadow on a colored surface reads as
  dirt.

### 5.C Contrast requirements (mandatory)

| Element | Minimum | Reference |
| --- | --- | --- |
| Body text (< 24px, or < 18.66px bold) | 4.5:1 | WCAG 1.4.3 AA |
| Large text (>= 24px, or >= 18.66px bold) | 3:1 | WCAG 1.4.3 AA |
| Long-form reading (target) | 7:1 | WCAG 1.4.6 AAA |
| Placeholder text | 4.5:1 (it is text) | WCAG 1.4.3 AA |
| Icons and graphics that carry meaning | 3:1 | WCAG 1.4.11 AA |
| Input borders, checkbox/radio/toggle boundaries | 3:1 | WCAG 1.4.11 AA |
| Focus indicator vs both adjacent colors | 3:1 | WCAG 1.4.11 AA |
| Disabled controls | exempt, but keep >= 3:1 so they remain readable | - |

**Check the real composite.** Contrast is measured against what is actually behind the text: the
gradient's lightest stop, the photo's brightest region, the semi-transparent overlay's resolved
color. Text over imagery needs a scrim, a solid plate, or a gradient overlay that is verified at its
worst point, not its average.

**Verify these four every time, they are the recurring failures:** button label on button fill,
placeholder on input background, secondary text on tinted surface, white text on the accent color.

### 5.D Color never carries meaning alone

WCAG 1.4.1. Every color-coded state also carries a shape, an icon, text, or a pattern:

* Error fields: red border **plus** an icon **plus** a text message.
* Chart series: color **plus** direct labels or distinct dash/marker patterns.
* Status: color dot **plus** the status word.
* Required fields: color **plus** an asterisk or the word "required".
* Links in body copy: color **plus** underline. In dense navigation and in obvious link regions
  (nav bars, card titles, footers) the underline may be dropped, since position and role make the
  link recognizable without it.

### 5.E Elevation and surfaces

Pick **one** elevation language per project:

* **Shadow-based** - 3-4 levels, each with a defined blur/spread/opacity, tinted to the background.
* **Surface-based** - lighter (dark theme) or darker (light theme) background steps, no shadow.
* **Border-based** - 1px hairlines only, zero shadow.

Mixed languages (some cards use shadows, some use borders, some use both) is the most common
"looks off" defect in generated UI. **Shadows imply a single light source: the offset direction is
identical on every element on the page.**

### 5.F Dark mode is a design, not an inversion

* **Never invert.** Compute a dark palette; do not `filter: invert()` and do not flip the neutral
  ramp mechanically.
* **Body text in dark mode is off-white at ~87% opacity equivalent,** not `#fff`. Pure white on dark
  causes halation and looks blurry.
* **Reduce saturation 10-20% in dark mode.** Colors that read as confident on white read as neon on
  near-black.
* **Elevation reverses.** In dark mode, elevated surfaces get *lighter*, they do not get bigger
  shadows. Shadows are nearly invisible on dark surfaces.
* **Re-verify every contrast pair in both modes.** A pair that passes in light frequently fails in
  dark, especially secondary text and disabled states.
* **Both modes are tested before shipping.** Not "it should be fine" - opened, both modes, every
  page.

### 5.G Deriving interaction colors

Do not hand-pick hover and active colors per component. Define the deltas once:

* Hover: lightness -6 to -8% (light theme) or +6 to +8% (dark theme) from the base.
* Active/pressed: lightness -12 to -16% (light) or +12 to +16% (dark).
* Selected: accent at 8-12% alpha as a background tint, full accent for the text or the indicator.
* Disabled: 38-45% opacity of the resolved color, or a dedicated `--text-disabled` token.

---

## 6. COMPONENTS AND INTERACTIVE STATES

### 6.A The state matrix (mandatory)

Every interactive element implements these states. A component that ships with only the default
state is unfinished.

| State | Required for | Notes |
| --- | --- | --- |
| Default | all | |
| Hover | pointer devices | Never the only affordance; touch has no hover |
| Focus-visible | all | Keyboard indicator, see 6.B |
| Active / pressed | all | 100ms max, `scale(0.98)` or `translateY(1px)` |
| Disabled | where applicable | See 6.C |
| Loading | anything async | See 6.E |
| Error | inputs, submissions | See Section 7 |
| Selected / current | tabs, nav, list items, toggles | Must not rely on color alone |
| Empty | any collection | See 6.E |

### 6.B Focus indicator spec

```css
:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}
/* Suppress the mouse-click ring only, never the keyboard ring */
:focus:not(:focus-visible) { outline: none; }
```

* **2px minimum thickness, 2px offset,** contrast >= 3:1 against both the component and the surface
  behind it. On a busy background, a two-tone ring (dark outline plus light `box-shadow` spread)
  guarantees visibility in both themes.
* **The focused element is never obscured** by a sticky header, footer, or drawer (WCAG 2.2 SC
  2.4.11). Sticky headers need `scroll-margin-top` on focusable targets.
* **Focus is never removed without a replacement.** `outline: none` alone is a blocker-level defect.

### 6.C Disabled controls

* **A disabled button with no explanation is a dead end.** State why it is disabled (inline text, or
  a tooltip that is also keyboard reachable), or do not disable it.
* **Prefer `aria-disabled="true"` over the `disabled` attribute** on submit buttons, so the control
  stays focusable and can explain itself. `disabled` removes it from the tab order entirely and
  screen reader users cannot find out why the form will not submit.
* **Never disable a submit button to enforce validation.** Let the user submit, then show the errors
  (Section 7.C).

### 6.D Hit targets

* **24x24 CSS px absolute minimum** (WCAG 2.2 SC 2.5.8 AA). This includes icon buttons, close
  buttons, table row actions, and pagination controls.
* **44x44 on touch surfaces** (Apple HIG 44pt, Material 48dp). Expand the target with padding or a
  pseudo-element, not by scaling the icon.
* **8px minimum gap between adjacent targets.** Adjacent 24px targets touching each other produce
  mis-taps.
* **The whole row/card is the target** in lists, not just the title text.

### 6.E Loading, empty, and error surfaces

**Loading, by expected duration:**

| Duration | Indicator |
| --- | --- |
| < 100ms | Nothing. An indicator that flashes is worse than none. |
| 100ms - 1s | Inline spinner or button loading state. Layout must not shift. |
| 1s - 5s | Skeleton matching the final layout's shape and count. |
| > 5s | Progress indication plus what is happening plus a way to cancel. |

* **Buttons keep their width while loading.** Swap the label for a spinner inside the same box, or
  keep the label and add a spinner. A button that shrinks to spinner-width moves the whole layout.
* **Skeletons match the real content's geometry.** Three skeleton rows where five rows will land is
  a shift waiting to happen.
* **Never a full-page spinner** for a partial update.

**Empty states** carry three things: what this surface is for, why it is empty, and the one action
that fills it. "No data" alone is a defect.

**Error states** carry three things: what failed, why (in user terms), and what to do next, with a
retry affordance where retry is meaningful. Never `alert()`. Never a raw stack trace or HTTP status
as the user-facing message.

### 6.F Component rules that keep being violated

* **Link vs button:** navigates to a URL -> `<a>`. Performs an action -> `<button>`. A `<div onClick>`
  is a defect: no keyboard, no role, no focus. If it must be a div, it needs `role`, `tabindex="0"`,
  and both `keydown` (Enter/Space) and `click` handlers, which is strictly worse than using the
  right element.
* **`type="button"` on every non-submit button inside a form.** The default is `submit` and it will
  submit the form.
* **New tab only for:** external destinations, documents, and cases where losing form state would
  hurt. Always announce it (`aria-label` suffix or an icon with text alternative), always
  `rel="noopener"`.
* **One primary action per view.** Two filled buttons side by side means the hierarchy was not
  decided.
* **Destructive actions:** confirmation for irreversible ones, undo for reversible ones. Prefer undo.
  The confirm dialog's button says the verb ("Delete 4 files"), never "OK".
* **Tooltips are not documentation.** They hold short labels only, they appear on hover *and* focus,
  they stay visible while the pointer travels to them, and they are dismissible with Escape (WCAG
  1.4.13). Essential information never lives only in a tooltip.
* **Modals:** for interruptions that need a decision, not for content that has a page. Escape closes,
  the background is `inert`, focus moves in on open and returns to the trigger on close.

---

## 7. FORMS

Forms are where interfaces lose users. Everything here is measurable.

### 7.A Structure

* **Label above the input.** Left-aligned labels cost horizontal space and break on narrow screens;
  floating labels lose the label at the moment of typing. Above is the default.
* **Placeholder is never the label** and never holds the format hint alone. Placeholders vanish on
  input, fail contrast frequently, and are not read as labels by all assistive tech. Format hints
  are persistent helper text below the label.
* **`<label for>` or wrapping `<label>`.** `aria-label` only where a visible label genuinely cannot
  exist (a search input inside a magnifier button, for example).
* **Group related fields in `<fieldset>` with `<legend>`.** Mandatory for radio groups and checkbox
  groups; without it, the group's question is never announced.
* **Field height 40px default desktop, 44-48px touch. Font size 16px minimum** (Section 4.E).
* **One column.** Multi-column forms increase completion errors. The only reasonable exceptions are
  genuinely paired fields: city/postcode, expiry/CVC, first/last name.
* **Mark the shorter set.** If most fields are required, mark the optional ones. Never leave the
  distinction implicit.

### 7.B Input types and autofill

* **Correct `type` and `inputmode`**: `type="email"`, `type="tel"` with `inputmode="tel"`,
  `type="url"`, `inputmode="numeric"` plus `pattern="[0-9]*"` for numeric codes. This changes the
  mobile keyboard, which is the single cheapest usability win available.
* **`autocomplete` tokens on every field that has one:** `name`, `given-name`, `family-name`,
  `email`, `username`, `current-password`, `new-password`, `one-time-code`, `tel`,
  `street-address`, `address-level2`, `postal-code`, `country`, `cc-name`, `cc-number`, `cc-exp`,
  `cc-csc`. WCAG 1.3.5 requires this; autofill accuracy makes it worth doing regardless.
* **Never block paste.** Not on password, not on OTP, not on card number. Blocking paste breaks
  password managers and fails WCAG 2.2 SC 3.3.8.
* **Do not re-ask for information already provided in the same flow** (WCAG 2.2 SC 3.3.7). Prefill
  or offer the previous value.

### 7.C Validation

* **Timing:** validate a field on `blur` first. After a field has errored once, re-validate on input
  so the error clears as soon as it is fixed. Never show an error while the user is still typing a
  value for the first time.
* **Submit is always allowed.** On submit with errors: focus moves to the first invalid field (or to
  an error summary for forms over ~8 fields), and every invalid field is marked.
* **Error message formula:** what happened, then how to fix it, in the user's terms.
  * Bad: "Invalid input." / "Error 422." / "Oops! Something went wrong."
  * Good: "Enter an email address in the format name@example.com." / "This card expired in 2024. Use
    a different card."
* **Error placement:** directly below the field, wired with `aria-describedby`, plus
  `aria-invalid="true"` on the control. An icon accompanies the color (Section 5.D).
* **Error summary** for long forms: a list at the top of the form, each item a link to its field,
  focus moved to the summary on failed submit, and the container is a live region so it is
  announced.
* **Preserve everything on failure.** A failed submit that clears the form is a data-loss defect.
* **Multi-step forms:** show progress and total steps, allow back navigation without losing data,
  save state per step, and never validate step 2 fields while the user is on step 1.

### 7.D Success

Confirm explicitly: what was saved, what happens next, and a route onward. A form that clears itself
with no message leaves the user unsure whether it worked.

---

## 8. NAVIGATION AND INFORMATION ARCHITECTURE

* **Current location is always indicated.** Active nav item styled distinctly plus
  `aria-current="page"`. Not color alone.
* **Top-level navigation: 7 items maximum,** one line at desktop. If the labels do not fit at
  1024px, the IA is too wide, not the font too large.
* **Skip link** as the first focusable element, visible on focus, targeting `<main>`. One line of
  code, required for keyboard users.
* **Breadcrumbs** at depth 3 or greater, in `<nav aria-label="Breadcrumb">`, current page not a link.
* **Every page has a way back.** Detail views, modals-as-pages, and success screens all need an exit
  that is not the browser back button.
* **Custom 404 and 500 pages** with navigation, a search entry point, and the site's real header and
  footer. A default server error page on a designed site is an unfinished edge.
* **Mobile navigation:** the trigger says what it does (`aria-label="Menu"`, `aria-expanded`), Escape
  closes it, focus is trapped while open and returns to the trigger on close, and the page behind
  does not scroll.
* **Search, where the content volume justifies it,** with visible results-count feedback and a
  designed no-results state that suggests next steps.
* **URL structure is stable.** Changing slugs in a redesign without redirects is an SEO defect, not
  a design decision.
* **Consistent help placement** across pages (WCAG 2.2 SC 3.2.6): contact/help/chat in the same
  position on every page that offers it.

---

## 9. CONTENT AND MICROCOPY

### 9.A Case and voice

* **Sentence case** for headings, buttons, labels, and menu items. Title Case On Every Header is a
  tell, and ALL CAPS is reserved for small tracked labels.
* **Active voice, second person.** "We could not save your changes", not "Changes could not be
  saved".
* **Say the specific thing.** "Delete 4 files" beats "Confirm". "Invite sent to dana@example.com"
  beats "Success".
* **One register per surface.** Do not mix terse technical strings, marketing punch, and chatty
  helper text in the same view.

### 9.B Action labels

* **Verb plus object, 1-3 words,** and never wrapping at desktop. "Save changes", "Create project",
  "Send invite". Not "Click here", not "Submit", not a five-word sentence.
* **One label per intent across the whole product.** "Get in touch" in the nav and "Let's talk" in
  the footer for the same action is two names for one thing.
* **The label states the outcome, not the mechanism.** "Export CSV", not "Run export job".

### 9.C System messages

* **No exclamation marks.** Confidence, not enthusiasm.
* **No "Oops", no "Uh oh", no apology padding.** "Connection failed. Check your network and try
  again." is the whole message.
* **Never surface a raw status code, exception, or stack trace** as the user-facing text. Log it,
  and offer a reference ID if support needs it.
* **Success confirms what changed,** not that something happened: "Project archived. It stays in
  Archived for 30 days."

### 9.D Numbers, dates, and currency

* **Numbers:** locale-aware formatting (`Intl.NumberFormat`), thousands separators, consistent
  decimal places within a column, units labeled once in the column header rather than on every cell.
* **Dates:** absolute dates for anything historical or legal, relative ("3 hours ago") only for
  recent activity, and always with the absolute value in a `title` or tooltip. Never `MM/DD` without
  a year in an international context.
* **Currency:** symbol, code where ambiguity exists (`$` vs `US$`), consistent decimals, right
  aligned in tables.
* **Large and zero values are designed, not accidental.** Decide what 0, a negative value, and a
  seven-digit value look like before the layout depends on three digits.

### 9.E Alt text decision tree

1. **Decorative** (adds nothing the surrounding text does not say) -> `alt=""`. Never omit the
   attribute entirely.
2. **Informative** -> describe what matters in context, not the whole picture. "Bar chart: revenue
   grew 40% from Q1 to Q4" beats "a chart".
3. **Functional** (image inside a link or button) -> describe the *destination or action*, not the
   image. A logo linking home is `alt="Home"` or `alt="Acme, home"`, not `alt="logo"`.
4. **Complex** (charts, diagrams, maps) -> short `alt` plus a longer description in adjacent text or
   a linked detail.
5. **Text in an image** -> the alt contains the exact text.

Never: `alt="image"`, `alt="photo"`, the filename, or a keyword list.

### 9.F Placeholder content

If real content is not available, the placeholder still has to be plausible: realistic names and
locales, irregular numbers (`47.2%`, not `50%`), varied dates, distinct avatars, believable brand
names. Lorem ipsum in a design review hides every text-length problem the layout has.

---

## 10. DATA DISPLAY

### 10.A Tables

* **Alignment:** text left, numbers right, dates left (or right when compared), status/badges left,
  actions right. **Headers align with their column's data.**
* **`tabular-nums` on every numeric column.** Non-negotiable for comparison.
* **Semantics:** real `<table>`, `<thead>`, `<th scope="col">`, `<caption>` or an
  `aria-labelledby` heading. A grid of divs is not a table to a screen reader.
* **Row height:** 32-36px compact, 40-48px default, 52-64px comfortable. Pick one per table and
  offer density switching only where users work in the table daily.
* **Separation:** hairline row borders **or** zebra striping, never both.
* **Sticky header** for any table taller than the viewport. Sticky first column only when the row
  identifier is genuinely needed while scanning right.
* **Sorting:** clickable header with a visible direction indicator plus `aria-sort`. The default
  sort is stated, not guessed.
* **Narrow viewports:** either a horizontally scrollable container with a visible edge affordance
  (shadow or fade, plus `tabindex="0"` and an accessible name so keyboard users can scroll it), or a
  card-per-row layout. Never a table that silently clips.
* **Column count:** more than 7-8 visible columns on desktop means the table needs column controls
  or a detail view, not a smaller font.
* **Every table state:** loading (skeleton rows), empty (with the action that populates it), error,
  and filtered-to-empty (which is a different message from empty: offer to clear filters).

### 10.B Lists and collections

* **Over 5 items, reconsider the component.** A plain `<ul>` with a hairline under every row is the
  laziest available layout. Alternatives: grouped chunks with sparse dividers, a card grid,
  tabs/accordion for categorizable items, scroll-snap pills, or a table if the items have shared
  attributes.
* **Pagination vs infinite scroll:** pagination when users need position, totals, deep links, or a
  reachable footer. Infinite scroll only for exploratory feeds, and then with a "load more" fallback
  and a URL that survives a refresh.
* **Show totals and the current range** ("21-40 of 312"). "Page 2" alone tells the user nothing.

### 10.C Charts

* **Direct-label the series** where space allows; a legend is a lookup the reader has to perform.
* **Never encode by color alone** (Section 5.D): add markers, dash patterns, or labels.
* **Axes:** label both, include units, and start bar-chart value axes at zero. Truncated bar axes
  misrepresent magnitude.
* **Maximum 5-6 series** in one chart. Beyond that, small multiples.
* **Every chart has a text alternative** (Section 9.E, case 4) and a table view or data export where
  the data matters.
* **Loading state is a skeleton with the final chart's dimensions,** so the page does not jump.

---

## 11. RESPONSIVE AND VIEWPORT

### 11.A Test matrix

**Test at 320px, 768px, 1024px, 1440px, and 1920px.** These five catch nearly everything. Add a
landscape-phone check (roughly 740x360) for any full-height layout.

### 11.B Viewport units and safe areas

* **`min-height: 100dvh`, never `100vh`,** for full-height sections. `vh` ignores the mobile browser
  chrome and produces the classic iOS Safari jump.
* **Safe areas:** `padding-bottom: env(safe-area-inset-bottom)` on fixed bottom bars, and the
  equivalent left/right insets for notched devices in landscape.
* **Fixed and sticky elements are budgeted.** A sticky header plus a sticky bottom bar plus a cookie
  banner can eat half of a 667px-tall phone viewport. Total fixed chrome stays under 25% of the
  short-viewport height.

### 11.C Layout behavior

* **Content reflows, it does not shrink.** Scaling a desktop layout down with `transform: scale()`
  or a fixed-width container plus zoom-out is not responsive design.
* **Column counts halve** (Section 2.C), and every multi-column block declares its single-column
  fallback in the same file.
* **Horizontal scroll is opt-in and contained.** Only carousels, code blocks, and wide tables scroll
  sideways, inside their own container, with a visible edge affordance.

### 11.D Reflow, zoom, and text spacing (mandatory)

* **Reflow (WCAG 1.4.10):** at 320 CSS px width, no horizontal page scrolling and no clipped
  content. Exceptions are limited to content that genuinely requires two dimensions (maps, complex
  tables, code blocks) and those get their own scroll container.
* **Zoom (WCAG 1.4.4):** the page is usable at 200% zoom. This is not the same test as 320px; run
  both, because fixed-height containers pass one and fail the other.
* **Text spacing (WCAG 1.4.12):** nothing breaks or clips when a user forces `line-height: 1.5`,
  paragraph spacing `2em`, letter-spacing `0.12em`, word-spacing `0.16em`. Fixed-height text
  containers fail this immediately; use `min-height`.
* **Never disable zoom.** `user-scalable=no` and `maximum-scale=1` in the viewport meta are
  accessibility failures.
* **Orientation is never locked** (WCAG 1.3.4).

### 11.E Pointer and input modality

* **Do not detect "mobile" by width.** Use `@media (pointer: coarse)` and `@media (hover: hover)`.
  A touchscreen laptop is wide and coarse; a phone in a desktop-width iframe is narrow and fine.
* **Hover-only affordances get a persistent equivalent on touch.** Row actions that appear on hover
  are invisible on a phone.
* **Targets go to 44px on coarse pointers** (Section 6.D).

### 11.F Container queries

Components that appear at more than one column width size themselves off their container, not the
viewport:

```css
.card-host { container-type: inline-size; }
@container (min-width: 28rem) {
  .card { grid-template-columns: 8rem 1fr; }
}
```

A component that keys off the viewport will be wrong the first time it is reused in a sidebar.

### 11.G Responsive images

* `srcset` plus `sizes` on anything that changes rendered width across breakpoints.
* `width` and `height` attributes, or `aspect-ratio`, always set (Section 14.C).
* AVIF or WebP with a fallback; `object-fit` and an explicit `object-position` for art-directed
  crops, or `<picture>` when the crop itself changes.
* `loading="lazy"` below the fold, never on the LCP image (Section 14.B).

---

## 12. MOTION

### 12.A Duration

| Change | Duration |
| --- | --- |
| Micro state (hover, focus, color, small opacity) | 100-150ms |
| Small element enter/exit (tooltip, dropdown, checkbox) | 150-200ms |
| Medium (modal, drawer, accordion, card expand) | 200-300ms |
| Large / full-screen transition | 300-450ms |
| Anything blocking input | never exceeds 500ms |

**Exits run faster than entrances** (roughly 0.7-0.8x). Leaving should feel immediate, arriving
should feel considered.

### 12.B Easing

| Motion | Curve |
| --- | --- |
| Entering the screen | decelerate: `cubic-bezier(0, 0, 0.2, 1)` |
| Leaving the screen | accelerate: `cubic-bezier(0.4, 0, 1, 1)` |
| Moving within the screen (both ends visible) | standard: `cubic-bezier(0.4, 0, 0.2, 1)` |
| Expressive / premium reveals | `cubic-bezier(0.16, 1, 0.3, 1)` |
| Physical: drag, sheets, gesture-driven | spring (stiffness 200-400, damping 25-35) |
| Scroll-scrubbed and pure crossfades | `linear` is correct here, and only here |

`linear` on a transform is the single most recognizable "unfinished" motion tell.

### 12.C What may be animated

* **`transform` and `opacity` only.** Animating `width`, `height`, `top`, `left`, `margin`, or
  `padding` triggers layout on every frame.
* Use `clip-path`, `filter`, and `background-position` sparingly; they are compositor-friendly but
  can still be expensive at large sizes.
* `will-change` on actively animating elements only, removed when the animation finishes. Permanent
  `will-change` costs memory on every element that carries it.

### 12.D What motion is for

Every animation answers one of: **hierarchy** (directing attention), **continuity** (showing where
something came from or went), **feedback** (acknowledging an action), or **state** (showing something
changed). If none of the four applies, delete the animation.

* **Maximum two concurrent animation stories** in one viewport. More than that and none of them
  reads.
* **No infinite loops on informational content.** Reserve looping motion for genuine live status.
* **Anything that animates automatically for more than 5 seconds needs a pause control**
  (WCAG 2.2.2). Carousels included.
* **Nothing flashes more than 3 times per second** (WCAG 2.3.1).
* **Animations are interruptible.** A user action mid-animation takes effect immediately; it does
  not queue behind the animation.

### 12.E Reduced motion (mandatory)

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

That blanket rule is the floor, not the finish. Better: keep opacity crossfades (which rarely
trigger vestibular symptoms) and remove the movement, parallax, scale, and auto-play. In JS, read
the same preference and branch:

```js
const reduce = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
```

Scroll hijacking, parallax, and physics all collapse to static under reduced motion. There is no
exception for "but it is the main idea of the page".

---

## 13. ACCESSIBILITY BASELINE (WCAG 2.2 AA)

### 13.A Semantics first

* **Use the element that already does the job.** `<button>`, `<a href>`, `<input>`, `<select>`,
  `<dialog>`, `<details>`. The first rule of ARIA is not to use ARIA when native HTML works.
* **Landmarks:** one `<header>`, one `<nav>` (more get distinct `aria-label`s), one `<main>`, one
  `<footer>`. Every piece of content sits inside a landmark.
* **One `<h1>` per page. Heading levels never skip** (h2 -> h4 is a defect). Heading level expresses
  structure, never size; size comes from a class.
* **`lang` on `<html>`,** and on any inline passage in another language.
* **A unique, descriptive `<title>` per page,** most specific part first.
* **Lists are lists**, `<ul>`/`<ol>`/`<dl>`, so counts are announced.

### 13.B ARIA rules that matter

* **No `role` that contradicts the element.** `<button role="link">` confuses everything.
* **`aria-label` overrides visible text for screen readers.** If they disagree, voice-control users
  cannot activate the control by its visible name (WCAG 2.5.3). The accessible name contains the
  visible label.
* **Live regions:** `aria-live="polite"` for status updates and async results, `role="alert"` for
  errors that need immediate attention. The container exists in the DOM *before* the message is
  inserted, otherwise nothing is announced.
* **`aria-expanded`, `aria-selected`, `aria-current`, `aria-controls`** on the controls that own
  those states, kept in sync with the visuals.
* **`aria-hidden="true"` never on anything focusable** and never on content that has no visible
  equivalent.

### 13.C Keyboard

* **Tab order follows visual order.** A positive `tabindex` value is almost always a bug; use DOM
  order.
* **Escape closes** the top-most dismissible layer (modal, popover, menu, drawer).
* **Composite widgets use arrow keys** (tabs, menus, radio groups, listboxes, toolbars): one tab
  stop for the widget, arrows to move within it, Home/End to jump.
* **Focus moves into a dialog on open and returns to the trigger on close.** Focus never lands on
  `<body>` after an interaction; the user loses their place entirely.
* **Background is `inert`** while a modal is open, so nothing behind it is focusable.
* **No keyboard traps** except an intentional modal trap that Escape releases.
* **Dragging has a non-drag alternative** (WCAG 2.2 SC 2.5.7): reorder buttons, a move-to menu, or
  cut/paste actions alongside drag-and-drop.

### 13.D WCAG 2.2 additions, in one place

| SC | Level | Requirement |
| --- | --- | --- |
| 2.4.11 Focus Not Obscured (Minimum) | AA | Sticky UI never fully hides the focused element |
| 2.5.7 Dragging Movements | AA | Every drag action has a single-pointer alternative |
| 2.5.8 Target Size (Minimum) | AA | 24x24 CSS px, or adequate spacing |
| 3.2.6 Consistent Help | A | Help mechanisms in the same relative order on every page |
| 3.3.7 Redundant Entry | A | Do not re-ask for information already given in the process |
| 3.3.8 Accessible Authentication (Minimum) | AA | No cognitive function test without an alternative; allow paste and password managers |

### 13.E How to actually test (15 minutes, every time)

1. **Unplug the mouse.** Tab through the whole page. Can you reach and operate everything? Can you
   see where you are at every step?
2. **Resize to 320px.** Any horizontal scrollbar on the page itself? Anything clipped?
3. **Zoom to 200%.** Still usable?
4. **Toggle reduced motion** at the OS level. Does anything still fly around?
5. **Toggle dark mode.** Re-check the four contrast pairs from Section 5.C.
6. **Run an automated pass** (axe DevTools, Lighthouse accessibility). It catches roughly a third of
   issues; steps 1-5 catch most of the rest.
7. **Read the page with a screen reader's landmark and heading list** (VoiceOver rotor, NVDA
   elements list). Does the outline make sense with no visuals?

---

## 14. PERFORMANCE BUDGETS

### 14.A Core Web Vitals targets (75th percentile, mobile)

| Metric | Good | Needs work | Poor |
| --- | --- | --- | --- |
| LCP (Largest Contentful Paint) | <= 2.5s | 2.5-4.0s | > 4.0s |
| INP (Interaction to Next Paint) | <= 200ms | 200-500ms | > 500ms |
| CLS (Cumulative Layout Shift) | <= 0.1 | 0.1-0.25 | > 0.25 |

### 14.B LCP

* Identify the LCP element (usually the hero image or the headline). Preload it, set
  `fetchpriority="high"`, and **never** put `loading="lazy"` on it.
* No client-side rendering for above-the-fold content when server rendering is available.
* Fonts used above the fold are preloaded; everything else uses `font-display: swap`.
* Third-party scripts are deferred or lazy-mounted. An analytics tag is never in the critical path.

### 14.C CLS

* `width`/`height` attributes or `aspect-ratio` on every image, video, iframe, and embed.
* Reserved space for ads, banners, cookie notices, and anything injected after load.
* Fallback font metrics matched (Section 4.F).
* Never insert content above existing content after load, except in response to a user action.
* Skeletons match the real geometry (Section 6.E).

### 14.D INP

* Break work over 50ms into chunks (`scheduler.yield()`, `requestIdleCallback`, or a worker).
* Never drive continuous values (scroll progress, pointer position) through component state; use
  motion values, CSS variables, or `transform` updates outside the render cycle.
* Debounce expensive input handlers; throttle to a frame for anything visual.
* Virtualize lists beyond ~100 rows.

### 14.E Weight budgets (initial load, compressed)

| Asset | Budget |
| --- | --- |
| HTML | <= 100 KB |
| CSS | <= 100 KB |
| JS | <= 300 KB (target 170 KB on mobile) |
| Fonts (total) | <= 200 KB, 2 families max |
| LCP image | <= 200 KB |
| Total initial | <= 1 MB |

Adjust these per project, but adjust them **deliberately and once**, and state the new numbers. A
budget nobody wrote down is not a budget.

### 14.F Everything else

* Serve AVIF or WebP with a fallback; size images to their largest rendered dimension times the
  device pixel ratio, not to the original upload.
* Lazy-load below-the-fold images and iframes, and heavy components (maps, editors, charts,
  video players).
* Audit third-party scripts by weight and by main-thread time, not by count.
* Run Lighthouse on a throttled mobile profile before declaring the work done. Desktop numbers on
  localhost prove nothing.

---

## 15. AUDIT MODE: REVIEW PROTOCOL

When reviewing existing UI, produce a report. Do not rewrite first and explain later.

### 15.A Severity levels

| Level | Definition |
| --- | --- |
| **BLOCKER** | Fails Section 1. Accessibility failure, unreadable content, broken at a supported viewport, or a data-loss path. Ship is blocked. |
| **MAJOR** | Violates a numbered rule in a way users will hit: a missing state, a layout that breaks at one breakpoint, borderline contrast, a form that loses input. |
| **MINOR** | Internal inconsistency: off-scale spacing, mixed radii, a stray font size, inconsistent capitalization. |
| **POLISH** | Optical refinement. Real, but nothing is broken. |

### 15.B Finding format

```
[BLOCKER] Card links have no focus indicator
  Where: src/components/ProjectCard.tsx:42
  Rule:  §6.B Focus indicator spec
  Why:   `outline: none` with no replacement. Keyboard users cannot see their position.
  Fix:   Add :focus-visible { outline: 2px solid var(--focus-ring); outline-offset: 2px }
```

Every finding names a location, cites the rule, states the user-visible consequence, and gives the
fix. A finding without a location is not actionable; a finding without a consequence is an opinion.

### 15.C Review order

Audit in this sequence so that structural problems surface before cosmetic ones:

1. Section 1 non-negotiables (fastest to check, highest severity).
2. Structure: semantics, landmarks, heading order, keyboard path.
3. Responsive: 320px, 768px, 1440px, 200% zoom.
4. States: every interactive element against the Section 6.A matrix.
5. System consistency: spacing scale, type scale, color tokens, radius, elevation.
6. Content: labels, errors, empty states, alt text, microcopy.
7. Performance: CWV, budgets, image and font handling.

### 15.D Fix order

Fix in the order of impact per unit of risk:

1. BLOCKERs, in the order found.
2. Missing states (loading, empty, error) - these are absent features, not polish.
3. System normalization (put spacing and type back on the scale, unify tokens) - one pass fixes
   dozens of MINORs at once.
4. Responsive breakage.
5. Performance.
6. POLISH, last, and only if nothing above is open.

Report what you changed and what you deliberately left. A silent partial fix is worse than a listed
one.

---

## 16. PRE-SHIP CHECKLIST

Run every box. A box that cannot be honestly ticked means the work is not done.

**Non-negotiables**
- [ ] All text meets 4.5:1 (or 3:1 for large text), verified against the real composite background
- [ ] Interactive boundaries, meaningful icons, and focus rings meet 3:1
- [ ] Every focusable element has a visible `:focus-visible` indicator, 2px min, 2px offset
- [ ] Full keyboard pass completed: everything reachable, logical order, no traps, Escape closes layers
- [ ] All targets >= 24x24 CSS px (44x44 on touch), >= 8px apart
- [ ] No horizontal page scroll at 320px; usable at 200% zoom
- [ ] Every form control has a programmatic label; no placeholder-as-label
- [ ] Every image has correct `alt` (descriptive, or `alt=""` for decorative)
- [ ] `prefers-reduced-motion` honored, verified by toggling it
- [ ] Loading, empty, and error states exist for every async or collection surface

**System**
- [ ] All spacing values are on the 4px scale (documented optical exceptions aside)
- [ ] <= 6 type sizes in active use; line-height and tracking follow the inverse rules
- [ ] Body text 16px minimum; inputs 16px minimum
- [ ] Measure within range for each content type (60-75ch body, 45-65ch UI, 20-30ch display)
- [ ] One accent color, one neutral temperature, one elevation language, one radius system
- [ ] Semantic tokens used in components; no raw hex values outside the primitive layer
- [ ] Dark mode designed (not inverted) and opened in both modes on every page

**Components and content**
- [ ] Every interactive element covers the Section 6.A state matrix
- [ ] Links navigate, buttons act; no `<div onClick>`
- [ ] One primary action per view; destructive actions confirmed or undoable
- [ ] Forms: label above, correct `type`/`inputmode`/`autocomplete`, validation on blur, submit never disabled, input preserved on failure
- [ ] Errors say what happened and how to fix it, wired with `aria-describedby` and `aria-invalid`
- [ ] Current page indicated with `aria-current`; skip link present; 404 designed
- [ ] Tables: correct alignment, `tabular-nums`, real table semantics, sticky header where needed, narrow-viewport strategy chosen
- [ ] Nothing encodes meaning by color alone
- [ ] Sentence case, active voice, no exclamation marks in system messages, one label per intent

**Motion and performance**
- [ ] Only `transform` and `opacity` animated; durations and easing from the Section 12 tables
- [ ] Every animation justifies itself in one sentence; max two concurrent stories per viewport
- [ ] Anything auto-playing over 5s has a pause control
- [ ] LCP element preloaded and not lazy-loaded; CWV plausibly within targets
- [ ] `width`/`height` or `aspect-ratio` on every image, video, and embed
- [ ] Weight budgets met, or the new budget stated explicitly
- [ ] Lighthouse run on a throttled mobile profile

---

## 17. OUT OF SCOPE

This skill deliberately does not cover:

* **Visual direction.** Which palette, which typeface, which layout personality. Use taste-skill,
  minimalist-skill, soft-skill, or brutalist-skill.
* **Content strategy and IA discovery.** It checks that navigation is usable, not that the site
  structure is the right one.
* **Native mobile.** Apple HIG and Material Design own those platforms.
* **Email HTML.** A different rendering universe with its own constraints.
* **Backend, data modeling, or state architecture** beyond what visibly affects INP and CLS.
* **Legal compliance certification.** WCAG 2.2 AA conformance here is an engineering standard, not a
  legal audit. Where formal conformance is contractually required, an expert review is still needed.
