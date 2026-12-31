# THEME: Amaterasu
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cinematic dark teal sanctuary; strict two-ink UI (Polar White `#ffffff`/`#fefefe` + Cosmic Violet `#1b2978`) on deep `#0a1a2a` canvas, atmospheric cyan/teal photographic washes, zero shadows, 20px pill controls.
- brand: Invent fictional brand, product, and English copy; never use "Amaterasu" or any real brand name, logo, trademark, or product name.

## TOKENS
- light: `--primary:#1b2978` (Cosmic Violet); `--secondary:#19366c` (Twilight Indigo); `--bg-primary:#0a1a2a` (deep dark canvas); `--bg-secondary:#fefefe` (Polar White; never `#ffffff` for page backgrounds); `--text-primary:#ffffff`; `--text-secondary:#000000` (Obsidian on light); `--color-aurora-teal:#75cdd6` (atmospheric photo/gradient only); `--color-cyan-glow:radial-gradient(at 5.62% 33.12%, #ffffff 30%, #84cdee 100%)`; `--color-cosmic-violet-wash` (linear gradient); `--color-silver-slate:#7488a5`; `--color-cerulean-mist:#579dc0`; `--color-storm-shadow:#466187`; semantic `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- dark: `.dark` & `@media (prefers-color-scheme: dark)` enforce light-on-dark and dark-on-light contrast pairings across `#0a1a2a` and `#fefefe`.
- shape: spacious density; `--spacing-gap:20px`; scale `--spacing-5/9/10/20/22/30/40/45/50/60/100/150/210`; section gap 50-60px; card pad 30-40px; element gap 20px; `--radius-sm/md/lg:20px` (pill tags, links, buttons); `--shadow-sm:none`, `--shadow-md:none`.
- motion: `--transition-fast:0.15s`, `--transition-normal:0.3s`, `--ease-standard:ease`, `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-base`, `--font-twklausanne-250`: 400/700), `Inter Tight` (`--font-twklausanne-200`: 200/400 light), `Space Grotesk` (`--font-neosanspro-medium`: 500 uppercase).
- scale: `--text-caption:10px` (lh 2, ls 3.2px / 0.32em); `--text-body:16px` (lh 1.4); `--text-subheading:20px` (lh 1.5, ls 3.2px); `--text-heading-sm:26px` (lh 1.2); `--text-heading:40px` (lh 1.13, ls -1px / -0.025em); `--text-display-sm:50px` (lh 1, ls -1.25px); `--text-display:60px` (lh 1, ls -2px); `--text-display-lg:80px` (lh 1, ls -3.2px).
- icons: Google Material Symbols/Icons only (thin down-arrow scroll cue, feature icons).

## COMPONENT OVERRIDES
- btn: Outlined CTA (transparent bg, 1px solid `#1b2978`, 20px radius, 16px 24px pad, 12px Space Grotesk 500 uppercase, 0.16em ls, white text; never filled).
- card: 30-40px pad, hairline Cosmic Violet borders, zero box-shadows; light content sections (`#fefefe`) render directly without card wrappers.
- other: Nav Links (10px Space Grotesk 500 uppercase, 0.32em ls, white, no underline, hover shifts tracking or color to `#1b2978`); Brand Wordmark (10px Space Grotesk 500 uppercase, 0.32em ls, white, centered top, ~20px top pad); Scroll Cue ("SCROLL TO EXPLORE" 10px, 0.32em ls, white, bottom-left hero + thin down-arrow); Atmospheric Gradient Panel (`radial-gradient(at 5.62% 33.12%, #ffffff 30%, #84cdee 100%)`, 100-150px v-pad, white or `#1b2978` text).

## SECTIONS
- header: Centered top wordmark (~20px top pad) + 10px uppercase tracked nav links.
- hero: 100vh dark photographic bg with deep teal-cyan key lighting (no card/panel/border); centered 80px `Inter Tight` wt 400 white headline (`-3.2px` ls); optional right-aligned 12px description; Outlined CTA; "SCROLL TO EXPLORE" cue bottom-left.
- features: 3 cards with Google Icons, headings, descriptions.
- how_it_works: 3 steps with numbered markers, titles, descriptions.
- testimonials: Quote cards with author info.
- pricing: 3 tiers with feature lists and CTA buttons.
- faq: Accordion Q&A.
- cta: Full-width Atmospheric Gradient Panel (100-150px v-pad) + headline + Outlined CTA button.
- footer: Secondary links, brand wordmark, copyright.
- extra: Light content bands (`#fefefe` bg, 40-60px v-pad, 40px `#1b2978` heading `-0.025em` ls, 16px `#000000` body, no card).

## DO / DONT
- do: Enforce two-ink UI (`#ffffff`/`#fefefe` + `#1b2978`) with 20px pill controls and hairline Cosmic Violet borders; confine teal/cyan strictly to atmospheric photo lighting and gradient washes.
- dont: Zero box-shadows anywhere; never fill the outlined CTA button; never use Aurora Teal `#75cdd6` for UI surfaces, buttons, or text; never use `#ffffff` as page background.
