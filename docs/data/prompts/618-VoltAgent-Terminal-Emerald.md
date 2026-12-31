# THEME: VoltAgent Terminal Emerald
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 AI Agent Engineering; deep-space engineer's console on carbon-black canvas (`#050507`) with warm charcoal borders (`#3d3a39`), warm neutral grays (`#3d3a39`, `#8b949e`, `#b8b3b0`), and Emerald Signal Green (`#00d992`) as sole chromatic energy; code-first (`npm install` primary CTA); Dark Mode is `:root` default/primary, Light Mode secondary via `[data-theme="light"]`.
- brand: VoltAgent-inspired AI agent framework (`voltagent` wordmark + emerald block-cursor `<span>`, `@voltagent/core`); confident developer terminal voice in English; placeholders allowed only for unspecified data (e.g., testimonial company names).

## TOKENS
- dark: `:root` default + `<meta name="color-scheme" content="dark light">`; `--bg-primary:#050507` (Abyss Black); `--bg-secondary:#101010` (Carbon); `--primary:#00d992` (Signal Green); `--secondary:#2fd6a1` (Mint); `--text-primary:#f2f2f2` (Snow White); `--text-secondary:#b8b3b0` (Parchment); `--text-muted:#8b949e` (Steel); `--text-success:#00d992`; `--text-error:#ff5f56`; `--border-default:#3d3a39` (Warm Charcoal); `--border-error:#ff5f56`; `--border-success:#00d992`.
- light: `[data-theme="light"]` on `<html>` (`localStorage` key `voltagent-theme`, `prefers-color-scheme` fallback); `--bg-primary:#f4f2ef` (warm paper, never `#ffffff`, near-white `#fefefe`); `--bg-secondary:#fefefe`; `--primary:#007857` (darkened for AA text contrast); `--secondary:#00966b`; `--text-primary:#101010`; `--text-secondary:#4a4744`; `--text-success:#007857`; `--text-error:#b3261e`; `--border-default:#d9d5d1`; `--border-error:#b3261e`; `--border-success:#007857`; bright `#00d992` reserved for decorative glows/borders only in light mode.
- shape: `--radius-sm:6px` (buttons/inputs); `--radius-md:8px` (cards/terminal windows); `--radius-lg:14px` (large panels/modals); `--shadow-sm:0 2px 8px rgba(0,0,0,0.45)`; `--shadow-md:0 8px 24px rgba(0,0,0,0.55)`; `--shadow-dramatic:rgba(0,0,0,0.7) 0px 20px 60px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `@keyframes glow-pulse` (`0%,100%` `drop-shadow(0 0 2px var(--primary))` -> `50%` `drop-shadow(0 0 8px var(--primary))`, ~2.4s infinite cycle on hero keyword, primary CTA, live dot, "Most popular" badge); `prefers-reduced-motion: reduce` falls back to static `drop-shadow(0 0 4px var(--primary))` and disables scroll-reveal/smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: `--font-heading:system-ui, -apple-system, "Segoe UI", Roboto, sans-serif` (explicit theme exception); `--font-base:'Inter', system-ui, sans-serif` (Google Fonts 400/500/600); `--font-code:'JetBrains Mono', 'SFMono-Regular', Menlo, Consolas, monospace` (Google Fonts 400/500/600).
- scale: Hero H1 `clamp(2.5rem, 6vw, 3.75rem)` (60px), weight 400, line-height 1.0; section H2 `clamp(1.75rem, 4vw, 2.5rem)`, weight 400.
- icons: Google Material Symbols (Rounded); decorative CSS elements (terminal dots, cursor block) get `aria-hidden="true"`.

## COMPONENT OVERRIDES
- btn: BEM `.btn--primary` (`--primary` fill with `#050507` text, NEVER `#f2f2f2` which fails contrast on `#00d992`), `.btn--ghost` (transparent + `--border-default` + snow text), `.btn--danger`; `:focus-visible` `outline:2px solid var(--primary); outline-offset:2px`; copy button swaps to check icon + "Copied to clipboard" (~2s) via `aria-live`.
- card: `--bg-secondary`, `1px solid --border-default`, 8px radius, `--shadow-sm`; interactive hover `translateY(-2px)` + `--shadow-dramatic` + emerald border glow; `.card--featured` persistent emerald border + glow-pulse badge; `.skeleton` shimmer + empty state classes.
- other: Naming: strict BEM (`.hero__title`, `.card--featured`, `.btn--primary`, `.faq__trigger`) + Tailwind CDN (`https://cdn.tailwindcss.com`) for layout/spacing ONLY (arbitrary values like `text-[#00d992]` forbidden); `.terminal` chrome (carbon bg, warm charcoal border, 3 CSS `<span>` dots, filename tab, `$` prompt, `overflow-x:auto` on `pre` only, token classes `.tok-key`/`.tok-str`/`.tok-fn`/`.tok-comment` mapped to emerald/mint/parchment/steel); FAQ `<h3><button>` + `role="region"` via `grid-template-rows: 0fr -> 1fr` + 180deg chevron; CSS background texture: faint emerald radial gradient and/or 1px `--border-default` low-opacity grid lines + optional scanline overlay `<=4%` opacity; omit modal unless needed.

## SECTIONS
- header: Sticky backdrop blur, warm charcoal bottom border, `--z-dropdown`; `voltagent` wordmark + emerald block-cursor `<span>`, links (Features, How It Works, Pricing, FAQ) with `scroll-margin-top` on targets, GitHub link + Material Symbol, theme toggle (`aria-pressed` true when Dark active); mobile menu (`aria-expanded`).
- hero: 2-col desktop (stacked mobile); Left: pulsing-dot status badge ("v1.0 - stable"), H1 (60px / 400 / 1.0 leading) with one glow-wrapped keyword, subhead, CTA row (primary: `.terminal` install block `npm install @voltagent/core` with copy button; secondary: ghost "Read the docs"); Right: `.terminal` card with TypeScript `Agent`/`createTool` snippet (`@voltagent/core`).
- features: 1->3 col grid; 3 `.card`s each with Material Symbol in emerald-ringed square, H3, copy (type-safe agent APIs, built-in tools & memory, observability/tracing).
- how_it_works: 3 steps (`01 / 02 / 03` emerald mono numerals) connected by desktop border, vertical mobile (Install -> Define -> Deploy with inline code fragments).
- testimonials: 3 quote cards with initial-monogram avatars (emerald ring, carbon bg, mono initials), quote, name + role.
- pricing: 3 tiers (Free/Hobby, Pro featured with persistent emerald border + glow-pulse "Most popular" badge + `.btn--primary`, Team); Material `check` icons; optional accessible monthly/annual toggle (`aria-live` price announcement).
- faq: 5-6 Q&As (install requirements, framework support, pricing, self-hosting/data, licensing) via `grid-template-rows` accordion.
- cta: Centered large glow headline, supporting line, repeated `npm install @voltagent/core` copy block as primary CTA + `.input-group` email capture form.
- footer: Link groups (Product, Resources, Company/Legal), Material Symbol social links, copyright with current year (`href="#"` links require meaningful accessible names).

## DO / DONT
- do: Pair `#050507` text on emerald-filled buttons/badges; use darkened `#007857` for emerald text in Light mode; set `min-width:0` on flex children and confine `overflow-x:auto` to `pre`; include `theme-color` meta tags for both themes.
- dont: Never put `#f2f2f2` text on `#00d992`; never use `#ffffff` background in Light mode (`#f4f2ef`/`#fefefe` only); never use Tailwind arbitrary color/style utilities (`text-[#00d992]`); never gate initial content visibility on JS scroll-reveal.
