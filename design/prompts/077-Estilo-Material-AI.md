# THEME: Estilo Material AI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glass & Soft UI fused with Material Design for a generative AI platform; Clean, Vibrant, User-Friendly; soft elevation, subtle glassmorphism, rounded corners, gentle gradients
- brand: Generative AI platform; all user-facing copy in realistic English (no lorem ipsum)

## TOKENS
- light: `--primary:#4285F4`; `--secondary:#EA4335`; `--accent-yellow:#FBBC05`; `--accent-green:#34A853`; `--accent-cyan:#00BCD4`; `--bg-primary:#fefefe` / `#F8F9FA` (never pure `#ffffff`); `--bg-secondary`; `--text-primary`; `--text-secondary`; `--text-success`; `--text-error`; `--border-default`; `--border-error`; `--border-success`; `--glass-bg:rgba(255,255,255,0.65)`; `--glass-blur:blur(14px)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` persisted); dark bg tokens paired w/ light text tokens across all Material accents and glass surfaces
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:24px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast:0.2s`; `--transition-normal:0.3s`; `--ease-standard:ease-in-out`; `.material-ripple-effect` on buttons; `.ai-loading-animation` animated gradient/pulse orb (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base` bound to **Roboto** (body) and **Poppins** or **Roboto** (headings) via Google Fonts
- scale: clean Material typographic scale, fluid responsive sizing
- icons: Google Material Symbols (`dark_mode`, `light_mode`, close, state icons); no inline SVGs, local icon files, or emojis

## COMPONENT OVERRIDES
- btn: `.btn-primary` uses `linear-gradient(to right, #4285F4, #34A853)` w/ subtle Material shadow; `.btn-secondary` & `.btn-danger` distinct in both themes; `.material-ripple-effect` encouraged
- card: glass surface (`--glass-bg` + `--glass-blur`), soft border, `--radius-lg`, `--shadow-sm`
- other: `.ai-loading-animation` pulse orb in Hero & CTA loading states; abstract data illustrations built purely w/ CSS gradients/shapes (no image assets required); plain CSS or Tailwind `@layer`/`@apply` mapped back to tokens

## SECTIONS
- header: sticky w/ Material Symbols `dark_mode`/`light_mode` theme toggle (`aria-pressed`, `aria-label`)
- hero: headline, subheadline, `.ai-loading-animation` animated gradient/pulse orb, CSS gradient/shape abstract data illustration, primary gradient CTA
- features: 3 glass cards
- how_it_works: 3 steps
- testimonials: 3 glass testimonial cards w/ names & roles
- pricing: 3 glass tiers w/ feature lists and highlighted "Popular" tier
- faq: 5+ Q&As in CSS-animated accordion (`aria-expanded`, `aria-hidden`)
- cta: final CTA w/ `.input-group` (or footer form) and loading pulse
- footer: secondary links + optional contact/newsletter form

## DO / DONT
- do: enforce light/dark contrast pairing across all Material hues; include `.ai-loading-animation` and CSS-only abstract data visuals; keep BEM naming consistent (`.hero__title`, `.pricing-card__feature`)
- dont: never use pure `#ffffff` as page background (use `#fefefe` / `#F8F9FA`); never use image assets where CSS gradient/shape illustrations belong; never leave shimmer, pulse orb, or spinners active under `prefers-reduced-motion`
