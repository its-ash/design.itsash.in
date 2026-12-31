# THEME: Psychedelic 60s
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop / Summer of Love; 1960s counter-culture ("far out", "groovy", "turn on, tune in", flower power, Woodstock, kaleidoscopes); trippy, vibrant, free-form, swirling patterns, bold colors
- brand: invent one consistent themed English brand name used everywhere; zero lorem ipsum (`href="#"` permitted only for demo nav links)

## TOKENS
- light: "Day Trip" (`:root`); `--primary: #FF5F00` (Electric Orange); `--secondary: #FF1D8E` (Hot Pink); `--bg-primary: #FFF4D1` (Sunshine cream, not pure white); `--bg-secondary: #FEFEFE`; `--text-primary: #240046` (Deep violet-black); `--text-secondary: #5B2A86` (Royal purple); `--text-success: #1E7B1E`; `--text-error: #C0003C`; `--border-default: #E4D2F7`; `--border-error: #C0003C`; `--border-success: #1E7B1E`; `--accent-yellow: #FFD700`; `--accent-purple: #A020F0`; `--accent-blue: #4700A5`; `--accent-lime: #C2F700`; `#FFFFFF` reserved strictly for text on dark surfaces and gradient color stops
- dark: "Midnight Trip" (`.dark` + `@media (prefers-color-scheme: dark)`, mandatory override of source "No" dark mode; `localStorage` key `psychedelic-60s-theme`): `--bg-primary: #130028`; `--bg-secondary: #1F0940`; `--text-primary: #FEFEFE`; `--text-secondary: #D9B8FF`; `--text-success: #C2F700`; `--text-error: #FF4D6D`; `--border-default: #3A1A66`; `--border-error: #FF4D6D`; `--border-success: #C2F700`; `--primary`/`--secondary` stay `#FF5F00`/`#FF1D8E`
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(36,0,70,.12)`; `--shadow-md: 0 8px 24px rgba(36,0,70,.18)`; `--shadow-glow: 0 0 24px rgba(255,29,142,.45)`; `--spacing-gap: 1.5rem`; `--z-header: 900`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(.4,0,.2,1)`; `--ease-groovy: cubic-bezier(.68,-.55,.27,1.55)`; `@keyframes liquid-flow` (`10s infinite alternate`, `background-size: 400% 400%`); swirl rotation (`40-60s linear infinite`); optional slow hero wobble and bouncing scroll-cue; under `prefers-reduced-motion: reduce` disable `liquid-flow`, swirl rotations, shimmer, wobble, bounce, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Lobster', cursive`; `--font-base: 'Poppins', sans-serif` via Google Fonts `<link>` (`preconnect`, `font-display: swap`); Tailwind CSS (Play CDN or compiled `@layer components`, BEM component classes + Tailwind layout utilities only, no `dark:` variants)
- scale: display headings `--font-display` with `text-shadow: 2px 2px 0 #000000` (+ optional colored layer e.g. `4px 4px 0 var(--secondary)`); `transform: skew(3deg)` on hero `<h1>` and section eyebrow tags; body `--font-base` never skewed or filtered
- icons: Google Material Symbols Rounded only (`light_mode`, `dark_mode`, `menu`, `progress_activity`, `check`, `error`, `expand_more`, `close`, `bolt`, `palette`, `graphic_eq`, `format_quote`)

## COMPONENT OVERRIDES
- btn: `border: none`; `--radius-pill`; `.btn--primary` (blue-to-purple gradient, white text), `.btn--accent` (orange-to-pink gradient, black `#000` text), `.btn--ghost` (dark/gradient: `rgba(0,0,0,.55)` bg + `#FEFEFE`; light: `rgba(71,0,165,.08)` bg + `--text-primary`); hover `filter: brightness(1.1)` + `--shadow-glow`; `:focus-visible` `box-shadow: 0 0 0 3px var(--accent-yellow)`; `.is-loading` swaps label for spinning `progress_activity`
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; subtle `nth-child` ±1-2deg rotations straightening to `translateY(-2px)` + `--shadow-glow` on hover; `:focus-within` `--secondary` border; `.card--skeleton` shimmer sweep defined; flex `align-items: stretch` allowed for equal-height pricing/feature cards
- other: signature gradient `linear-gradient(45deg, #FF5F00, #FF1D8E, #C2F700, #A020F0, #FFD700, #FF5F00)`; swirl overlays (`repeating-conic-gradient` / `repeating-radial-gradient`) + paisley dots (`repeating-radial-gradient` <= 0.08 opacity), `aria-hidden="true"`, `pointer-events: none`; `filter: contrast(1.5) saturate(1.5)` strictly on decorative layers; `rgba(0,0,0,.4)` scrim or `--bg-secondary` behind body copy; wavy CSS gradient section dividers; email form uses box-shadow yellow focus ring, `check`/`error` icons, `aria-live="polite"`; optional confirmation/lightbox modal

## SECTIONS
- header: sticky (`--z-header`), `--bg-secondary`, `--shadow-sm`, Lobster wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), mobile `menu` dropdown (`--z-dropdown`, closes on link/Esc), theme toggle (`light_mode`/`dark_mode`, dynamic `aria-label` "Switch to Midnight Trip theme" / "Switch to Day Trip theme"), CTA
- hero: `min-height: 90vh`, liquid light show layers + `rgba(0,0,0,.4)` scrim, distorted `<h1>` (`skew(3deg)`, layered text-shadow), subheadline, `.btn--primary` "Start Your Trip" + `.btn--ghost` anchor to How It Works, bouncing scroll-cue icon
- features: `<h2>` + intro; 3 tilted cards with Material Symbols in gradient circles (`bolt`, `palette`, `graphic_eq`)
- how_it_works: 3 steps with oversized Lobster numerals (`01`/`02`/`03`), Material Symbol, title, copy, wavy dashed CSS connector (vertical/hidden on mobile)
- testimonials: 3 quote cards with `format_quote`, quote, gradient-circle initials avatar, author + role (e.g. festival organizer, vinyl collector)
- pricing: 3 cards with themed tier names (e.g. Hitchhiker / Flower Child / Cosmic Voyager); middle tier "Most Popular" text badge + elevation + accent border + `.btn--accent`; others `.btn--primary`; `check` icon feature lists
- faq: 5-6 themed Q&As, button triggers (`aria-expanded`, `aria-controls`), animated `grid-template-rows`/`max-height`, `expand_more` 180deg rotation
- cta: full-bleed liquid gradient + scrim, `<h2>`, email capture form simulating loading (`progress_activity`) -> success (`check` + toast at `--z-toast`) via timeout
- footer: deep violet surface in BOTH themes (dark bg -> light text), brand blurb, 2-3 secondary link groups (Explore, Company, Legal), Material Symbols social links, copyright

## DO / DONT
- do: enforce white text on blue/purple gradients and black `#000` text on orange/pink/lime/yellow gradients (4.5:1+); keep skew/rotation inside bounds from 320px up; set `html` background in CSS for both schemes to reduce FOUC; give `<section>` `aria-labelledby` and `scroll-margin-top`
- dont: use `#ffffff` for UI surfaces (use `#FEFEFE`), Tailwind `dark:` variants, emoji as icons, or `filter: contrast(1.5) saturate(1.5)` / `skew(3deg)` on body copy containers
