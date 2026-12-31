# THEME: Three
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Austere, bold, dark monochromatic developer-canvas aesthetic lit by a single molten-orange accent (`#ff4300`); tone-based elevation on void black.
- brand: Fictional brand name, product name, and English copy; never use "Three", "ThreeTools", or real brands/trademarks.

## TOKENS
- light: Dark-first theme; provide light-mode overrides for completeness by inverting void/obsidian surfaces and white/silver text with verified contrast pairing.
- dark: Default theme (`@media (prefers-color-scheme: dark)` and `.dark`): `--color-ember-orange:#ff4300` (`--primary`); `--color-void-black:#111111` (`--bg-primary`); `--color-obsidian:#181818` (`--bg-secondary`); `--color-charcoal:#2b2a2a` (`--bg-tertiary`); `--color-graphite:#343434` (`--border-default`); `--color-steel:#666666` (`--text-subtle`); `--color-fog:#8d8d8d`; `--color-ash:#999999` (`--text-muted`); `--color-silver:#cacaca` (`--text-secondary`, `--border-hairline`); `--color-pure-white:#ffffff` (`--text-primary`); `--color-bone:#e9e6e6`; `--text-success`/`--text-error` muted green/red variants.
- shape: `--radius-sm:7px` (Beta badge); `--radius-md:15px` (buttons); `--radius-lg:20px`; `--radius-xl:25px` (cards `20-25px`); `--radius-pill:50px` (email pill); `--radius-full:999px`; `--shadow-sm`/`--shadow-md` subtle low-opacity (tone-based elevation); 4px spacing scale `4,8,12,16,20,24,32,40,44,48,56,60,76,100,120,128px`, `--spacing-gap:20px`; max-width `1200px`, section gaps `80-100px`, card pad `20px`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast:150ms ease`, `--transition-normal:250ms ease`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; card hover `translateY(-2px)` or shadow shift; active `scale(0.97)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', -apple-system, system-ui, sans-serif` (weight 700 ONLY across entire page; zero 300/400/500/600).
- scale: `--text-body:14px` (ls `-0.008em`); `--text-body-lg:16px` (ls `-0.015em`); `--text-subheading:20px` (ls `-0.016em`); `--text-heading-sm:24px` (ls `-0.025em`); `--text-heading:46px` (ls `-0.03em`); `--text-display:68px` (ls `-0.056em`); line-height `1.00-1.25`; headline block 46-68px centered white, subtext 14-16px centered `#999999`/`#cacaca` (1-2 lines max).
- icons: Google Material Symbols/Icons; geometric header icon `~24px`; `12px` ember-orange icon/badge in status pill.

## COMPONENT OVERRIDES
- btn: Weight 700, `15px` radius, min `44x44px`; Primary (Ember): `#ff4300` bg, white text, `8px 20px` pad; Ghost: transparent bg, `1px #343434` border, white text, `15px` radius.
- card: `#181818` on `#111111` canvas, subtle border, `20-25px` radius, `20px` pad, no drop shadow.
- other: Beta badge: `7px` radius, `1-3px 5px` pad, `9-10px` 700 white text on dark fill. Status pill: `12px` ember-orange icon + `"Closed"`/status white 700 `12px` + `#999999` `12px` helper. Email capture pill: `50px` radius, `#181818` bg, `~44px` height, white placeholder `14px` 700.

## SECTIONS
- header: Minimal horizontal bar: left geometric icon (`~24px`) + `"BrandName"` white 700 `14-16px` + Beta badge; right single CTA; no nav links.
- hero: Centered on `#111111` with `~100px` vertical pad; 3D visual placeholder (matte Y-shaped geometric object in deep red-orange with white wireframe grid, no container), two-line bold headline (`46-68px`), two-line centered subtext (`14-16px`).
- features: 3 elevated `#181818` cards (`20-25px` radius) with icon + title + description.
- how_it_works: 3 steps with number/icon + title + description.
- testimonials: Cards with quote + author.
- pricing: 3 tiers; highlight middle tier with `#ff4300` ember accent.
- faq: Accordion Q&A.
- cta: Headline + subtext + primary ember button.
- footer: Secondary links, `#2b2a2a` charcoal panel surface, no dividers.
- extra: Email Capture section (centered `50px` pill form directly below hero).

## DO / DONT
- do: Use Inter weight 700 exclusively; elevate cards via surface tone (`#181818` on `#111111`); highlight primary CTAs and middle pricing tier with `#ff4300`.
- dont: No font weights 300/400/500/600; no card drop shadows; no nav links in header; no container around hero 3D visual; no dividers in footer.
