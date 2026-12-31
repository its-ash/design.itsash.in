# THEME: NEON BONSAI (a living tree instrument)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary Dark Tech & Cyber with biophilic warmth; living organism of light; dark glass surfaces, neon cyan glow, organic branch motifs, frosted translucency; keywords: synth, bonsai, audio, music, glass, translucent, gradient, blur, glow
- brand: NEON BONSAI; generative audio instrument (digitally cultivated bonsai composing evolving synth music as it grows; plant sonic seed, watch growth, prune branches to sculpt ambient soundscape); original English copy; no brand logos or SVGs

## TOKENS
- light: alternate theme via `html.theme-light`; frost-tinted backgrounds (`#fefefe` near-white, `#eaf4fa` family; never `#ffffff`); `--text-primary`: `#050608`; deep-cyan darkened accents for WCAG AA; softened glow
- dark: DEFAULT in `:root`; `--bg-primary`: `#050608`; `--bg-secondary`: `#0d141b` (glass surfaces derive from it, e.g. `rgba(13,20,27,.55)`); `--primary`: `#9be8ff` (ice cyan); `--secondary`: `#4dd8ff` (electric cyan); `--text-primary`: `#cfe9f5`; `--text-secondary`: muted frost (~`#8fb3c6`, AA on `--bg-primary`); `--border-default`: `rgba(155,232,255,.18)`; `--glow-sm` / `--glow-md` from `#4dd8ff`/`#9be8ff` at low alpha
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`, `--glow-sm`, `--glow-md`; `--spacing-gap`; glass-surface token set (`backdrop-filter: blur(14px-20px)`, translucent fill, 1px cyan hairline border, subtle inner highlight)
- motion: `--transition-fast`: ~`.15s`; `--transition-normal`: ~`.3s`; `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; slow breathing glow animation on hero tree (disabled under `prefers-reduced-motion`); optional IntersectionObserver `.in-view` scroll reveal

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Space Grotesk (500, 700 -> `--font-display`) + Inter (400, 600 -> `--font-base`)
- scale: fluid `clamp()` sizing; restrained `text-shadow` on hero display text; `background-clip` gradient text on key words
- icons: Google Material Symbols Rounded (`light_mode`, `dark_mode`, `progress`, `close`, `format_quote`, `star`, `check`, `expand_more`); inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: `.btn--primary` cyan gradient fill, `#050608` text, glow shadow (click -> ~1s loading -> success demo); `.btn--secondary` glass (translucent fill + cyan hairline border); `.btn--danger` distinct red in both themes; `.is-loading` uses CSS border spinner or pulsing `progress` icon
- card: `.card` glass base (`backdrop-filter: blur(16px) saturate(140%)`, translucent `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-md`); hover `translateY(-2px)` + intensified glow + brightened border; `.skeleton` shimmer + `.card--empty`
- other: clean custom CSS in `style.css` organized via `@layer` (tokens, base, layout, components, utilities); mandatory aurora radial-gradient orbs with `blur`/`saturate` filters; preview modal on "Hear it grow" (`rgba(5,6,8,.7)` blurred backdrop, simulated loading skeleton/spinner + feedback area)

## SECTIONS
- header: sticky glass; "NEON BONSAI" wordmark + glowing leaf-dot accent; anchor links (Features, How It Works, Pricing, FAQ); theme toggle (`light_mode`/`dark_mode`); "Start Growing" `.btn--primary`; <=768px hamburger panel at `--z-dropdown`
- hero: full-viewport; blurred aurora orbs behind; pure-CSS glowing bonsai tree centerpiece (layered gradients, pseudo-elements, rotated branch elements, glowing leaf dots; no images, no SVG; breathing glow); glass "Open Beta" badge; H1 (living tree that plays itself) with 1 gradient-clipped keyword; sonic-seed subcopy; primary CTA "Plant your first tree" (loading->success demo) + glass secondary CTA "Hear it grow" (opens modal); scroll cue
- features: 3 glass cards ("Generative Growth Engine", "Photosynth Synthesis", "Prune to Compose"); glowing icon tile, H3, 2-line copy, hover lift + glow
- how_it_works: 3 steps (01 Plant: sonic seed; 02 Grow: tree & score evolve daily; 03 Prune & Harvest: sculpt branches, export stems); numbered gradient markers + connecting gradient line (horizontal desktop, vertical mobile)
- testimonials: 3 glass cards (film composer, ambient producer, sound designer; invented names/roles); gradient circle initial avatars (no external images); `format_quote` accent; `star` icons + text rating
- pricing: 3 tiers: Seedling (Free, 1 tree, core engine), Bonsai ($12/mo, featured: "Most Popular" glass badge, gradient border, elevated scale/glow, 5 trees, all synth packs, stem export, `.btn--primary`), Ancient Tree ($29/mo, unlimited trees, grove collab, DAW plugin, API); `check` lists; non-featured `.btn--secondary`
- faq: 5-6 native `<details>`/`<summary>` glass rows; `expand_more` chevron rotates 180deg open; on-theme Qs (music theory required?, pruning effect?, DAW export?, stop watering -> tree goes dormant & score saved)
- cta: large glass panel with aurora glow; H2 "Grow your sound from a seed."; email `.input-group` + `.btn--primary` "Get early access" + privacy microcopy
- footer: brand block + 1-line tagline; 3 cols (Product, Resources, Company); community links as text or generic Material icons (no brand SVGs); dynamic year copyright; microcopy "All sound is grown locally in your browser."

## DO / DONT
- do: default to dark `:root` + `.theme-light` toggle (`localStorage` -> `prefers-color-scheme` -> dark); craft bonsai silhouette & aurora orbs in pure CSS; disable breathing glow, particles, and transforms under `prefers-reduced-motion`
- dont: use images or SVGs for hero bonsai, icons, or footer community marks; use `#ffffff` in light mode; nest inline styles or extra script tags
