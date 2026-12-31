# THEME: Soft Maximalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Controlled chaos, bold typography, scroll-reactive layered animation, 2025-2026 Gen-Z energy; energetic youth-focused English copy
- brand: Original Gen-Z English headlines, labels, microcopy; no lorem ipsum or real brand trademarks

## TOKENS
- light: Base Black `#0A0A0A`; Off-White `#FAFAFA` / `#fefefe` (never pure `#FFFFFF`); Warm Gray `#2D2D2D`; pops: Magenta `#FF2D6F`, Yellow `#FFE600`, Electric Blue `#3D5AFE`, Lime `#76FF03` (1 pop/section); vars `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; pair light bg + dark text and dark bg + light text
- dark: Invert surface/text pairings; adjust pop token values as needed so all 4 pops retain contrast in both modes
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `400ms cubic-bezier(0.16, 1, 0.3, 1)` (400-600ms range); `scroll-behavior: smooth`; `IntersectionObserver` + `animation-timeline: scroll()` (reveal, parallax, rotate/scale-on-scroll); `mix-blend-mode: difference` / `exclusion` overlaps; `position: sticky` layered transitions

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display` (`Archivo Black`, `Anton`, or `Space Grotesk` 800/900); `--font-base` (`Inter` or `Roboto`)
- scale: Headlines `clamp(3rem, 10vw, 8rem)`, weight `800-900`, up to ~80% vw with negative margins/full-bleed; body `>=16px`
- icons: Google Material Symbols only (no inline SVGs or local icon files)

## COMPONENT OVERRIDES
- btn: Maximalist hover `scale(1.05) rotate(-1deg)` + brightness/shadow shift; active `scale(0.97)`; distinct `.btn-danger` in both modes
- card: `--bg-secondary`, subtle border, `--shadow-*`; hover `translateY(-2px)` or theme scale/rotate
- other: FAQ `<details>`/`<summary>` or ARIA disclosure with 400-600ms CSS open/close transition; CTA email capture; optional FAQ search

## SECTIONS
- header: Working anchor nav + theme toggle
- hero: Oversized margin-breaking headline, scroll-reactive layered/blend-mode visuals, 1 pop accent
- features: 3 cards on `--bg-secondary`, 1 pop accent
- how_it_works: 3 steps, scroll-reactive/sticky layering, 1 pop accent
- testimonials: Testimonial cards, 1 pop accent
- pricing: 3 tier cards, 1 pop accent
- faq: Accordion (400-600ms transition) + optional search, 1 pop accent
- cta: Final CTA + email capture form, 1 pop accent
- footer: Secondary links

## DO / DONT
- do: Assign 1 pop color boldly per section (bg block, oversized word, or CTA) against base; keep readable flow despite chaos; show visible state feedback on every interaction; disable parallax, blend-mode flicker, and transforms under `prefers-reduced-motion: reduce`
- dont: Combine multiple pop colors in one section; default light mode to pure white; use inline SVGs, local icons, or placeholder copy
