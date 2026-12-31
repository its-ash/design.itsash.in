# THEME: Biopunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: organic sci-fi / retrofuturism (1990s-present); wet organic textures, flesh & fungus atmosphere (*The Thing*, *Scorn*, *Annihilation* without literal gore), bio-luminescence, veins, membranes, genetic/lab motifs; surfaces read as living tissue, not hard UI chrome
- brand: one consistent fictional synthetic-biology / living-materials / bio-computing platform; English copy (source had PT notes); monospace uppercase micro-labels (`// SPECIMEN 042`, `SEQ-07`, `CULTURE-READY`) and lab vocabulary (culture, colony, strain, incubate, substrate, membrane); no emojis

## TOKENS
- light: `:root` default "pale sterile agar" (`color-scheme: light`); `--bg-primary:#e9f2ea` (never `#ffffff`; `#fefefe` only if required); `--bg-secondary:#dcebe0`; `--bg-elevated:#cfe3d6`; `--membrane:#c6dfcd`; `--border-default:#4f8a68`; `--primary:#0b7a43` (legible text/icons/borders); `--primary-bright:#39ff8c` (bioluminescent fills only, always paired with `--text-on-primary`); `--text-on-primary:#06180f`; `--secondary:#8f1cae` (darkened helix-violet); `--accent:var(--secondary)`; `--text-primary:#0a1410`; `--text-secondary:#3f6050`; `--text-success:#0b7a43`; `--text-error:#c2183f`; `--border-success:rgba(11,122,67,.55)`; `--border-error:rgba(194,24,63,.55)`; `--shadow-sm:0 0 10px rgba(11,122,67,.20)`; `--shadow-md:0 0 22px rgba(11,122,67,.25)`; `--shadow-lg:0 0 40px rgba(11,122,67,.30)`; `--vein-texture:radial-gradient(circle at 30% 20%, rgba(11,122,67,.10) 0%, transparent 35%), radial-gradient(circle at 75% 70%, rgba(143,28,174,.08) 0%, transparent 40%)`; `--glow-border:1px solid rgba(11,122,67,.45)`
- dark: canonical Biopunk via `@media (prefers-color-scheme: dark) { :root:not(.light) }` + `:root.dark` (`color-scheme: dark`); `--bg-primary:#0a1410`; `--bg-secondary:#10201a`; `--bg-elevated:#16291f`; `--membrane:#1f3d2c`; `--border-default:#2f6b4c`; `--primary:#39ff8c`; `--primary-bright:#39ff8c`; `--text-on-primary:#06180f`; `--secondary:#d63bff`; `--accent:var(--secondary)`; `--text-primary:#e6f5ea`; `--text-secondary:#9fc9ac`; `--text-success:#39ff8c`; `--text-error:#ff5c7a`; `--border-success:rgba(57,255,140,.55)`; `--border-error:rgba(255,92,122,.55)`; `--shadow-sm:0 0 10px rgba(57,255,140,.25)`; `--shadow-md:0 0 22px rgba(57,255,140,.30)`; `--shadow-lg:0 0 40px rgba(57,255,140,.35)`; `--vein-texture:radial-gradient(circle at 30% 20%, rgba(57,255,140,.12) 0%, transparent 35%), radial-gradient(circle at 75% 70%, rgba(214,59,255,.10) 0%, transparent 40%)`; `--glow-border:1px solid rgba(57,255,140,.5)`
- shape: organic blob radii (`--radius-sm:40% 60% 55% 45% / 45% 40% 60% 55%`, `--radius-md:60% 40% 55% 45% / 50% 55% 45% 50%`, `--radius-lg:55% 45% 60% 40% / 45% 55% 40% 60%`, `--radius-pill:999px`); `--spacing-gap:24px`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px`; `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; ambient slow bioluminescent breathing keyframe on hero organism glow intensity

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'Space Grotesk', 'IBM Plex Sans', system-ui, sans-serif` (400/500/600/700 + 400/500); `--font-display:'Space Grotesk', 'IBM Plex Mono', sans-serif`; `--font-mono:'IBM Plex Mono', ui-monospace, monospace` (400/500)
- scale: `--text-xs:.75rem`; `--text-sm:.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`
- icons: Google Material Symbols Rounded; recommended glyphs: `biotech`, `science`, `genetics`, `hub`, `bolt`, `sensors`, `cycle`, `grain`, `water_drop`, `check_circle`, `error`, `expand_more`, `menu`, `close`, `dark_mode`, `light_mode`, `mail`, `person`, `arrow_forward`, `verified`, `workspace_premium`, `shield`, `lock`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn` uses `--radius-md` blob, `--bg-elevated`, `--glow-border`, `--shadow-sm`, padding `--space-3 --space-6`, font 600; `.btn--primary` uses `--primary-bright` fill + `--text-on-primary`; `.btn--secondary` uses `--membrane` + `--glow-border`; `.btn--danger` defined in CSS (even if unused); hover escalates glow (`--shadow-md`) + brightness; focus-visible `outline:2px solid var(--primary); outline-offset:2px`; active `scale(0.97)` (overrides `translateY(0)`); `.btn--loading` overlays `progress_activity`
- card: `.card` uses `background: var(--vein-texture), var(--bg-secondary)`, `--glow-border`, `--radius-lg` blob, `--shadow-md`, padding `--space-6`; hover escalates glow to `--shadow-lg` + `translateY(-2px)`; focus-within brightens border to `var(--primary)`
- other: vanilla CSS only (no Tailwind), BEM; signature combo (blob radius + bioluminescent glow shadow + `--vein-texture`) applied to nav, buttons, cards, inputs, badges; `.input` uses `--radius-sm` blob + `--glow-border`; FAQ accordion uses `<h3><button class="faq__question">` + `expand_more` + `role="region"` panel; no modals in scope

## SECTIONS
- header: sticky `.nav` at `--z-dropdown`, surface bg, glow bottom border, `--shadow-sm`; icon + brand mark, anchor links, `.theme-toggle`, primary CTA; collapses <768px via `.nav__toggle` (`menu`/`close`)
- hero: `.badge`, `.section__eyebrow` mono micro-label, `--font-display` `<h1>`, subcopy, `.btn--primary` + `.btn--secondary`; pure-CSS `.hero__visual` organism (`aria-hidden="true"`): layered blobs with `--vein-texture`, concentric petri-dish rings, slow breathing glow keyframe; no images
- features: 3 `.card`s with Material Symbol inside membrane-blob icon chip, title, 1-2 sentence copy
- how_it_works: 3 steps numbered `01/02/03` in `--font-mono`, connected by CSS gradient "vein" line (vertical stack on mobile), icon + short copy
- testimonials: 3 `.card`s (`<figure>`/`<blockquote>`/`<figcaption>`), membrane-blob avatar chip (`person` icon or initials), `--text-primary` name, `--text-secondary` role
- pricing: 3 `.pricing-card`s (e.g., *Spore*, *Colony* [featured], *Ecosystem*); `--font-mono` prices, `check_circle` feature lists; featured `.pricing-card--featured` has "Recommended" badge, `--primary` border, `--shadow-lg`, `.btn--primary`; others use default `.btn`
- faq: 4-6 accordion items (containment/safety, integration, ethics, support) per `faq__question` spec
- cta: full-width membrane panel (`--vein-texture` + `--membrane`), headline + email capture form (invalid -> `.input--error` + live error; valid -> `.btn--loading` ~1s -> `.btn--success` + confirmation)
- footer: brand + tagline, `<nav aria-label="Footer">` columns (Product, Company, Resources, Legal), mono micro-label flavor text, copyright

## DO / DONT
- do: apply irregular organic blob radii + bioluminescent glow shadows + vein texture to nav, buttons, cards, inputs, badges; pair `--primary-bright` fills with `--text-on-primary`; define `.btn--danger`
- dont: never use geometric corners on major surfaces or dark drop shadows (glows only); never use `#ffffff` in light mode; no literal gore; no emojis; no Tailwind; no modals
