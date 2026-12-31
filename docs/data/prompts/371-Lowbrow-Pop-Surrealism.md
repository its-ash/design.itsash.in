# THEME: Lowbrow / Pop Surrealism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Late 20th century-present Lowbrow / Pop Surrealism; hyper-detailed cartoon-surrealist glossy airbrushed rendering, playful-yet-uncanny juxtapositions, candy-bright palette on dark muted ground, thick black kustom-kulture/hot-rod keylines (Robert Williams / Mark Ryden mood); carnival-barker sweetness with a wink of the uncanny.
- brand: Fictional **"Candy Crypt"** (pop-surrealist illustration studio and limited-run art print shop, Art & Illustration); English copy only; vanilla CSS only (no Tailwind/frameworks) commented by sections (tokens, base, components, sections, themes, utilities, reduced-motion); extend `.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`; BEM throughout.

## TOKENS
- light: `:root[data-theme="light"]` and `@media (prefers-color-scheme: light) { :root:not([data-theme]) }`; `--color-bg:#f6effd`; `--color-surface:#fefefe` (never `#ffffff`); `--color-surface-2:#ece2f7`; `--color-text:#17151f`; `--color-text-muted:#5d5377`; keep `--color-lineweight:#0e0c14`; keep candy fills (`--color-primary`, `--color-accent`, `--color-gold`) paired with `--color-lineweight` text; add ink variants for text/focus: `--color-primary-ink:#c9165f`, `--color-accent-ink:#0b7f8c`, `--color-gold-ink:#8a6200` (focus ring); lavender-to-cream radial `--bg-image` + softened glossy shadows.
- dark: Canonical `:root` default: `--color-bg:#17151f`; `--color-surface:#201c2c`; `--color-surface-2:#2c2740`; `--color-text:#f4eefc`; `--color-text-muted:#b8aed0`; `--color-primary:#ff5fa2`; `--color-accent:#4fd8e0`; `--color-gold:#ffcc33`; `--color-lineweight:#0e0c14`; `--color-success:#7ce8a4`; `--color-error:#ff7a7a`; aliases `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`; `--bg-image:radial-gradient(120% 90% at 80% -10%, #2c2740 0%, #17151f 55%, #0e0c14 100%)`.
- shape: `--radius-sm:6px`; `--radius-md:16px`; `--radius-lg:32px`; `--radius-pill:999px`; `--shadow-glossy:0 10px 30px rgba(255,95,162,0.25), 0 2px 0 var(--color-lineweight)`; `--shadow-glossy-sm:0 4px 14px rgba(79,216,224,0.25), 0 1px 0 var(--color-lineweight)`; `--candy-sheen:radial-gradient(60% 45% at 30% 20%, rgba(255,255,255,0.35), transparent 60%)`; `--keyline-outline:0 0 0 3px var(--color-lineweight)`; `--border-default:3px solid var(--color-lineweight)`; `--border-error:2px solid var(--color-error)`; `--border-success:2px solid var(--color-success)`; `--space-1:4px`..`--space-24:96px`; `--spacing-gap:var(--space-4)`; `--z-dropdown:100`; `--z-modal:500`; `--z-toast:900`.
- motion: `--ease-standard:cubic-bezier(0.34, 1.4, 0.3, 1)` (bouncy overshoot); `--transition-fast:150ms var(--ease-standard)`; `--transition-normal:300ms var(--ease-standard)`; gentle float on hero orbital badges disabled under reduced motion.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `Bungee` (400, `--font-display`, fallback `'Baloo 2', 'Arial Rounded MT Bold', sans-serif`) for display headings & buttons; `Baloo 2` (400;600;700;800) + `Nunito` (400;600;700) for `--font-sans` body; `--font-mono:ui-monospace, monospace`.
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; fluid `clamp()` on hero `<h1>`; max content width ~1200px.
- icons: Google Material Symbols Rounded (`dark_mode`/`light_mode`, `menu`, `skull`, `cake`, `auto_awesome`, `local_fire_department`, `brush`, `print`, `diamond`, `star`, `check_circle`, `expand_more`, `progress_activity`, `check`, `error`).

## COMPONENT OVERRIDES
- btn: Signature trio on raised buttons: `--candy-sheen` + `--keyline-outline` + glossy shadow; `.btn` ghost (`--color-surface-2`), `.btn--primary` (`--color-primary` pink + sheen + keyline + glossy shadow), `.btn--danger` (`--color-error` fill, `--color-lineweight` text, keyline); hover `translateY(-2px) scale(1.02)`; focus-visible `outline:3px solid var(--color-gold); outline-offset:3px` (`--color-gold-ink` in light); active `scale(0.97)`; `.is-loading` spinning `progress_activity` with locked `min-width`; `.btn--success`/`.btn--error` using `--color-success`/`--color-error` + lineweight text + `check`/`error`.
- card: Surface + `--candy-sheen` + `--keyline-outline` + glossy shadow + `--radius-lg`; hover `translateY(-2px)` + intensified shadow; focus-within gold keyline ring; `.card--featured` primary keyline ring + `--shadow-glossy` + `.badge` ("Cult Favorite"); `.skeleton` + `.empty-state` utilities.
- other: `.input` focus `0 0 0 3px var(--color-accent), var(--keyline-outline)`, `.input--valid` + `check_circle`, `.input--invalid` + `error`; `<details class="faq-item">` + `<summary>` with `expand_more` rotating 180deg and single-open enforcement in JS.

## SECTIONS
- header: Sticky `.nav` (`--z-dropdown`), `Bungee` wordmark "Candy Crypt" + candy `.badge` Material icon, links, theme toggle (`dark_mode`/`light_mode`), `.btn--primary` "Shop the Drop"; mobile `menu` panel.
- hero: 2-col flex; left `.badge` eyebrow ("New Drop: Sugar Skull Serenade - 50 prints"), `clamp()` `Bungee` `<h1>`, muted subhead, `.btn--primary` "Enter the Gallery" + `.btn` "See the Process"; right CSS surreal vignette (`aria-hidden`) with airbrushed radial glows, circular porcelain medallion (keyline + `--candy-sheen`) holding tinted `skull`, orbited by floating candy badges (`cake`, `auto_awesome`, `local_fire_department`).
- features: `<h2>` + 3 `.card`s in wrapping flex row with candy `.badge` icons (`brush`, `print`, `diamond`), `<h3>`, 2-3 sentences (hand-drawn weirdness, museum-grade giclee, numbered limited runs).
- how_it_works: 3 steps with `--color-gold` numbered badges (`01`/`02`/`03`), titles + copy, CSS dashed keyline connector (horizontal desktop, vertical mobile).
- testimonials: 3 `.card`s with circular candy initial avatar badge, quote, fictional name + role, 5 gold `star` icons (`aria-hidden`) + visually-hidden "Rated 5 out of 5".
- pricing: 3 `.card`s: "Sticker Fiend $9/mo", "Print Devotee $29/mo" (`.card--featured` + "Cult Favorite" `.badge` + `.btn--primary`), "Vault Keeper $79/mo"; `check_circle` feature lists.
- faq: 5-6 `<details class="faq-item">` disclosures (shipping, print quality, licensing, returns, commissions).
- cta: Full-width `.card` (sheen + keyline + glossy shadow), `<h2>`, 1-line copy, `.input-group` email form (loading -> "You're on the list. Welcome to the crypt.").
- footer: `--color-surface` with keyline top border; brand blurb, links (About, Licensing, Shipping & Returns, Privacy, Terms, Contact), Material Symbol social row with visually-hidden labels, current-year copyright.

## DO / DONT
- do: Combine `--candy-sheen` + `--keyline-outline` + glossy shadow on every raised surface; enforce single-open `<details>` FAQ in JS; keep `--color-lineweight:#0e0c14` in both themes and use `--color-*-ink` for light-mode text/focus.
- dont: Use Tailwind or CSS frameworks; use external images, photo placeholders, inline SVGs, or emoji icons; use `#ffffff` in light mode (`#fefefe` only).
