# THEME: CARTESIAN
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm-minimal, classical, literary, restrained, confident; zero saturated color; hierarchy solely via tonal contrast, Playfair Display vs. Inter scale, hairline rules, generous whitespace
- brand: "Cartesian", a quiet minimalist tool for structured writing and clear thinking; restrained literary English copy, short declarative sentences, no exclamation marks, no hype, no lorem ipsum

## TOKENS
- light: default (`color-scheme: light`); `--primary: #8A8178` (muted taupe, accents/icons/display numerals/focus rings only, never body-size text); `--secondary: #B8B0A4` (hairline); `--bg-primary: #EDE8E0` (warm bone, never `#FFFFFF`; near-white fallback `#FEFEFE`); `--bg-secondary: #E2DBD1` (stone); `--text-primary: #1A1A1A` (charcoal); `--text-secondary: #5A5A5A`; `--text-success: #5A6B4E` (desaturated moss); `--text-error: #8C4A3F` (desaturated brick); `--border-default: #B8B0A4`; `--border-success: #5A6B4E`; `--border-error: #8C4A3F`
- dark: `.dark` on `<html>` (`color-scheme: dark`, `localStorage` key `cartesian-theme`, warm-neutral zero saturation, no blue hues); `--bg-primary: #1B1916`; `--bg-secondary: #26221D`; `--text-primary: #EDE8E0`; `--text-secondary: #B8B0A4`; `--primary: #A79C8E`; `--secondary: #45403A`; `--border-default: #45403A`; `--text-success: #A9B492`; `--text-error: #C79488`; `--border-success: #6E7B5C`; `--border-error: #8C5A4E`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (classical sharpness); `--shadow-sm: 0 1px 2px rgba(26,26,26,0.06)`; `--shadow-md: 0 6px 16px rgba(26,26,26,0.10)`; `--spacing-gap: 1.5rem`; `--spacing-section: clamp(4rem, 8vw, 8rem)` (every `<section>` uses this vertical gap); `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`; `.container` max-width ~`68rem`, `padding-inline: clamp(1.25rem, 5vw, 3rem)`
- motion: `--transition-fast: 200ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Playfair Display', Georgia, serif` (400, 500, italic 400: hero headline, `h2`, testimonial quotes, pricing figures, step numerals); `--font-base: 'Inter', -apple-system, sans-serif` (400, 500, 600: body, labels, buttons, UI) via Google Fonts
- scale: hero `clamp(2.75rem, 6vw, 5rem)`; `h2` `clamp(2rem, 4vw, 3rem)`; single-column `<768px`, row `>=768px`
- icons: Google Material Symbols (Outlined); glyphs: `dark_mode`, `light_mode`, `check`, `error`, chevron (no inline SVGs, no local icon files, no raster photos)

## COMPONENT OVERRIDES
- btn: Inter 500, `--radius-sm`, min 44x44px; `.btn--primary`: bg `var(--text-primary)`, text `var(--bg-primary)`; `.btn--secondary`: transparent, `1px solid var(--border-default)`, text `var(--text-primary)`; signature hover `opacity: 0.8` at `200ms` (no color shifts); `:focus-visible { outline: 2px solid var(--primary); outline-offset: 3px; }`; `.btn--danger` uses `--text-error`/`--border-error`
- card: `--bg-secondary` (or `--bg-primary` w/ hairline), `1px solid var(--border-default)`, `--radius-md`, padding `>=2rem`, `--shadow-sm`; non-interactive feature cards have NO transform on hover (hairline may deepen slightly)
- other: `.input-group`: `background: var(--bg-secondary)`, `1px solid var(--border-default)`, `--radius-sm`, min-height 44px, `:focus` 2px `--primary` outline w/ 3px offset, read-only bg `--bg-secondary` muted border; no modal on page; `script.js` does ONLY 4 things: (1) theme boot/toggle/`localStorage` (`cartesian-theme`), (2) FAQ accordion, (3) newsletter form (~800ms loading -> `aria-live` success/error), (4) nothing else (toggles classes only, zero inline style mutations); flex exceptions: `stretch` on equal-height pricing/feature cards, `column` on form fields & mobile stacking

## SECTIONS
- header: no separate sticky navbar; visible `dark_mode`/`light_mode` toggle (`aria-pressed`, dynamic `aria-label` "Switch to dark mode"/"Switch to light mode") positioned top-right in Hero (optionally repeated in Footer)
- hero: generous vertical space; top-right theme toggle; small-caps Inter eyebrow (`--text-secondary`, letter-spaced) + Playfair Display 400 `h1` + Inter subheadline (`--text-secondary`, max-width ~34ch) + `.btn--primary` + secondary text link + classical hairline rule divider
- features: `h2` Playfair + short lede; 3 stretched `.card`s (row `>=768px`, column `<768px`), each w/ hairline top rule, Material Symbol in `--primary`, Playfair `h3`, Inter body; non-interactive (no hover transform)
- how_it_works: 3 steps (row `>=768px`, column `<768px`) w/ oversized Playfair numerals `01 / 02 / 03` in `--primary`, hairline dividers between steps, Inter titles & 1-line descriptions
- testimonials: 3 `<blockquote>`s (row `>=768px`, column `<768px`) in Playfair Display italic, `<cite>` in Inter (name + role), monogram initials circles w/ `1px var(--border-default)` (no photos, no SVGs)
- pricing: 3 `.card` tiers; middle tier emphasized via tonal contrast ONLY (`--bg-secondary`, full hairline border, extra padding, small-caps "Recommended" label in `--primary`) - never saturated color; Playfair prices, Material `check` feature lists, full-width `.btn` w/ all states
- faq: 5-6 items; `<button aria-expanded="false">` (or `<details>/<summary>`) w/ `h3`, rotating Material chevron, smooth CSS `grid-template-rows: 0fr -> 1fr` height animation
- cta: centered Playfair headline + 1 supporting line + inline `.input-group` email capture + `.btn--primary` (~800ms loading -> `check` icon + `aria-live` confirmation or error)
- footer: hairline top border, flex row -> column; wordmark + 1-line description, secondary link groups (Product / Company / Legal, 2-3 links each, `#` ok), current-year copyright, all text `--text-secondary`, links `opacity: 0.8` 200ms hover + focus rings, optional repeated theme toggle

## DO / DONT
- do: keep warm-neutral zero-saturation palette in both light and dark modes (no blue hues); use typographic scale and hairlines for all emphasis
- dont: no exclamation marks or hype in copy; no `#FFFFFF`; no saturated colors (even on middle pricing tier); no `--primary` (`#8A8178`) for body-size text in light mode; no raster photos or SVGs; no extra JS beyond the 4 specified behaviors
