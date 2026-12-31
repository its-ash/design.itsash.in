# THEME: Corporate Radial Process
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Corporate flat vector with clean matte finish; structured, organizational; signature semi-circular 3-segment radial timeline arc (`.process-arc`)
- brand: realistic corporate process/workflow-orchestration SaaS; all user-facing copy in English

## TOKENS
- light: `--primary:#008B8B` (icons, graphics, large display >=18.66px bold); `--primary-strong:#007575` (~5.5:1 for normal white text on filled buttons, badges, bands); `--secondary; --bg-primary:#fefefe` (never pure `#FFFFFF`); `--bg-secondary; --text-primary:#333333; --text-secondary; --text-success; --text-error; --border-default; --border-error; --border-success; --segment-1:#008B8B; --segment-2:#20B2AA; --segment-3:#48D1CC; --segment-1-deep:#005f5f; --segment-2-deep:#0a6e68; --segment-3-deep:#157a74` (darkened circular badge tones for >=3:1 white glyph contrast inside segments)
- dark: mandatory via `.dark` + `@media (prefers-color-scheme: dark)` (despite source light-only mark); `--bg-primary:#0e1a1a; --bg-secondary:#142525; --text-primary:#eaf4f4; --text-secondary:#9fbcbc; --border-default:#23403f; --primary:#2fc0b4` (>=4.5:1 text/links); segment colors remain unchanged
- shape: `--radius-sm; --radius-md; --radius-lg`; subtle low-opacity matte `--shadow-sm` / `--shadow-md` (no glows); `--spacing-gap; --z-dropdown; --z-modal; --z-toast`
- motion: `--transition-fast; --transition-normal; --ease-standard`; arc entrance animation (fade/draw-in) disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Font `Open Sans` (400, 600, 700) bound to `--font-base`
- scale: fluid `clamp()` sizing with standard readable hierarchy
- icons: Google Material Symbols exclusively (`menu`, `star`, `check`, `check_circle`, `error`, `expand_more`); white glyphs on deep-segment circular badges inside arc segments; teal glyphs on light surfaces

## COMPONENT OVERRIDES
- btn: `.btn--primary` (filled `--primary-strong`), `.btn--secondary` (outlined accent), `.btn--ghost`, `.btn-danger` (distinct in both themes)
- card: `--bg-secondary`, `--border-default`, `--radius-md`, matte `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`
- other: signature `.process-arc` (CSS-only top-half semi-circle: `border-radius:50%`, `conic-gradient` of 3 equal 60deg segments `--segment-1` -> `--segment-2` -> `--segment-3` with hairline `--bg-primary` gaps, inner overlay circle or CSS `mask`, top-half `clip-path` or half-height overflow wrapper; flat matte, no inter-segment gradients/gloss/SVG); segment midpoint badges (~30deg, 90deg, 150deg) via CSS transforms holding deep-tone circular badge + white Material Symbol + step number; inner center label/symbol; linear `<ol>` DOM semantics underneath; converts <640px to vertical 3-step timeline using segment-colored badges

## SECTIONS
- header: sticky; wordmark logo, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA; mobile `menu` button + dropdown (`--z-dropdown`)
- hero: 2-col flex desktop, stacked mobile; eyebrow badge, H1, subheadline, primary CTA + secondary link, decorative CSS-only `.process-arc` motif (`aria-hidden="true"`)
- features: 3 cards (Material Symbol in teal-tinted circle, title, description)
- how_it_works: signature 3-step `.process-arc` semi-circular radial timeline (vertical 3-step timeline <640px)
- testimonials: 3 cards (quote, initials avatar on segment-colored circle, name, role, Material `star` rating)
- pricing: 3 tiers; middle tier highlighted ("Most Popular" badge, accent border, elevation); `check` feature list + CTA button
- faq: 5-6 accordion items (`<button>` + `role="region"`, `expand_more` 180deg, CSS `grid-template-rows`/`max-height`)
- cta: full-width solid accent band (`--primary-strong`) with large white headline and white button carrying dark teal label
- footer: brand block, secondary link columns, Material social icons, newsletter `.input-group` signup form, copyright line

## DO / DONT
- do: keep `.process-arc` HTML as a linear `<ol>` so DOM/focus order stays intact; express Tailwind utilities via BEM `@apply` classes if used
- dont: place white glyphs directly on `#20B2AA` or `#48D1CC` without deep-tone badges; use `#008B8B` behind normal-size white text; use `#FFFFFF` bg, glows, inter-segment gradients, or inline SVGs
