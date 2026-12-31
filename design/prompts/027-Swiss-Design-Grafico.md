# THEME: Swiss Graphic Design (International Typographic Style)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Mid-20th-century modernist Swiss / International Typographic Style; structured, grid-driven, minimalist, objective, functional, asymmetrical; strong 12-column grid, hairline rules, generous negative space, flush-left rag-right text, zero ornamentation, zero rounded corners, flat border elevation
- brand: Fictional precision layout tool for designers (e.g., "GRID."); objective, short declarative English sentences, zero marketing fluff

## TOKENS
- light: `--primary: #D82C2C` (Signal Red); `--secondary: #0033A0` (Deep Blue); `--bg-primary: #fefefe` (near-white preserving Swiss `#FFFFFF` field, never `#ffffff`); `--bg-secondary: #F2F2F2` (Light Grey); `--text-primary: #1A1A1A` (Black); `--text-secondary: #4A4A4A` (darkened neutral; Cool Grey `#A9B2B1` reserved ONLY for `--border-default` and oversized decorative numerals); `--text-success: #1F7A3D`; `--text-error: #D82C2C`; `--border-default: #A9B2B1`; `--border-error: #D82C2C`; `--border-success: #1F7A3D`
- dark: Mandatory inverted Swiss palette (overriding source light-only) via `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`; `--bg-primary: #111111`; `--bg-secondary: #1E1E1E`; `--text-primary: #F2F2F2`; `--text-secondary: #A9B2B1`; `--primary: #E8434A` (small text/lines; retain `#D82C2C` for large graphic blocks); `--border-default: #3A3A3A`; `localStorage` persistence + header toggle
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` all resolve to `0` (sharp edges; ONLY loading spinners may use `border-radius: 50%`); `--shadow-sm` / `--shadow-md` flat (1px solid hairline border, NEVER drop shadows); `--spacing-gap: 20px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; 12-column CSS Grid (`repeat(12, 1fr)`, max-width ~1200px) for macro layout + Flexbox for components
- motion: `--transition-fast: 120ms`; `--transition-normal: 200ms`; `--ease-standard: cubic-bezier(0.2, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400, 500, 700, 900) bound to `--font-base: 'Inter', 'Helvetica Neue', Helvetica, Arial, sans-serif` (Helvetica Neue local fallback only); Tailwind or `@layer`/`@apply` custom CSS mapped to variables
- scale: `h1` `clamp(2.75rem, 8vw, 6rem)`, weight 900, line-height 0.95-1.05, flush left; section labels small uppercase letter-spaced numbered ("01 - Features"); body 1rem / 1.6; `text-align: left` everywhere (flush-left, rag-right, never justified)
- icons: Google Material Symbols Outlined (NOT Rounded); functional-only minimal usage: 1 icon per feature card, plus/minus on FAQ, arrow on CTA links, close X on overlays, warning/delete icon on `.btn-danger`

## COMPONENT OVERRIDES
- btn: sharp corners (`0`), uppercase letter-spaced label; `.btn--primary` solid `--primary` + white text, hover darkened red `#B22222`, focus 2px solid `--primary` outline + 3px offset; `.btn--secondary`; `.btn-danger` solid `--text-error` + white text + mandatory warning/delete Material icon & explicit label (distinct from `.btn--primary` in both themes); loading spinner is sole element permitted `border-radius: 50%`
- card: `.card` 1px solid `--border-default`, `--bg-secondary`, sharp corners, flat (no shadows); hover `translateY(-2px)` + border-color shifts to `--primary`; pricing featured tier 2px `--primary` border + "Featured" tag
- other: `.input-group` focus 2px `--primary` ring, valid `--border-success` + check, invalid `--border-error` + error; FAQ accordion hairline dividers, plus/minus Material icon rotating 45deg

## SECTIONS
- header: sticky, hairline bottom border; typographic wordmark (e.g. "GRID." with signal-red period), nav links, theme toggle, primary CTA; mobile collapsible flex column (`aria-expanded`)
- hero: asymmetrical 12-col grid: cols 1-7 oversized 900-weight `h1` with one signal-red accent word, flush-left deck, primary button + secondary text link with arrow icon; cols 9-12 pure-CSS geometric composition (red square, black bar, grey circle - replacing photography)
- features: Swiss label ("01 - Features"); 3 `.card`s numbered 01/02/03, 1 Outlined Material icon each
- how_it_works: 3 steps with oversized Cool Grey numerals, horizontal hairline rules, asymmetric column offsets
- testimonials: 3 `.card`s with oversized quotation typography; one featured quote spans wider columns (asymmetry); name + role attributions
- pricing: 3 tiers; middle tier featured (2px `--primary` border + "Featured" tag); oversized price numerals; feature lists; per-tier CTA
- faq: 5-6 Q&As accordion, hairline dividers, 45deg rotating plus/minus icon
- cta: full-bleed inverted block (`--text-primary` bg, `--bg-primary` text), huge type, email-capture `.input-group`, single primary button
- footer: hairline top border; secondary link columns (Product / Company / Legal); small print; copyright line

## DO / DONT
- do: use 12-col CSS Grid for macro layout + `text-align: left` everywhere; keep all corners `0` (except `50%` spinner) and elevation strictly 1px borders; keep Cool Grey `#A9B2B1` to borders & large numerals in light mode; use Outlined Material Symbols sparingly
- dont: use drop shadows or rounded corners; justify text; use `#A9B2B1` for small text on light backgrounds; use `#ffffff`; add ornamental flourishes
