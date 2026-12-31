# THEME: Deep Learning High-Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber; high-tech, dark, professional, futuristic, powerful, precise; era: 2026+ AI dominance; AI, deep learning, accelerated computing, neural networks, data science
- brand: invent a fictional AI/deep-learning acceleration platform (e.g., "NeuraCore"); realistic English copy with benefit-led headlines, named testimonials with roles, concrete prices, real FAQ questions; no lorem ipsum

## TOKENS
- light: NONE (client-specified dark-only theme; no light palette, no `prefers-color-scheme: light` branch, and no theme toggle required)
- dark: canonical palette directly on `:root`: `--primary: #76B900` (Vibrant Green); `--secondary: #00BFFF` (Electric Blue); `--bg-primary: #1A1A1A` (Deep Black); `--bg-secondary: #2A2A2A` (Charcoal); `--text-primary: #FFFFFF` (Pure White); `--text-secondary: #BDBDBD` (Light Gray); `--text-success: #6EFA5F` (Circuit Green); `--text-error: #FF5252`; `--border-default: #4A4A4A` (Cold Gray); `--border-success: #6EFA5F`; `--border-error: #FF5252`; `--glow-primary: rgba(118, 185, 0, 0.3)`; `--glow-secondary: rgba(0, 191, 255, 0.25)`; `--shadow-inset: inset 0 0 15px rgba(0, 0, 0, 0.5)`; `--accent-bar: 3px solid #76B900`; primary green buttons MUST pair with dark text `#1A1A1A` (never white-on-green)
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.4)`; `--shadow-md: 0 10px 30px rgba(0, 0, 0, 0.55)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes data-flow` (`10s linear infinite` moving green->blue pulse); `perspective: 1500px` on card containers with subtle `rotateX`/`rotateY` hover tilt on feature & pricing cards; `IntersectionObserver` `.is-visible` scroll reveals; `prefers-reduced-motion: reduce` disables data-flow, WebGL motion (single static frame), card tilt, and scroll reveals

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` + `preconnect`: `--font-display: 'Space Grotesk', sans-serif`; `--font-base: 'Inter', sans-serif`; `--font-mono: 'Roboto Mono', monospace`
- scale: fluid `clamp()` sizing; uppercase, letter-spaced `Roboto Mono` for eyebrows, labels, stats, prices, step numbers, terminal text; `text-shadow: 0 0 8px var(--glow-primary)` on hero accent word and mono eyebrows
- icons: Google Material Symbols (Outlined) only (`hub`, `memory`, `bolt`, `speed`, `analytics`, `check`, `close`, `arrow_forward`, `expand_more`); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#76B900` bg, `#1A1A1A` text, green glow); `.btn--secondary` (transparent, green border/text); `.btn--ghost` (text link + arrow icon); no destructive action required (if added, use `--text-error` distinct on dark)
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + glow border + 3D tilt (`perspective: 1500px`); focus-within border highlight; NO skeleton or empty-state placeholders (all card content is static)
- other: clean custom CSS organized with `@layer (tokens, base, layout, components, utilities)` + BEM exclusively; terminal-style panels use `box-shadow: var(--shadow-inset)` and `border-left: var(--accent-bar)`; reusable section header pattern (mono eyebrow + H2 + subcopy); vanilla WebGL `<canvas>` renderer with static CSS gradient + node grid fallback

## SECTIONS
- header: slim sticky bar (`z-index: var(--z-dropdown)`), wordmark + Material icon logo, anchor nav (Features, How It Works, Pricing, FAQ), primary CTA; gains `backdrop-filter: blur()` + bottom border on scroll; no theme toggle
- hero: full-viewport flex column; background `<canvas aria-hidden="true">` running vanilla WebGL neural-network graph (layered nodes, edges, green/blue pulses, slow drift; pauses when tab hidden or hero off-screen; static frame on reduced motion); mono eyebrow with green glow, Space Grotesk H1 with gradient/glow accent word, subheadline, dual CTAs, mono stats strip (e.g., "120 PFLOPS · 99.99% uptime · 50M+ inferences/day")
- features: 3 cards; reusable section header; glowing Material Symbol chip, title, description; 3D hover tilt
- how_it_works: 3 steps with mono `01`/`02`/`03` badges, icon, title, description, joined by `animation: data-flow 10s linear infinite` green->blue connector line; vertical stack on mobile
- testimonials: 3 quote cards; quote, CSS initials-avatar circle, name, mono role/company; one card visually highlighted
- pricing: 3 tiers; tier name, mono price, `check` icon feature list, full-state CTA; middle tier `.card--featured` with "Most Popular" badge, glowing green border, slight elevation/scale
- faq: 5-6 realistic questions in single-open accordion (`aria-expanded`, `aria-controls`, `role="region"`, `aria-labelledby`, CSS transition, `expand_more` rotating 180deg)
- cta: full-width band with subtle green->blue radial glow, headline, `novalidate` email form (loading -> simulated confirmation), secondary button
- footer: brand blurb, 2-3 secondary link columns (Product, Company, Resources), legal line, mono tagline, copyright; social presence as text links or generic Material icons (no SVG brand logos)

## DO / DONT
- do: enforce dark-only `:root` tokens; pair `#76B900` primary buttons with `#1A1A1A` dark text; throttle/pause WebGL off-screen/hidden and supply static CSS fallback; organize CSS with `@layer`
- dont: add a light-mode palette or theme toggle; place white text on `#76B900`; add unused skeleton/empty card placeholders; flood sections with harsh neon or use inline SVGs
