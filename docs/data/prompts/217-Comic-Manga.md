# THEME: Comic / Manga
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 20th-century to present comic book & manga aesthetic; bold ink outlines, cel shading, speech bubbles, action lines, SFX lettering, halftone/screentone shading, dynamic paneling, hard-offset shadows (zero blur); comic marketing sites & webtoon UIs.
- brand: Invent an original webtoon/comic reading or creation platform; all English marketing copy, real feature/plan/FAQ/testimonial content, zero lorem ipsum.

## TOKENS
- light: `--primary: #e8272c` (comic red); `--secondary: #1c4fd6` (comic blue); `--accent: #ffd400` (SFX yellow); `--bg-primary: #fef9e7` (aged comic paper, never `#ffffff`, near-white `#fefefe` if needed); `--bg-secondary: #ffffff` (panel surface); `--bg-strong: #fff6cc`; `--text-primary: #101010` (ink); `--text-secondary: #43423f`; `--border-default: #101010`; `--halftone: rgba(16,16,16,0.14)`; add `--text-success`, `--text-error`, `--border-success`, `--border-error` (distinguishable from `--primary` red).
- dark: Mandatory despite source omission; `--bg-primary: #141414`; `--bg-secondary: #1f1f1f`; `--bg-strong: #2a2118`; `--text-primary: #fef9e7`; `--text-secondary: #b8b5ad`; `--halftone: rgba(254,249,231,0.10)`; ink inversion flips `--border-default` and hard-shadow color to light ink (`#fef9e7`); keep `--primary` & `--accent` vivid (adjust lightness only if needed for AA); semantic error/success distinct from `--primary` red.
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 14px`; `--radius-pill: 999px`; `--shadow-sm: 3px 3px 0 var(--border-default)`; `--shadow-md: 5px 5px 0 var(--border-default)`; `--shadow-lg: 8px 8px 0 var(--border-default)` (zero blur ever); `--ink-outline: 3px solid var(--border-default)`; `--halftone-bg: radial-gradient(var(--halftone) 1.2px, transparent 1.2px)`; `--halftone-size: 7px 7px`; `--spacing-gap`, `--space-1`..`--space-24`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Bangers` (display headlines, SFX), `Anton` (condensed subheadings, prices), `Comic Neue` (body copy, replaces source `'Segoe UI'`), `Comic Mono` (labels/mono, `ui-monospace` fallback); `--font-display: 'Bangers', 'Anton', Impact, sans-serif`; `--font-sans: 'Anton', 'Bangers', 'Arial Black', system-ui, sans-serif`; `--font-mono: 'Comic Mono', ui-monospace, monospace`.
- scale: `--text-xs` through `--text-5xl`; `clamp()` for fluid display sizes up to `--text-5xl`.
- icons: Material Symbols Rounded or Filled only; SFX lettering ("POW!", "ZAP!", "KA-BOOM!") in `--font-display` with `-webkit-text-stroke` and/or layered `text-shadow`, rotated, `aria-hidden="true"`.

## COMPONENT OVERRIDES
- btn: `--ink-outline`, `--radius-md`, `--shadow-sm`, Bangers or bold sans label; hover `translate(-2px, -2px)` + `--shadow-md`; focus `:focus-visible` 3px `--secondary` outline with 3px offset; active `translate(0, 0)` + `1px 1px 0 var(--border-default)` shadow; `.btn--primary` (red bg, white text), `.btn--accent` (yellow bg, ink text), `.btn--danger` (distinct from `--primary` in both themes).
- card: `--bg-secondary` with `--halftone-bg` (`--halftone-size`), `--ink-outline`, `--radius-lg`, `--shadow-lg`, `padding: var(--space-6)`; hover `translateY(-2px)` + shadow shift; skeleton uses pulsing halftone shimmer; desktop dynamic paneling via alternating `rotate(-1deg)`/`rotate(1deg)` and offset placement, upright stack on mobile.
- other: Tailwind `@layer`/`@apply` or BEM classes `.nav`, `.badge`, `.speech-bubble` (CSS `::after` tail), `.sfx`, `.accordion`, `.panel`, `.input`, `.input-group`; `.input` uses `--ink-outline`, `--radius-sm`, `--bg-secondary`, focused gets blue (`--secondary`) border + `--shadow-sm`; FAQ Material chevron rotates 180deg; CSS-only ray action lines via `repeating-conic-gradient`/`repeating-linear-gradient` (`aria-hidden`).

## SECTIONS
- header: Sticky `.nav`, surface bg, `--ink-outline`, `--shadow-md`; Bangers wordmark logo, anchor links, Material icon theme toggle, primary CTA; wraps or collapses behind accessible mobile toggle.
- hero: Full-bleed panel with halftone paper texture + `aria-hidden` CSS ray action-lines layer; `.badge` pill ("NEW ISSUE OUT NOW" style); giant `clamp()` Bangers `h1` up to `--text-5xl` with ink stroke/shadow; Comic Neue subheadline; `.speech-bubble` tagline with CSS tail; rotated `.sfx` ("KA-POW!"); two CTAs (`.btn--primary` + secondary `.btn`); stacks vertically on mobile.
- features: Heading with SFX accent; 3 `.card` panels with Material icon inside ink-outlined circle, Anton title, Comic Neue body, alternating +-1deg rotation on desktop.
- how_it_works: 3 numbered panels with oversized Bangers numerals ("01 / 02 / 03"), Material icon, title, short copy; CSS pseudo-element dashed connector line on desktop; vertical stack on mobile.
- testimonials: 3 `.speech-bubble` cards (CSS tails, ink outlines, halftone) with quote, Material icon star rating + visible text, author name/role, initials avatar in ink-outlined circle.
- pricing: 3 `.card` tiers; middle tier featured (`--accent` bg or accent border, `.badge` "MOST POPULAR", slight scale/elevation on desktop); Bangers plan name, Anton price, Material check feature list, CTA (featured uses `.btn--primary`).
- faq: 5-6 ink-outlined accessible accordion items (`<button aria-expanded>` + `role="region"`), rotating Material chevron.
- cta: Large ink-outlined panel on `--accent` or `--primary` with action lines; Bangers headline; email `.input-group` with loading -> "You're on the list!" success announced via `aria-live`.
- footer: Strong ink-outlined panel; 4 link columns (Product, Company, Support, Legal) to page anchors; Material Symbol social icons with `aria-label`; copyright; "Back to top" link.

## DO / DONT
- do: Author speech-bubble tails (`::after`), action lines (ray gradients), and SFX lettering purely in CSS; invert `--border-default` and hard shadows to `#fef9e7` in dark mode; keep error/success hues distinguishable from `--primary` red; flatten rotated panels on mobile.
- dont: Never add blur to shadows; never use pure `#ffffff` for `--bg-primary`; never use `'Segoe UI'`; never use images/SVGs for SFX, speech tails, or UI icons; never let decorative layers reduce text legibility.
