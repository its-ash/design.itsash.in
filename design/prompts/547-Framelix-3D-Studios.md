# THEME: Framelix 3D Studios
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 creative 3D cinematic motion-design studio; multi-video sections, lavender `#A6A4FF` marquee banner, pure black `#000000` default dark look, theme-invariant `#EAEAEA` showcase stage, ticket icon, Inter typography
- brand: "Framelix 3D Studios"; English 3D motion/CGI/VFX copy; no lorem ipsum

## TOKENS
- light: `html.light` (`color-scheme: light`); `--bg-primary: #EAEAEA`; `--bg-secondary: #FEFEFE` (never `#ffffff`); `--text-primary: #000000`; `--text-secondary: #6B7280` (darken to `#4B5563` for body-size AA); `--text-success: #16A34A`; `--text-error: #DC2626`; `--border-default: rgba(0,0,0,0.14)`; `--btn-primary-bg: #000000`; `--btn-primary-text: #FFFFFF`; `--shadow-sm: 0 2px 10px rgba(0,0,0,0.08)`; `--shadow-md: 0 10px 30px rgba(0,0,0,0.12)`
- dark: `:root, html.dark` (default, `color-scheme: dark`); `--primary: #A6A4FF`; `--secondary: #EAEAEA`; `--bg-primary: #000000`; `--bg-secondary: #0D0D0D`; `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.6)`; `--text-success: #4ADE80`; `--text-error: #F87171`; `--border-default: rgba(255,255,255,0.14)`; `--border-success: #4ADE80`; `--border-error: #F87171`; `--btn-primary-bg: #A6A4FF`; `--btn-primary-text: #000000`; `--shadow-sm: 0 2px 10px rgba(0,0,0,0.4)`; `--shadow-md: 0 10px 30px rgba(0,0,0,0.5)`. Theme-invariant surfaces (never switch): marquee (`#A6A4FF` bg / `#000000` text) and showcase stage (`#EAEAEA` bg / `#000000` text). Persist choice in `localStorage` (`framelix-theme`) with `prefers-color-scheme` fallback
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--spacing-gap: 60px`; `--spacing-md: 24px`; `--spacing-sm: 12px`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`; showcase stage `border-radius: 0 0 40px 40px`; container `max-width: 1200px`, section pad ~96px desktop / 64px mobile
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--transition-slow: 800ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; Framer-Motion-style entrance (`opacity: 0; transform: translateY(28px)` -> visible `0.8s` `--ease-standard`, `0.12s` stagger on hero load & `IntersectionObserver` sections); marquee `20s linear infinite`; `prefers-reduced-motion` disables marquee, entrance transforms, smooth scroll, and pauses both videos via JS `matchMedia`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Inter (400-800) bound to `--font-base: 'Inter', 'Segoe UI', system-ui, sans-serif`; headlines Inter 700-800, tight letter-spacing; logo wordmark Inter 800 uppercase letter-spaced
- scale: fluid `clamp()` sizes
- icons: Google Material Symbols (Rounded); `.logo__mark` ticket icon MUST use `confirmation_number` with `filter: brightness(0) invert(1)` in dark mode and `filter: brightness(0)` in light mode (never plain `color`); `view_in_ar`, `movie`, `auto_awesome` (features), `format_quote`, `star` (testimonials), `check` (pricing), `expand_more` (FAQ), `dark_mode`, `light_mode`, `menu`, `progress_activity`, `asterisk` (marquee)

## COMPONENT OVERRIDES
- btn: Inter 600, `--radius-md`; `.btn--primary` (`--btn-primary-bg`/`--btn-primary-text`), `.btn--secondary` (ghost transparent + 1px `--border-default`), `.btn--danger` (distinct in both themes); "Buy Now" buttons wire click -> `.is-loading` (~1.2s) -> `.is-success` (check + "Added" + `aria-live`) -> auto-reset ~2.5s
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, focus-within border `--primary`; `.skeleton` shimmer on video wrappers until `canplay` (`aspect-ratio` reserved); no empty-state class
- other: custom CSS only (no Tailwind/Framer Motion; map `w-full`/`object-cover`/`brightness-0`/`invert` to custom BEM CSS); native `<details class="faq__item">` / `<summary>` FAQ with rotating `expand_more` (`[open]` -> 180deg); NO forms, newsletter inputs, or modals (out of scope)

## SECTIONS
- header: sticky translucent navbar (`backdrop-filter: blur(12px)`, below `--z-dropdown`); left logo (`.logo__mark` ticket + "FRAMELIX"); center `.nav__columns` (3 flex-columns x 2 anchor links each: Features/Process, Pricing/FAQ, Testimonials/Showcase); right theme toggle (`aria-pressed`) + `.btn--primary` "Buy Now"; `<768px` hamburger (`menu`) toggling `.nav__dropdown` at `--z-dropdown`
- hero: full-width showreel `<video class="hero__video" autoplay muted loop playsinline preload="auto">` (`width: 100%; height: auto; object-fit: cover`, commented working public sample MP4) + `.hero::after` bottom fade (`rgba(0,0,0,0.75)`); `.hero__overlay` bottom-aligned with 0.8s staggered fade+slide eyebrow ("FRAMELIX 3D STUDIOS - MOTION - CGI - VFX"), H1 ("We craft cinematic 3D worlds."), subline, "Explore Our Work" (`.btn--primary`) + "Buy Now" (`.btn--secondary`)
- extra (Marquee): `.marquee` (`#A6A4FF` bg, `#000000` text, theme-invariant, `overflow: hidden`), `.marquee__track` (`width: max-content`, 2 identical `.marquee__group`s with `gap: 60px; padding-inline-end: 60px`, 2nd `aria-hidden="true"`), `20s linear infinite` `translateX(0 -> -50%)`, Inter 700 uppercase ~0.08em tracking, separated by `asterisk`/`confirmation_number` ("3D MOTION DESIGN - CINEMATIC RENDERS - VFX & COMPOSITING - PRODUCT VISUALIZATION - FRAMELIX STUDIOS")
- features: 3 cards (3D Motion Design, Cinematic CGI Renders, VFX & Compositing) with lavender icon tiles
- how_it_works: 3 numbered steps (01 Brief & Concept, 02 Design & Animation, 03 Render & Delivery)
- extra (Showcase / "Shipping"): fixed `#EAEAEA` stage (`#000000` text, theme-invariant), `border-radius: 0 0 40px 40px`, centered square `width: min(800px, 100%); aspect-ratio: 1 / 1` looping 3D product-demo video (commented public sample MP4) + "Buy Now" CTA
- testimonials: 3 cards with `format_quote`, 5 `star` icons (rating also in text), lavender initials circle + black initials, name + role
- pricing: 3 tiers (Starter / Studio / Enterprise); middle `.card--featured` with 2px lavender border, "MOST POPULAR" badge (lavender bg, black text), higher elevation
- faq: 5-item `<details>` accordion (turnaround, revisions, deliverables, pricing, licensing)
- cta: large closing panel with "Buy Now" + "Explore" buttons
- footer: secondary link columns, social icons, copyright

## DO / DONT
- do: keep marquee (`#A6A4FF`/`#000`) and showcase stage (`#EAEAEA`/`#000`) theme-invariant; use `filter: brightness(0) invert(1)` (dark) / `brightness(0)` (light) on `.logo__mark`; darken light-mode `--text-secondary` to `#4B5563` for body AA; use working commented public MP4 sample URLs
- dont: add contact/newsletter forms or modals; load Tailwind or Framer Motion; use `#ffffff` in light mode; invent empty-state card classes
