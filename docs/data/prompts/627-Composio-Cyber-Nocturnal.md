# THEME: Composio Cyber Nocturnal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Nocturnal Command Center; pitch-black canvas, bioluminescent cyan glows, brutalist hard-offset shadows, ultra-tight geometric headlines, JetBrains Mono technical accents
- brand: **Composio**, developer-tooling platform for building, connecting, and shipping AI agents with production-grade integrations & SDKs; nocturnal developer-terminal English copy (`//` or `>` mono eyebrows; translate non-English color labels like Preto/Branco/Cyan Elétrico to English)

## TOKENS
- dark: canonical default in `:root`: `--primary: #00ffff` (Electric Cyan, highest-signal moments only); `--secondary: #0089ff` (Signal Blue); `--accent: #0007cd` (Cobalt hard-offset shadow/deep fills); `--bg-primary: #0f0f0f` (Void Black); `--bg-secondary: #161616` (elevated surface); `--bg-void: #000000` (terminal/code blocks only); `--text-primary: #ffffff`; `--text-secondary: rgba(255,255,255,0.64)`; `--text-success: #00ff9d`; `--text-error: #ff5252`; `--border-default: rgba(255,255,255,0.10)`; `--border-subtle: rgba(255,255,255,0.04)`; `--border-strong: rgba(255,255,255,0.18)`; `--border-error`, `--border-success`; `--glow: rgba(0,255,255,0.12)`; `--glow-strong: rgba(0,255,255,0.25)`
- light: `[data-theme="light"]` day-walk variant (spec marks Not Recommended): canvas `#f2f2f0` (not plain white); surfaces `#fefefe`; text `#0f0f0f` / `rgba(15,15,15,0.64)`; borders `rgba(15,15,15,0.12)`; accent text switches to `#0089ff` (Signal Blue, since `#00ffff` fails light contrast); Cobalt hard-offset shadows preserved
- shape: `--radius-sm: 0px`; `--radius-md: 2px`; `--radius-lg: 4px` (nothing rounder than 4px); `--shadow-sm: 4px 4px 0 rgba(255,255,255,0.05)`; `--shadow-md: 4px 4px 0 #0007cd`; `--shadow-glow: 0 0 40px var(--glow)` (composable with hard offsets); `--spacing-gap: 1.5rem`; `--z-header: 80`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.2, 0.8, 0.2, 1)`; scroll-reveal fade + 8px rise once via IntersectionObserver (`prefers-reduced-motion` disables transforms, shimmer, scroll-reveals; keep/remove opacity fades <=150ms)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Space Grotesk', sans-serif` (sanctioned Google Fonts substitute for abcDiatype; `system-ui` forbidden); `--font-mono: 'JetBrains Mono', monospace`
- scale: headlines Space Grotesk 700, `line-height: 0.87` (ultra-tight), `letter-spacing: -0.02em`, hero `clamp(2.75rem, 8vw, 5.5rem)`; body `line-height: 1.6`
- icons: Google Material Symbols (Sharp variant, controlled via CSS `font-variation-settings`); pure CSS `>` prompt glyph in logo

## COMPONENT OVERRIDES
- btn: Space Grotesk 600, optional leading Material Symbol, sharp corners (`0px-4px`); `.btn--primary` `--primary` fill + `#0f0f0f` text + `--shadow-md` (`4px 4px 0 #0007cd`), hover gains `--shadow-glow` + `translate(-2px, -2px)` + `6px 6px` offset; `.btn--secondary` transparent + `--border-default` + `--text-primary`, hover strengthens border + subtle cyan tint; focus-visible 2px cyan outline + offset; `.is-loading` rotating `progress_activity` preserving min-width; `.btn--danger` distinct in both themes
- card: `--bg-secondary`, `--border-default`, sharp corners; hover `translateY(-2px)`, border -> `--border-strong`, shadow `4px 4px 0 rgba(0,255,255,0.25)` (cards earn color only on interaction)
- other: Tailwind Play CDN for structural layout utilities only (Tailwind color utilities like `text-cyan-400`/`bg-black` forbidden) + BEM classes in `style.css`; `.input-group` cyan focus ring, `--border-success` + check icon, `--border-error` + red helper + error icon; FAQ `<button aria-expanded aria-controls>` with `expand_more` rotating 180deg; pricing Monthly/Yearly segmented toggle (`aria-pressed`, `data-*` price swap + fade, JetBrains Mono savings label)

## SECTIONS
- header: sticky ~64px translucent `--bg-primary` + backdrop blur on scroll, `--border-subtle` bottom border; Space Grotesk 700 "Composio" + CSS `>` glyph; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; compact "Start building" primary CTA
- hero: full-viewport flex (row desktop, col mobile); left = JetBrains Mono eyebrow (`// SHIP AI AGENTS FASTER` style), `clamp(2.75rem, 8vw, 5.5rem)` `line-height: 0.87` headline, 1-sentence `--text-secondary` subcopy, dual CTAs (primary + ghost); right = terminal window (`#000000` `--bg-void`, `--border-default`, monochrome title-bar dots, JetBrains Mono Composio snippet with CSS syntax classes: cyan keys, white values, smoke comments); behind headline = radial cyan glow (`rgba(0,255,255,0.12)`) + optional grid/scanline <=4% opacity
- features: 3 cards (3 cols -> 1 col <=640px): Material icon (`hub`, `bolt`, `lock`), mono index (`01`/`02`/`03`), h3 title, 2-line description (unified integrations, auth/scopes, observability/logging)
- how_it_works: 3 steps (install SDK -> connect tools -> deploy agent); cyan mono indices (`01`/`02`/`03`), CSS `--border-default` connector line (horizontal desktop, vertical `border-left` mobile), title, short description
- testimonials: 3 quote cards; `format_quote` icon, quote, circular bordered avatar with `person` Material icon (no images), `--text-primary` name, JetBrains Mono `--text-secondary` role + company
- pricing: 3 tiers (Free `$0` / Pro `$29` / Enterprise `$99` monthly + yearly toggle; Pro renders first on mobile); Pro has cyan border, `MOST POPULAR` mono badge, `--shadow-md` Cobalt hard shadow, subtle scale/lift; Free ghost CTA, Pro primary CTA, Enterprise secondary CTA + contact link
- faq: 5-6 real questions (integrations, security, pricing, SDKs), h2 + mono eyebrow, animated `<button>` accordion
- cta: full-width band with radial cyan glow, ultra-tight h2, 1-line copy, inline email `.input-group` + primary button + `aria-live` feedback
- footer: top row = logo + 1-line desc, 3 link columns (`Product`, `Company`, `Resources`), Material Symbol social icons; `--border-subtle` divider; bottom row = `© 2025 Composio` + JetBrains Mono tagline ("built for the night shift" style); underline slide or color shift on hover/focus

## DO / DONT
- do: enforce cyan discipline (cyan ONLY on primary CTA, active toggle, focused input, hovered card shadow, badges, step numerals; rest monochrome); use hard-offset shadows (`4px 4px 0 #0007cd` and `4px 4px 0 rgba(0,255,255,0.25)`) and `#000000` strictly for terminal/code blocks
- dont: use `system-ui`, Tailwind color utilities, soft blurred shadows (except radial glow halo), radii >4px, emoji as icons, or `#00ffff` text on `[data-theme="light"]`
