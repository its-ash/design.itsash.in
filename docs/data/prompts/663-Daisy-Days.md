# THEME: Daisy Days
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: illustrated, cheerful, pastel, hand-drawn 2020s-modern landing page; cream paper with bold 3px ink outlines, chunky 6px offset hard shadows, scattered hand-drawn daisy/star/rainbow accents
- brand: "Daisy Days"; cheerful, wholesome English copy; BEM exclusively; Tailwind Play CDN or `@layer`/`@apply` permitted for structural layout only (no hardcoded colors in utilities)

## TOKENS
- light: `--primary:#7ECDC0` (turquoise), `--secondary:#F7C8D4` (soft pink), `--bg-primary:#F5F0E6` (cream), `--bg-secondary:#FEFEFE` (never `#ffffff`), `--text-primary:#2D2D2D`, `--text-secondary:#5F574B`, `--text-success:#1F7A5C`, `--text-error:#C7463F`, `--border-default:#2D2D2D`, `--border-success:#1F7A5C`, `--border-error:#C7463F`; extras: `--ink:#2D2D2D`, `--pastel-butter:#FDE68A`, `--pastel-mint:#A8E6CF`, `--pastel-lavender:#D4A5E8`, `--pastel-peach:#FFCBA4`, `--border-ink:3px solid var(--ink)`, `--shadow-chunky:6px 6px 0 var(--shadow-color)`
- dark: "Daisy Night" (mandatory override of source "None") via `.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary:#2B2536`, `--bg-secondary:#372F45`, `--text-primary:#F5F0E6`, `--text-secondary:#BFB3C9`, `--ink:#F5F0E6` (chalk-style outlines), `--shadow-color:#14101F`, `--text-success:#7BD8B0`, `--text-error:#F58E88`; pastel accent tokens stay unchanged and pastel fills keep `#2D2D2D` ink text in BOTH themes
- shape: `--radius-sm:8px`, `--radius-md:12px`, `--radius-lg:24px`, `--shadow-sm`, `--shadow-md`, `--shadow-chunky:6px 6px 0 var(--shadow-color)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`
- motion: `--transition-fast:200ms`, `--transition-normal:300ms`, `--ease-standard`, `--ease-bouncy:cubic-bezier(0.34, 1.56, 0.64, 1)` (playful click feedback); `prefers-reduced-motion` disables transforms, shimmer, bounce

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect` + `display=swap`: `--font-display:'Fredoka One'` (hero H1, section headings, buttons, prices); `--font-base:'Quicksand'` (body)
- scale: fluid `clamp()` sizing across 640/768/1024px breakpoints
- icons: Google Material Symbols for all functional icons (`check`, `star`, `expand_more`, `close`, `light_mode`, `dark_mode`, `progress`, `check_circle`, `error`, feature/social icons); EXCEPTION: inline SVG permitted EXCLUSIVELY for decorative hand-drawn daisy/star/rainbow artwork (`aria-hidden="true"`, `focusable="false"`, no text, never functional)

## COMPONENT OVERRIDES
- btn: Fredoka One label, `var(--border-ink)`, `--radius-md`, `--shadow-chunky`; variants `.btn--primary` (turquoise fill, ink text), `.btn--secondary` (pink fill), `.btn--butter`, `.btn--ghost` (transparent, ink border), `.btn--danger` (error-red fill, cream text, ink border, distinct in both themes); hover `scale(1.03)` + `8px 8px` shadow (200ms); focus-visible `3px solid var(--pastel-lavender)` offset `3px`; active `translate(3px, 3px) scale(0.97)` + `3px 3px 0 var(--shadow-color)` (`--ease-bouncy`)
- card: `--bg-secondary`, `var(--border-ink)`, `--radius-lg`, `--shadow-chunky`, `--spacing-gap` pad; pastel tints `.card--butter`, `.card--mint`, `.card--lavender`, `.card--peach` (always `#2D2D2D` text); hover `translateY(-4px)` (`scale(1.03)` on icon badges) + shadow growth (200ms); focus-within border `var(--primary)` + turquoise shadow tint; `.card--skeleton` shimmer + fixed `min-height`; `.card--empty` large Material icon + guidance text
- other: `.input-group` `var(--border-ink)`, `--radius-md`, Quicksand text, `min-height:44px`, focused `3px var(--primary)` outline + offset; decorative SVGs clipped by `position:relative` parent

## SECTIONS
- header: nav + mobile menu (`aria-expanded`, `aria-controls`), theme toggle (`light_mode`/`dark_mode`), flex rows collapse to col on small viewports
- hero: large fluid Fredoka One H1, Quicksand subcopy, dual CTAs (`.btn--primary` + `.btn--ghost`), hand-drawn SVG rainbow/daisy cluster decorations (never overlap text)
- features: 3 `.card`s (butter/mint/lavender) in flex-wrap row -> col; pastel circular icon badge (Material Symbol), Fredoka One H3, Quicksand body
- how_it_works: 3 steps (row -> col); numbered Fredoka One badges ("1", "2", "3") in pastel circles with ink borders; CSS pseudo-element dashed ink connector line (rotates vertical on mobile)
- testimonials: 3 quote `.card`s with pastel avatar circles (ink initials), quote, name + role, 5-star Material `star` rating (butter color with ink outline effect, visible in both themes)
- pricing: 3 tier cards; middle `.card--featured` (butter fill, "Most Popular" badge, `translateY(-8px)` lift on desktop, `.btn--primary`; others `.btn--ghost`), Fredoka One prices, Material `check` feature lists
- faq: semantic `<details>`/`<summary>` or `button` (`aria-expanded`/`aria-controls`), Material `expand_more` rotating 180deg, CSS-animated expansion
- cta: full-width soft low-contrast pastel rainbow gradient band (ink text preserved), big Fredoka One H2, newsletter `.input-group` + `.btn--primary`
- footer: `--bg-secondary` or ink-bordered band, flex row -> stacked cols, secondary links (About, Help, Privacy, Terms, Contact), Material social icons, copyright line
- extra: scattered `aria-hidden` hand-drawn SVG daisies/stars near section edges

## DO / DONT
- do: pair every light/pastel fill with `#2D2D2D` ink text in BOTH modes; ship `.card--skeleton`, `.card--empty`, and `.btn--danger`
- dont: use `#ffffff`; use inline SVGs as functional icons; allow decorative SVGs to obscure text or cause horizontal scroll; switch pastel button/card text to cream in dark mode
