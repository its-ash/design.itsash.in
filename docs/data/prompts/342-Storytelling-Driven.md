# THEME: Storytelling-Driven
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS brand journey; chapter-structured arc (Hero=hook, Features=excitement, How It Works=calm to confidence, Testimonials=trust, Pricing=clarity, FAQ=calm, Final CTA=invitation/success, Footer=epilogue); scroll reveals, rAF parallax backgrounds, timeline progression, morphing transitional gradients.
- brand: Invent one coherent fictional B2B SaaS brand with a warm, human, story-centric product concept; English copy throughout with consistent second-person "you" framing; no lorem ipsum; `href="#"` allowed only for unspecified link targets.

## TOKENS
- light: warm paper `--bg-primary` (never `#ffffff`; use `#fefefe` where near-white needed); base tokens (`--primary`, `--secondary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`); per-chapter accents (`--accent-hero` warm sunrise coral/orange, `--accent-features` amber, `--accent-how` teal, `--accent-testimonials` violet, `--accent-pricing` indigo, `--accent-faq` green/teal, `--accent-cta` success); gradients (`--gradient-hero`, `--gradient-cta`, `--gradient-transition`).
- dark: all base, per-chapter `--accent-*`, and `--gradient-*` tokens defined for dark mode; light/dark contrast pairing enforced on every chapter accent; >=4.5:1 text contrast over gradients in both modes.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `scroll-snap-type: y proximity` (never `mandatory`) with `scroll-snap-align: start` on chapters + `scroll-padding-top` for sticky header; `.reveal` IntersectionObserver (`threshold: 0.15`, unobserves on fire) + CSS `nth-child` stagger; rAF-throttled transform-only parallax; slow border-radius blob keyframes and hue-shifting chapter dividers; `prefers-reduced-motion` disables parallax, scroll-snap, morphing keyframes, and makes reveals instant.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`/`@import`; `--font-display` characterful display serif (e.g., Fraunces or Playfair Display); `--font-base` clean sans (e.g., Inter or Plus Jakarta Sans).
- scale: deliberately varied narrative scale; oversized display headlines; pull-quote-scale testimonials; small uppercase chapter kickers (`Chapter 03 - The Journey` in section `--accent-*`).
- icons: Google Material Symbols (Rounded) exclusively; `light_mode`/`dark_mode` toggle, hero `arrow_downward`, FAQ `expand_more`, testimonials filled/outlined `star`, pricing `check`, footer social icons.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-ghost`, `.btn-danger` (distinct in both themes).
- card: `.card` with `--bg-secondary`, subtle borders, hover `translateY(-2px)` + shadow shift, `:focus-within` border highlight, CSS shimmer skeleton, empty state fallback.
- other: chapter kicker (`Chapter NN - Label` in section accent); vertical timeline with CSS connecting line, numbered nodes, scroll-progress fill, node pulse on reveal; BEM (`block__element--modifier`) + `.is-visible`/`.is-open`/`.is-active`.

## SECTIONS
- header: slim sticky flex bar, backdrop blur, `--font-display` wordmark, chapter anchor links, theme toggle, mobile hamburger (`aria-expanded`, closes on `Esc`/link click).
- hero: Chapter 01; full-viewport flex column, staggered headline reveal on load, emotional subheadline, primary + ghost CTAs, 2-3 parallax gradient blob layers, bouncing `arrow_downward` scroll cue.
- features: Chapter 02; 3 cards with tinted Material icon chips (hover bounce/rotate), story copy, "learn more" link, staggered scroll reveals.
- how_it_works: Chapter 03; 3-step vertical timeline with numbered nodes `01`-`03`, scroll-progress line fill, alternating text/visual rows; visuals are CSS-composed narrative art (layered gradients + large Material Symbols, animated on reveal; zero external images).
- testimonials: Chapter 04; 3 quote cards with oversized decorative quote glyphs, gradient initials avatars, name + role, filled/outlined `star` ratings (never color-only).
- pricing: Chapter 05; monthly/annual toggle (`role="switch"`, `aria-checked`, `aria-live` announcement); 3 tiers, middle "Most Popular" (badge + elevation, not color-only), `check` feature lists, primary CTA on featured tier, secondary elsewhere.
- faq: Chapter 06; 5-6 accordion items, calm accent, generous spacing, rotating `expand_more`.
- cta: Chapter 07; full-bleed `--gradient-cta` climax, big narrative headline, email capture form (loading -> success button states), secondary "talk to us" link.
- footer: Epilogue; brand blurb, 3-4 secondary link columns, Material Symbol social icons, dynamic copyright year, back-to-top link.

## DO / DONT
- do: use runtime JS transforms/custom properties only for parallax and timeline progress; enforce contrast pairing on every chapter accent and gradient in both modes.
- dont: use pure `#ffffff` bg; use `scroll-snap-type: y mandatory`; use inline CSS stagger delays (`nth-child` CSS only); use external images in How It Works visuals; use raw inline SVGs or local icon files.
