# THEME: ESCAPEMENT - clockwork mechanism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary mechanical watch interior rendered with modern restraint (not steampunk costume); brass gears, espresso depth, warm parchment, gold light; geometric dial/tick/gear motifs; rhythmic ticking, winding, releasing feel.
- brand: "ESCAPEMENT" precision time-management platform borrowing from mechanical watchmaking (or bespoke watch atelier, consistent throughout; e.g. `"Every second, engineered."` / `"Time, mastered tick by tick."`).

## TOKENS
- light: Light is designated flagship showcase mode (full Dark mode still mandatory; `localStorage` persisted, fallback `prefers-color-scheme`); `--primary: #d4b46a` (brass gold; button text MUST be `#241610`); `--secondary: #8a7454` (bronze); `--bg-primary`: lightened cream wash from `#d8c9a8` toward `#efe6d2` (never `#ffffff`); `--bg-secondary: #fefefe`; `--text-primary: #241610` (espresso); `--text-secondary`: bronze from `#8a7454` darkened toward `#75603f` for AA; `--text-success`: muted patina/verdigris green (AA); `--text-error`: wine-crimson from `#2e1a22` (e.g. `#b34258` family, AA); `--border-default: rgba(36, 22, 16, 0.18)`; `--gradient-brass: linear-gradient(135deg, #d4b46a, #8a7454)`; `--gradient-hero` (layered radial brass-glow + umber vignette); `--gradient-text` (headline clip).
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; `--bg-primary: #120a06` (near-black umber); `--bg-secondary: #241610` (espresso); `--text-primary: #d8c9a8` (cream parchment); `--text-secondary`: lightened bronze `#c4ab85` family (AA); `--primary: #d4b46a` (with `#241610` text); `--border-default: rgba(216, 201, 168, 0.18)`; warm umber/brass palette (no neutral grays).
- shape: `--radius-sm: 6px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` (warm umber-tinted `rgba(18,10,6,...)`, never pure black); `--spacing-gap: 1.5rem` (`clamp()` section rhythm); `--z-dropdown: 100`; `--z-modal: 400`; `--z-toast: 500`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1)` (tactile "tick" feedback); hero second hand `steps(60)` ticking + continuous minute/hour hands + rotating decorative gears (frozen at `"10:08"` pose with paused gears/shimmer under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`); `--font-display: 'Fraunces', serif` (alt `'Cormorant Garamond'`); `--font-base: 'Inter', sans-serif`; `--font-mono: 'Space Mono', monospace` ("engraved dial label": numerals, prices, step counters, eyebrows).
- scale: fluid `clamp()` sizing; gradient-clipped H1 (`background-clip: text` with solid fallback).
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">`); glyphs: `settings`, `schedule`, `timelapse`, `precision_manufacturing`, `autorenew`, `history`, `check`, `close`, `format_quote`, `progress_activity`.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-brass`, `#241610` text); `.btn--secondary` (transparent, bronze border, `--text-primary`); `.btn--danger` (plum/wine from `#2e1a22`, distinct both themes); `--transition-fast`, 3px brass focus ring or 2px offset outline; `.btn--loading` swaps leading icon for spinning `progress_activity`.
- card: `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + rotates decorative gear-icon chips 15-30deg (`--transition-normal`); focus-within shifts border to `--primary`; `.card--empty` uses `hourglass_empty`.
- other: Tailwind Play CDN or clean custom CSS with `@layer`/`@apply`; BEM only; `.modal` (`rgba(18,10,6,0.6)` backdrop, `--z-modal`, `scale(0.96)` opening, loading -> success/error, triggered by Pricing `"View plan details"`); `.toast` (fixed bottom-right, `--z-toast`, success/error Material icons); FAQ `<button aria-expanded aria-controls>` + CSS `grid-template-rows: 0fr -> 1fr` + 45deg plus/add rotation.

## SECTIONS
- header: sticky; `settings` gear icon + `"ESCAPEMENT"` display wordmark, anchors (Features, How It Works, Pricing, FAQ), sun/moon theme toggle, `.btn--primary` `"Get started"`; mobile button dropdown (`--z-dropdown`).
- hero: 2-column flex (row -> col); left: mono eyebrow, gradient-clipped H1, subcopy, `.btn--primary` + `.btn--secondary`; right: pure-CSS timepiece (`aspect-ratio: 1` dial, `repeating-conic-gradient` tick marks, rotated hour/minute/second divs with `transform-origin: bottom` + `steps(60)` ticking, rotating `settings` gear cluster over `--gradient-hero`; static `"10:08"` under reduced motion).
- features: centered header + 3 `.card`s (icon chip on `--gradient-brass`, display title, copy, `"Learn more"` link).
- how_it_works: semantic `<ol>` of 3 steps (`01`/`02`/`03` mono), gradient "gear train" connector line (horizontal desktop, vertical rail mobile), hover ticks step icon.
- testimonials: 3 cards; `format_quote`, quote, brass-gradient monogram avatar circle, name + role, subtle middle emphasis.
- pricing: 3 tiers (`Pendulum`, `Escapement`, `Tourbillon`); middle featured (gradient border, `"Most popular"` badge, emphasized scale); monthly/annual segmented toggle (`aria-pressed`, animated mono-numeral prices); `check`/`close` icon+text features; CTA opens plan-details Modal.
- faq: 5-6 items (`grid-template-rows: 0fr -> 1fr`, 45deg icon rotation).
- cta: full-width brass-gradient panel (`#241610` espresso text), headline, copy, inline email `.input-group` + submit (loading -> `.btn--success` + `aria-live` + toast).
- footer: brand + tagline; columns (`Product`: Features/Pricing/FAQ, `Company`: About/Careers/Press, `Support`: Help/Contact/Status); bottom bar with Privacy/Terms/Cookies, text or generic Material social links (no brand logos in Material Symbols), JS current-year copyright.

## DO / DONT
- do: pair `#d4b46a` backgrounds with `#241610` espresso text in both themes; use warm umber-tinted shadows (`rgba(18,10,6,...)`) and warm umber dark mode; freeze hero dial at `"10:08"` under `prefers-reduced-motion`.
- dont: use `#ffffff`, pure black shadows, neutral grays in dark mode, steampunk clutter, inline SVGs, or real brand logos in Material Symbols.
