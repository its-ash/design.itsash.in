# THEME: Zapier Warm Automation
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Warm Automation; unbleached-paper cream canvas, Zapier Orange accents, border-forward structure, inset tab underlines, ultra-compressed display type, editorial serif accents
- brand: English workflow-automation product brand (e.g., "Emberflow"); real automation copy only, no real brand trademarks or inline SVG logos

## TOKENS
- light: `--primary:#ff4f00` (CTAs, active tab underline); `--primary-strong:#d14300` (small orange text/links, WCAG AA); `--primary-hover:#e64700`; `--secondary:#c5c0b1` (sand); `--bg-primary:#fffefb` (cream canvas, never `#ffffff`; near-white `#fefefe`); `--bg-secondary:#eceae3` (light sand); `--bg-inverse:#201515` (warm black); `--text-primary:#201515`; `--text-secondary:#36342e` (charcoal); `--text-muted:#939084` (warm gray, >=24px/decorative only); `--text-inverse:#fffefb`; `--text-on-accent:#fffefb`; `--text-success:#1a7f37`; `--text-error:#b3261e`; `--border-default:#c5c0b1` (primary structural element); `--border-strong:#201515`; `--border-hover:#b5b2aa`; `--border-error:#b3261e`; `--border-success:#1a7f37`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` warm-dark (reddish undertone, no neutral grays); `--bg-primary:#201515`; `--bg-secondary:#2b2020`; `--text-primary:#fffefb`; `--text-secondary:#eceae3`; `--text-muted:#939084`; `--border-default:#4a3b38`; `--bg-inverse:#fffefb`; `--text-inverse:#201515`; `--primary:#ff4f00` (or `#ff5a0f` for contrast); shadows deepen to `rgba(0,0,0,0.4)`; default to light on first visit (override `prefers-color-scheme`), honor saved `localStorage` choice
- shape: `--radius-sm:4px` (orange primary CTAs); `--radius-md:8px` (dark/ghost buttons, cards, inputs, accordion items); `--radius-lg:20px` (pills, badges, avatars, kicker chips); `--shadow-sm:0 1px 2px rgba(32,21,21,0.05)`; `--shadow-md:0 6px 16px rgba(32,21,21,0.08)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.2,0,0,1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` only (no hotlink/self-host): `--font-display:'Gabarito','Inter',sans-serif` (400;500;600;700; Degular Display sub); `--font-serif:'Cormorant Garamond',Georgia,serif` (300;400, italic 300; GT Alpina sub); `--font-base:'Inter',sans-serif` (400;500;600;700)
- scale: headlines `--font-display` weight 500, `line-height:0.90`, `letter-spacing:-0.01em`, `clamp(3rem,5.5vw+1rem,5rem)` (48-80px); editorial/testimonial quotes `--font-serif` weight 300 (~1.375-1.5rem); UI copy `--font-base`
- icons: Google Material Symbols (Outlined or Rounded) stylesheet; no raw inline SVGs or local files; glyphs: `light_mode`, `dark_mode`, `bolt`, `menu`, `mail`, `chat`, `table_chart`, `event`, `check`, `error`, `close`

## COMPONENT OVERRIDES
- btn: `padding:20px 24px`, `font-weight:600`; `.btn--primary` (`--primary` bg, `--text-on-accent`, `--radius-sm`, label >=1.1875rem/19px at 600 for AA large-text contrast); `.btn--dark` (`--bg-inverse`, `--text-inverse`, `--radius-md`); `.btn--ghost` (`1px solid var(--border-default)`, `--radius-md`, hover `--border-strong` + `--bg-secondary`); `.btn--success`/`.btn--error` via `--text-success`/`--text-error`; `:focus-visible` `2px solid var(--primary)`
- card: border-forward (`1px solid var(--border-default)`, `--radius-md`, padding 24-32px, `--bg-primary` or `--bg-secondary`), never shadow-reliant; interactive hover `--border-color:var(--primary)` or `--border-strong` + `translateY(-2px)` + optional `--shadow-sm`
- other: active tab underline `box-shadow:rgb(255,79,0) 0px -4px 0px 0px inset;` (transparent when inactive, never `border-bottom`); input focus ring `box-shadow:0 0 0 3px rgba(255,79,0,0.25)`; accordion `1px solid var(--border-default)` dividers, first item open by default, 180deg chevron rotation; modal backdrop `rgba(32,21,21,0.55)`

## SECTIONS
- header: sticky; `--bg-primary` bg + `1px solid var(--border-default)` bottom border; wordmark (orange `bolt` icon + display logotype); links (Features, How it works, Pricing, FAQ) with tab-underline; theme toggle (`light_mode`/`dark_mode`); compact `.btn--primary` "Start free" (>=44px target); mobile `menu` panel
- hero: `--radius-lg` sand-bordered kicker chip ("New - AI workflow builder"); `h1` `--font-display` 500, `line-height:0.90`, 56-80px clamp ("Automate the busywork out of your work."); 1 italic `--font-serif` 300 line; Inter sub-paragraph (`--text-secondary`); `.btn--primary` "Start free" + `.btn--dark` "See how it works" (anchor-scroll); CSS workflow diagram (bordered mini-cards with `mail`, `chat`, `table_chart`, `event` + sand connectors) + 3-tab strip ("Popular · New · Your apps") with inset orange underline; trust row ("Trusted by 3M+ teams" + text-only wordmarks in `--text-muted` at AA-safe size)
- features: display heading + serif intro; 3 `.card--feature` (3-up -> 1-up): Material Symbol in `--radius-md` bordered square, title, 2-3 sentence copy, "Learn more ->"; topics: multi-step workflows, AI-built automation, 7,000+ app integrations
- how_it_works: 3 steps ("Pick your apps" -> "Set your trigger" -> "Let it run") with oversized `--primary` display numbers (`01`/`02`/`03`), Material Symbol, title, copy; desktop horizontal flex row with sand connectors, mobile column with vertical sand rule; closes with serif editorial pull-quote
- testimonials: 3 border-forward `.card--testimonial` (optional 1 featured larger quote): `--font-serif` 300 quote (~1.375-1.5rem), `--radius-lg` initials circle (sand border, `--bg-secondary`), Inter name + role
- pricing: 3 tiers (Free, Professional featured, Team); featured has `2px solid var(--primary)` + "Most popular" `--radius-lg` orange pill (`--text-on-accent`); Monthly/Annual 2-tab strip with inset orange underline updating `data-*` prices + `aria-live="polite"`; display price, `check` list, CTA (featured `.btn--primary`, others `.btn--dark`/`.btn--ghost`)
- faq: 5-6 real questions (security, no-code setup, limits, cancellation, integrations) in accessible accordion with sand border dividers and generous padding; first open
- cta: full-bleed `--bg-inverse` warm black, `--text-inverse` display headline (`line-height:0.90`), serif accent line, `.btn--primary` + ghost button (`1px solid var(--text-inverse)`)
- footer: `--bg-secondary` + sand top border; brand + tagline + newsletter `.input-group` (`.btn--primary` loading->success/error + `aria-live`); 4 link columns (Product, Company, Resources, Legal); `--radius-lg` bordered social circles (Material Symbols/text); copyright

## DO / DONT
- do: default light mode on first visit while supporting `.dark` + `localStorage` warm-dark toggle; use `--primary-strong` (`#d14300`) for small orange text; build all visuals with CSS borders, type, Material Symbols, and initials avatars; enforce border-forward hierarchy
- dont: use `#ffffff` (use `#fffefb` or `#fefefe`) or neutral grays in dark mode; use `--text-muted` under 24px or `--primary` on small text; use `border-bottom` for active tab underlines; rely on shadows for card elevation; use external images, raw inline SVGs, or commercial/local font files
