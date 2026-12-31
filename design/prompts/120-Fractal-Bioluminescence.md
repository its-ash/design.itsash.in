# THEME: Fractal Bioluminescence
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Organic Future; intricate, scientific, mesmerizing; fractal spirals, recursive geometry, glowing filaments, neon gradients over a near-black void
- brand: invent 1 coherent fictional real-time fractal rendering / generative bio-design engine ("grow living, algorithmic visuals from simple mathematical seeds"); original thematic English copy only; no lorem ipsum

## TOKENS
- light: NONE (dark-only mandate: omit light token set and theme toggle; explicitly neutralize `@media (prefers-color-scheme: light)` so design never renders light)
- dark: canonical `:root`; `--primary: #E040FB` (Electric Purple); `--secondary: #00E676` (Bio Green, doubles as success); `--tertiary: #2979FF` (Electric Blue, large text/icons/decoration only, never small body copy); `--deep-purple: #4A148C` (gradient depth & badge fills); `--bg-primary: #050005`; `--bg-secondary: #12031A`; `--bg-elevated: #1A0526` (deep-purple-tinted void elevations, never flat gray); `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.72)`; `--text-success: #00E676`; `--text-error: #FF5252`; `--border-default: rgba(255,255,255,0.12)`; `--border-glow: rgba(224,64,251,0.45)`; `--border-success: rgba(0,230,118,0.6)`; `--border-error: rgba(255,82,82,0.6)`; `--glow-primary`, `--glow-secondary`, `--glow-tertiary` layered box-shadows (e.g. `0 0 20px rgba(224,64,251,0.45), 0 0 60px rgba(224,64,251,0.15)`)
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` (deep purple/black with glow layers, never generic gray); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; slow ambient gradient drift (8-20s, `transform`/`background-position`/`opacity` only); disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `Montserrat` (weights 300, 400, 600, 800) bound to `--font-base`; technical seed `background-color: #050005; color: #FFFFFF; font-family: 'Montserrat', sans-serif;` via variables
- scale: weight `300` for body, `600` for headings/buttons, `800` for hero H1; fluid `clamp()` type and spacing from 320px up
- icons: Google Material Symbols (Rounded) inheriting `currentColor`; glyphs `functions`, `eco`, `bolt`, `star`, `check`, `error`, `progress_activity`; no inline SVGs, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#E040FB` -> `#2979FF` gradient + `--glow-primary`); `.btn--secondary` (transparent, `--border-glow`, glowing text); `.btn--danger` (`#FF5252`-based, defined even if unused); hover intensifies glow; `is-loading` (`aria-busy="true"`, `progress_activity` or CSS spinner); `is-success`/`is-error`
- card: `--bg-secondary`, `1px --border-default`, `--radius-lg`, `--shadow-sm`; hover `-2px` + `--shadow-md` + `--glow-*`; focus-within highlights `--border-glow`; `.card--featured` uses `--border-glow` gradient border (`padding-box`/`border-box` double-background), elevated glow, "Most Popular" `.badge`, slight scale; `.skeleton` shimmer for async regions (e.g. testimonial avatars) + `.empty-state`
- other: Tailwind CDN for layout/spacing/responsive utilities only (NO inline `tailwind.config` script, NO `<style type="text/tailwindcss">`); brand styling via `style.css` + BEM classes + `bg-[var(--...)]` arbitrary values; CSS-first fractal effects: layered `radial-gradient(circle, #E040FB 0%, transparent 70%)` via vars, `conic-gradient`/`repeating-conic-gradient` spirals, masked radial fades, nested pseudo-elements, fine `repeating-linear-gradient` filament/grid overlays

## SECTIONS
- header: sticky translucent `--bg-primary` with backdrop-blur + `--border-default` bottom edge; logo, anchor links (Features, How It Works, Testimonials, Pricing, FAQ) with hover glow-underline, primary CTA; mobile hamburger toggles dropdown at `--z-dropdown` (no theme toggle)
- hero: full-viewport centered flex column; eyebrow badge, Montserrat 800 H1 with `background-clip: text` gradient (`--primary` -> `--tertiary` -> `--secondary`), subheadline, `.btn--primary` + `.btn--secondary`, scroll cue; layered radial glow fields, spiral motif, subtle grid overlay; optional single `<canvas aria-hidden="true">` low-iteration Mandelbrot/Julia spiral (`requestAnimationFrame`, paused offscreen via `IntersectionObserver` and under reduced motion, CSS fallback complete without it)
- features: 3 `.card`s (1 col mobile -> 3 desktop); Material Symbol (`functions`, `eco`, `bolt`) inside glowing gradient ring, title, description
- how_it_works: 3 numbered steps (`01`/`02`/`03`) connected by glowing CSS pseudo-element filament line (horizontal desktop, vertical mobile); Material Symbol, title, description
- testimonials: 3 `.card`s with quote, `star` icon rating, gradient monogram circle avatar (no external images), name + role
- pricing: 3 `.card`s; middle `.card--featured` (`--border-glow` gradient border, elevated glow, "Most Popular" `.badge`, slight scale); plausible prices, `check` feature lists, CTAs (featured `.btn--primary`, others `.btn--secondary`)
- faq: 5-6 accordion items (pricing, technology, access); `<button>` + `aria-expanded`/`aria-controls`, rotating chevron, 1 item open at a time, `grid-template-rows: 0fr -> 1fr`
- cta: full-width glowing band (gradient border + radial glow), headline, subheadline, `.input-group` email capture + submit button cycling default -> loading -> success (`check` + `aria-live` confirmation; optional toast at `--z-toast`)
- footer: brand block (logo, tagline), 4 link columns (Product, Company, Resources, Legal), text social links or generic Material Symbols (no brand SVGs), dynamic year copyright, "Back to top" link

## DO / DONT
- do: keep surfaces deep-purple-tinted (`#12031A`, `#1A0526`); reference tokens via `var(--...)` everywhere; neutralize `prefers-color-scheme: light`
- dont: add a light palette, theme toggle, extra sections/modals beyond spec, external image assets, inline `tailwind.config`, or raw hex inside component rules; never use `#2979FF` for small body copy
