# THEME: Motion-Driven SaaS
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: animated, kinetic, scroll-driven, dynamic; 2020s modern SaaS aesthetic
- brand: invent a plausible kinetic SaaS product name and value proposition; realistic, specific English marketing copy; no lorem ipsum

## TOKENS
- light: bold, high-contrast primary colors suited to kinetic SaaS with CSS-only dynamic gradients; `--bg-primary` must NOT be pure `#FFFFFF` (use `#fefefe` or theme tint); full `:root` token set (`--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; header toggle (`aria-pressed`, `aria-label`, `localStorage`, fallback `prefers-color-scheme`)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal:350ms` (within 300-400ms spec), `--ease-standard`; `IntersectionObserver` scroll-reveal (`@keyframes scroll-reveal`, `translateY`/`translateX`, 80-120ms sibling stagger); Hero (and optional Final CTA) 3-5 parallax layers using `translate3d(...)` + `will-change:transform`; `scroll-behavior:smooth`; disable all transforms, parallax, and transitions under `prefers-reduced-motion:reduce`

## TYPOGRAPHY & ICONS
- fonts: modern geometric sans (e.g., `Inter` or `Poppins`) via Google Fonts `<link>`, bound to `--font-base`
- icons: Google Material Symbols only; chevron rotates on FAQ open/close; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: 300-400ms hover brightness/shadow transition; active `scale(0.97)`; `.btn-danger` distinct in both themes
- card: `--bg-secondary`, subtle borders, `--shadow-sm`; hover `translateY(-2px)` + elevation; `:focus-within` border highlight; CSS skeleton/shimmer animation
- other: semantic `<details>`/`<summary>` or ARIA accordion with CSS open/close transition and rotating Material chevron

## SECTIONS
- header: sticky nav with anchor links, theme toggle, mobile hamburger via Material Symbol
- hero: scroll-reveal + 3-5 CSS `translate3d` parallax layers
- features: 3 cards with staggered `IntersectionObserver` entrance reveals
- how_it_works: 3 steps with scroll-reveal
- testimonials: testimonial cards with scroll-reveal
- pricing: 3 tiers; recommended tier visually elevated (border, scale, or shadow) in both themes; full-state CTA per tier
- faq: accordion with `aria-live` feedback and rotating chevron
- cta: final CTA with smooth scroll, optional parallax, and `aria-live` form feedback
- footer: primary links + secondary links (About, Privacy, Terms, Contact), Material Symbol social links

## DO / DONT
- do: animate GPU-accelerated `transform`/`opacity` only; stagger sibling reveals 80-120ms; maintain one consistent naming convention (BEM or fixed utility set)
- dont: animate `top`, `left`, or `margin` for parallax or scroll; use pure `#FFFFFF` light background; use inline SVGs or local icon files
