# THEME: Typography-Driven
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: `claude-artisan/minimal-organic` timeless (2018+ revival) editorial type-foundry landing; oversized expressive typography IS the design; zero photos, zero illustrations, zero gradients, zero shadows; sharp `0px` corners with 3px solid rules (`--rule`)
- brand: fictional independent type foundry (e.g. "GRAVITAS"); bold, confident editorial English copy; no lorem ipsum

## TOKENS
- light: `--color-bg:#f4f4f0`; `--color-surface:#ffffff` (explicitly retained light surface); `--color-surface-strong:#eaeae4`; `--color-border:#0f0f0f`; `--color-text:#0f0f0f`; `--color-text-muted:#55554e`; `--color-primary:#0f0f0f`; `--color-accent:#ff3d00`; `--color-on-accent:#0f0f0f` (~5.4:1); `--text-success:#0f7b3d`; `--text-error:#c81e1e`; `--border-success:#0f7b3d`; `--border-error:#c81e1e`; semantic aliases `--bg-primary:var(--color-bg)`, `--bg-secondary:var(--color-surface)`, `--text-primary:var(--color-text)`, `--text-secondary:var(--color-text-muted)`, `--primary:var(--color-primary)`, `--secondary:var(--color-surface-strong)`, `--border-default:var(--color-border)`
- dark: derived `.dark` on `<html>` (`localStorage` "theme" -> `prefers-color-scheme`): `--color-bg:#0f0f0f`; `--color-surface:#161614`; `--color-surface-strong:#22221f`; `--color-border:#f4f4f0`; `--color-text:#f4f4f0`; `--color-text-muted:#a6a69c`; `--color-primary:#f4f4f0`; `--color-accent:#ff3d00`; `--color-on-accent:#0f0f0f`; `--text-success:#58c48c`; `--text-error:#ff6b5e`; `--border-success:#58c48c`; `--border-error:#ff6b5e`
- shape: `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px`; `--radius-pill:999px`; `--shadow-sm:none`; `--shadow-md:none`; `--shadow-lg:none`; `--rule:3px solid var(--color-text)`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px`; `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--spacing-gap:var(--space-6)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--ease-standard:cubic-bezier(0.2,0,0,1)`; `--transition-fast:150ms var(--ease-standard)`; `--transition-normal:300ms var(--ease-standard)`; 3 CSS-only kinetic type devices: (1) staggered masked hero line reveal, (2) infinite `translateX(-50%)` marquee (pauses on hover), (3) `font-variation-settings` weight shifts on nav, button, and card-heading hover; all disabled under `prefers-reduced-motion:reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-display:'Archivo','Helvetica Neue',Arial,sans-serif` (variable `wdth` 62-125, `wght` 100-900; hero `'wght' 800,'wdth' 70`); `--font-sans:'Inter','Helvetica Neue',Arial,sans-serif`; `--font-mono:'Space Mono',ui-monospace,monospace`; commercial names (Neue Haas Grotesk, Sohne) are fallbacks only
- scale: `--text-xs:.75rem`; `--text-sm:.875rem`; `--text-base:1rem`; `--text-lg:1.25rem`; `--text-xl:1.75rem`; `--text-2xl:2.75rem`; `--text-3xl:4.25rem`; `--text-4xl:6.5rem`; `--text-5xl:9rem`; `--tight-tracking:-0.03em`; fluid hero `clamp(3.25rem,12vw,var(--text-5xl))` with `overflow-wrap:break-word`
- icons: Google Material Symbols Outlined only (functional only: `dark_mode`/`light_mode`, `menu`, `expand_more`, `check_circle`, `error`, `arrow_forward`, `progress`)

## COMPONENT OVERRIDES
- btn: `font:700 var(--text-lg)/1 var(--font-display); letter-spacing:var(--tight-tracking); border-radius:var(--radius-pill)`; default `--color-primary` bg + `--color-bg` text; hover `opacity:.8` + weight shift 500->800; focus-visible `outline:3px solid var(--color-accent); outline-offset:3px`; active `scale(0.97)` + `opacity:.65`; disabled `opacity:.35` + grayscale; `.btn--primary` accent bg + `--color-on-accent`; `.btn--ghost` `2px solid var(--border-default)` inverting on hover; `.btn--danger` distinct error fill
- card: `background:var(--color-surface); border-top:var(--rule); padding:var(--space-6) 0;`; heading `--font-display` at `--text-2xl`, tight tracking; hover `translateY(-2px)` + `border-top-color:var(--color-accent)` + heading weight shift (no shadows); `.card--skeleton` monochrome `--color-surface-strong` opacity pulse (no gradients)
- other: `.input` transparent bg, `border-bottom:var(--rule)` only, `--font-display` `--text-xl`, tight tracking, focus `border-bottom-color:var(--color-accent)`; FAQ `<button>` (`aria-expanded`/`aria-controls`) + `grid-template-rows:0fr->1fr` + `expand_more` 180deg rotation on `border-top:var(--rule)` items

## SECTIONS
- header: sticky `.nav`, `gap:var(--space-6)`, surface bg, `border-bottom:var(--rule)`, display font + tight tracking; wordmark, links (Features, Process, Pricing, FAQ), theme toggle, small `.btn` CTA; mobile `menu` icon toggling surface-bg dropdown (`--z-dropdown`)
- hero: full-bleed generous vertical padding; `.badge` eyebrow ("INDEPENDENT TYPE FOUNDRY / EST. 2018"); condensed caps H1 `line-height:.95` ("TYPE IS THE INTERFACE.") with single accent underline (`text-decoration:underline; thickness:.06em; color:var(--color-accent)`) on key word; `--text-lg` muted subhead; `.btn--primary` "Browse the library" + `.btn--ghost` "See licensing"; staggered reveal
- features: 3 `.card`s ("Variable by default", "Optical sizes", "Licensing without lawyers"); mono index (01/02/03), `--text-2xl` heading, muted body, text link + `arrow_forward`
- how_it_works: 3 steps (`border-top:var(--rule)` each); oversized outlined numerals `clamp(4rem,10vw,var(--text-4xl))` (`color:transparent; -webkit-text-stroke:2px var(--color-text)` + `@supports` solid fallback), display titles, muted descriptions
- testimonials: 3 pull quotes in display font `clamp(1.75rem,3.5vw,var(--text-2xl))`, oversized typographic opening quote mark as sole ornament, mono uppercase attribution + muted role
- pricing: 3 tiers; mono tier name, `--text-3xl` (`clamp(3rem,6vw,var(--text-3xl))`) display price, mono `+` feature markers, one CTA; middle `.plan--featured` inverted (`--color-primary` bg / `--color-bg` text) + accent `.badge` "Most popular" + `.btn--primary` (others `.btn--ghost`)
- faq: 5 accordion items (licensing, webfonts, variable axes, trials, refunds)
- cta: giant headline ("Set your words in something better.") with second-and-final accent underline on key word; email capture row (`.input` grows + `.btn--primary` "Claim trial fonts"); async ~1.2s `.btn--loading` -> check icon + "Check your inbox. The trials are on their way."
- footer: `border-top:var(--rule)`, `--text-4xl` wordmark, flex-wrap columns (Fonts / Licensing / Foundry + Terms, Privacy), mono small print with JS year, "Back to top" link; text links only (no social icons)
- extra: kinetic marquee strip between Hero and Features (`border-block:var(--rule)`, repeating "NEW RELEASE / GRAVITAS SANS / 9 WEIGHTS x 7 WIDTHS / VARIABLE" with accent typographic separators, duplicated content `aria-hidden="true"`)

## DO / DONT
- do: author clean custom CSS with strict BEM (`.btn--primary`, `.plan--featured`); restrict `#ff3d00` text in light mode to display sizes (>=`--text-xl` bold, ~3.2:1) and pair `#ff3d00` fills with `--color-on-accent` (`#0f0f0f`)
- dont: add photos, illustrations, gradients, box shadows, social icons, raw inline SVGs, or more than 2 accent-underlined ornament words
