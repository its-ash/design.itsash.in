# THEME: FUSE: Shell Designer
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital Glassmorphism; browser-based design studio for shell/terminal prompts; precise, translucent, quietly celebratory studio feel; aurora backgrounds + restrained firework spark accents; keywords: firework, shell, studio, glass, translucent, gradient, blur
- brand: FUSE; browser-based studio to design shell prompts (segments, colors, gradients, glyphs) in live preview and export ready-to-run configs (zsh, bash, fish, PowerShell, starship); confident, technical, studio-grade English copy (no exclamation overload); footer social links as text only (GitHub, X, Discord), never brand SVGs

## TOKENS
- light: DEFAULT in `:root`; `--primary`: `#0a1020`, `--primary-contrast`: `#e8eef8`; `--secondary`: `#6a82a8` (icons/large display/decorative only); `--bg-primary`: `#e8eef8` (never `#ffffff`), `--bg-secondary`: `#d8e2f0`, `--bg-elevated`: `#fefefe`; `--text-primary`: `#060a14`, `--text-secondary`: `#4d6180` (AA); `--text-success`: `#1a7f4b`, `--text-error`: `#b3261e`; `--border-default`: `rgba(106,130,168,.35)`, `--border-error`: `#b3261e`, `--border-success`: `#1a7f4b`; `--glass-bg`: `rgba(255,255,255,.45)`, `--glass-bg-strong`: `rgba(255,255,255,.62)`, `--glass-border`: `rgba(255,255,255,.65)`; `--gradient-accent`: `linear-gradient(135deg,#6a82a8,#0a1020)`
- dark: `.dark` on `<html>` (precedence) & `@media (prefers-color-scheme: dark)`; `--primary`: `#d8e2f0`, `--primary-contrast`: `#060a14`; `--secondary`: `#6a82a8`; `--bg-primary`: `#060a14`, `--bg-secondary`: `#0c1424`, `--bg-elevated`: `#0a1020`; `--text-primary`: `#e8eef8`, `--text-secondary`: `#a9bdd8`; `--text-success`: `#6fd39a`, `--text-error`: `#ff8f8a`; `--border-default`: `rgba(216,226,240,.16)`, `--border-error`: `#ff8f8a`, `--border-success`: `#6fd39a`; `--glass-bg`: `rgba(255,255,255,.06)`, `--glass-bg-strong`: `rgba(255,255,255,.10)`, `--glass-border`: `rgba(255,255,255,.14)`; `--gradient-accent`: `linear-gradient(135deg,#a9bdd8,#6a82a8)`
- shape: `--radius-sm`: `8px`, `--radius-md`: `16px`, `--radius-lg`: `24px`, `--radius-xl`: `32px`; `--shadow-sm`, `--shadow-md`, `--shadow-glass` (soft ambient per theme); `--spacing-gap`: `1.5rem` (section rhythm 96-128px desktop, 64px mobile); two-tier glass (`backdrop-filter: blur(18px) saturate(160%)`, 1px inner border, soft top-edge highlight; `@supports not (backdrop-filter)` ~0.9 opacity fallback)
- motion: `--transition-fast`: `150ms`, `--transition-normal`: `300ms`, `--ease-standard`: `cubic-bezier(.4,0,.2,1)`; `--z-dropdown`: `100`, `--z-nav`: `200`, `--z-modal`: `1000`, `--z-toast`: `1100`; drifting aurora orbs + twinkling CSS radial firework sparks (disabled under `prefers-reduced-motion`); optional `.is-visible` scroll reveal

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Space Grotesk (`--font-display`), Inter (`--font-base`), JetBrains Mono (`--font-mono` for all shell/code snippets)
- scale: fluid sizing; gradient text on one hero `<h1>` word
- icons: Google Material Symbols Rounded (`flare`, `tune`, `gradient`, `rocket_launch`, `light_mode`, `dark_mode`, `progress`, `check_circle`, `error`, `close`, `menu`, `star`, `check`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg + `--primary-contrast` text + subtle glass sheen), `.btn--secondary` (`--glass-bg` + `--glass-border`), `.btn--ghost`, `.btn--danger`; `:focus-visible` ring from `--secondary`; `.is-loading` rotates `progress` icon
- card: `.glass-card` (`flex: 1 1 300px` in `flex-wrap` rows, not CSS grid); hover `translateY(-2px)` + shadow shift + `filter: saturate()/brightness()` shifts; `.skeleton` shimmer keyframes
- other: clean hand-written custom CSS with commented TOC (no frameworks); fixed gradient bg (`--bg-primary` -> `--bg-secondary`) + 3-4 blurred `#6a82a8`/navy aurora orbs + pure-CSS radial spark bursts (`aria-hidden="true"`); `.modal` demo overlay

## SECTIONS
- header: sticky glass nav; "FUSE" Space Grotesk wordmark + `flare` icon; anchor links (Features, How It Works, Pricing, FAQ); theme toggle; compact "Get started" `.btn--primary`; mobile `menu`/`close` glass dropdown
- hero: 2-col flex (stacks mobile); left: eyebrow chip ("Shell design studio"), `<h1>` ("Design a shell that sparks.") with 1 gradient word, subcopy, CTAs ("Start designing free" + "Watch the demo" modal trigger), 3-stat strip; right: `.glass-card--strong` terminal mockup (window chrome dots `aria-hidden`, JetBrains Mono styled prompt `user@host`, path, git branch, floating glass swatch chip); aurora orbs + firework sparks behind
- features: 3 `.glass-card`s with glass icon tile, title, copy, "Learn more" arrow link: Live prompt studio (`tune`), Gradient engine (`gradient`), One-click export (`rocket_launch` for zsh, bash, fish, PowerShell, starship)
- how_it_works: 3-step stepper (mono numerals 01-03 + connecting gradient line; vertical mobile): Pick base theme -> Design in studio -> Export & install with one command
- testimonials: 3 glass quote cards; gradient initial circle avatars (no external images), name, role, quote, `star` row with `aria-label` rating
- pricing: 3 glass tiers: Spark (Free), Fuse Pro (featured: "Most popular" badge, `--gradient-accent` border, elevated shadow, `.btn--primary`), Atelier Studio (teams); `check` lists + footnote
- faq: 5-6 button accordion items (`max-height` transition): shell compatibility, install, licensing, PowerShell, free limits, cancellation
- cta: full-width glass panel over intensified aurora + sparks; headline, subcopy, inline email `.input-group` + submit (`.is-invalid` -> `.is-loading` + `.skeleton` -> `.is-success`), small print
- footer: brand block (logo + 1-liner), 3 cols (Product, Resources, Company), bottom bar with copyright, Privacy/Terms/Status, text social links (GitHub, X, Discord)

## DO / DONT
- do: keep card rows `display: flex; flex-wrap: wrap` (`flex: 1 1 300px`); limit stacked blur layers for performance; keep `.glass-card` fallback at ~0.9 opacity when `backdrop-filter` unsupported
- dont: use `#6a82a8` for body copy (use `--text-secondary`); apply CSS `filter` where contrast is required; use `#ffffff` as page bg; use brand SVGs in footer or frameworks/utility soup
