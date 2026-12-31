# THEME: Subframe
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochrome designer workbench; warm off-white canvas; graphite-black ink; zero chromatic accent
- brand: invent fictional brand/product/copy in English; never use "Subframe" name, logo, trademarks, or product names

## TOKENS
- light: `--color-page-canvas:#fafafa` (`--bg-primary`); `--color-hairline-border:#e5e7eb` (`--border-default`); `--color-card-surface:#ededed` (`--secondary`, `--bg-secondary`); `--color-divider-mid:#dadada`; `--color-graphite:#242424` (`--primary`); `--color-ink-black:#171717` (`--text-primary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`); `--color-pencil:#5c5c5c` (`--text-secondary`); `--color-faint-graphite:#a3a3a3`; monochrome feedback via icon+text only; dark `#242424` surface pairs with `#fafafa` text
- dark: canvas `#171717`; text `#fafafa`; card surface `#242424`; borders `#2a2a2a`; graphite fill `#fafafa` with `#171717` text; preserve contrast pairing
- shape: `--radius-sm:16px` (buttons); `--radius-md:24px` (cards, images, nav); `--radius-lg:9999px` (pills); `--shadow-sm:inset 0 4px 4px -2px rgba(255,255,255,0.25), inset 0 -4px 4px -2px rgba(0,0,0,0.25), inset -2px 0 2px -2px rgba(255,255,255,0.1)` (inset bevel only, no drop shadows); max-width 1200px centered; section gap 64px (48-64px); card padding 24px; `--spacing-gap:8px`; spacing `--spacing-8:8px`, `--spacing-16:16px`, `--spacing-24:24px`, `--spacing-32:32px`, `--spacing-48:48px`, `--spacing-64:64px`, `--spacing-96:96px`, `--spacing-128:128px`, `--spacing-192:192px`; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-inter:'Inter', sans-serif` (500, 600, 700), `--font-instrument-serif:'Instrument Serif', serif` (400), `--font-fragment-mono:'JetBrains Mono', monospace` (400); `--font-ui-monospace:'SF Mono', Menlo, monospace` (500)
- scale: `--text-caption:12px`, `--text-body-sm:14px`, `--text-body:18px`, `--text-subheading:24px`, `--text-heading-sm:28px`, `--text-heading:48px`, `--text-display:96px`; Hero Display Inter 700 96px lh 1.0 ls -4.8px (-0.05em at 96px+) `#171717` centered; Serif Accent Phrase Instrument Serif 400 80-128px lh 1.0 ls -3.2px (-0.025em) `#171717` single inline word/phrase inside/after Inter headline (never full sentences/body); Section Heading Inter 700 48px lh 1.13 ls -1.2px `#171717` left-aligned + 2-line subhead Inter 500 18px `#5c5c5c` (32px gap); Inter 500 body/controls (min weight 500), 600 subheadings/nav, -0.025em ls at 18px+; JetBrains Mono 400 18px inline code/tags/callouts; ui-monospace 500 10px micro-labels/kbd shortcuts
- icons: Google Material Symbols; Icon Mark stroke-only `#171717` 20-24px 1.5px stroke simple geometric forms; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Dark Filled `#242424` bg, `#fafafa` text, 16px radius, 8px 20px padding, Inter 500 14px, `--shadow-sm` inset highlight bevel; Ghost/Outlined transparent bg, 1px `#e5e7eb` border, `#171717` text, 16px radius, 8px 20px padding; Watch Demo ghost style with leading play-triangle icon
- card: `#ededed` bg, 24px radius, 24px padding, no border, no shadow; hover `translateY(-2px)`
- other: Pill Nav Group dark capsule `#242424`, 9999px radius, 2-3 segments `#fafafa` text, active segment highlighted, 8px 16px padding/segment; Product Showcase Frame 24px radius, 1px `#e5e7eb` border, no shadow/padding, holds bordered product screenshots/UI mockups (no lifestyle photos, gradients, or 3D renders)

## SECTIONS
- header: centered 3 text links (Pricing, Docs, Blog) with 32px gap, right-aligned "Log in" link + "Start for free" filled btn, small top-left logo mark, no bg container, Inter 500 14px, active/hover `#171717`, inactive `#a3a3a3`
- hero: centered stack; dark segmented pill top, 96px Inter headline (+ inline Instrument Serif accent), single-line subhead (64px gap headline->subhead), paired filled + ghost btns; no side image
- features: left-aligned heading+subhead, 3 cards in row (`#ededed`, 24px radius/padding, 16px internal gap, Inter 600 18px `#171717` heading, Inter 500 14px `#5c5c5c` body)
- how_it_works: left-aligned heading+subhead, 3 numbered steps with stroke icon marks
- testimonials: monochrome cards with quote, author, role
- pricing: 3 tiers; middle tier highlighted via `#242424` dark surface or border emphasis
- faq: keyboard-accessible accordion with `aria-expanded`
- cta: centered headline + subhead + filled button
- footer: secondary links, logo mark, copyright; no bg container
- extra: Grayscale Logo Strip after hero; 5 logos (4-6 range) `#a3a3a3` or `#5c5c5c`, 64px (48-64px) equal spacing, centered on canvas, no container

## DO / DONT
- do: `#242424` filled btn with `#fafafa` text; -0.025em ls on 18px+ and -0.05em at 96px+; 24px radius cards/images/nav, 16px buttons, 9999px pills; separate surfaces by one lightness step (`#fafafa`->`#ededed`), not shadow; single Instrument Serif phrase inside/after Inter headline; 48-64px section gaps; grayscale logos/icons
- dont: zero chromatic color anywhere; no drop shadows for elevation; no Inter for display >96px when Instrument Serif available; never `#000000` (use `#171717` or `#242424`); no radius <16px on interactive elements; never Inter 400 for body (min 500); no backgrounds on logo strips; no lifestyle photos, gradients, or 3D renders
