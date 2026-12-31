# THEME: Mobile Device Innovation
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Sleek 2026+ Mobile AI era, Dark Tech & Cyber aesthetic; deep-space dark mood with Galactic Blue and Emerald Green glows, CSS 3D foldable device mockup, gold premium accent.
- brand: Fictional next-generation foldable smartphone brand and product; English user-facing copy; English/ASCII class names, CSS variables, and filenames.

## TOKENS
- dark: Default presentation mood; deep-space dark backgrounds paired with light text; `--primary:#1240AB` (Galactic Blue); `--secondary:#50C878` (Emerald Green); supporting `--lavender:#E6E6FA` (Lavender), `--gold:#FFD700` (Gold, premium pricing tier accent only), `--silver:#C0C0C0`, `--dark-gray:#333333`; subtle `box-shadow` glows in `#1240AB` and `#50C878`.
- light: Equally polished light mode; background `#fefefe` or `linear-gradient(to bottom, #F8F8F8, #fefefe)` (never pure `#ffffff`); dark text on light backgrounds; enforce contrast pairing in both themes.
- shape: `--radius-sm`, `--radius-md:15px` (default card radius), `--radius-lg`; `--shadow-sm`, `--shadow-md:0 5px 15px rgba(0,0,0,0.1)` plus galactic-blue/emerald glows.
- motion: `--spacing-gap`; `--transition-fast`; `--transition-normal:all 0.3s ease-in-out`; `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`; disable fold animations and glows under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter','Poppins',sans-serif` via Google Fonts `<link>` (replaces Helvetica/Arial stack with Google Font primary + sans-serif fallback).
- scale: Fluid responsive scale with clear display/heading/body contrast across breakpoints.
- icons: Google Material Symbols only; raw inline SVGs and local icon files forbidden.

## COMPONENT OVERRIDES
- btn: Primary Galactic Blue `#1240AB`, secondary Emerald `#50C878`; footer legal links and "Decline" style destructive/secondary CTAs visually distinct in both themes.
- card: `--radius-md` (`15px`), `--bg-secondary`, subtle borders + `--shadow-md`; hover `translateY(-2px)` with soft `#1240AB` Galactic Blue glow.
- other: `.fold-animation` CSS keyframe 3D `perspective() rotateY()` hinge motion on hero device; `.ai-camera-effect` CSS-only animated scanning reticle (gradient sweep + pulsing rings); 3D device mockups built with CSS transforms + layered gradients (no images required; if used, free/CDN-hosted only).

## SECTIONS
- header: Clean navigation bar + visible dark/light toggle (`aria-pressed`, `aria-label`).
- hero: Headline, subheadline, primary CTA, CSS 3D foldable device mockup featuring `.fold-animation` and `.ai-camera-effect`.
- features: 3 cards with Google Material Symbols icons, subtle borders, hover Galactic Blue glow.
- how_it_works: 3 numbered steps explaining foldable/AI flow.
- testimonials: 3 customer quotes with initials avatars (plus skeleton/empty state fallbacks).
- pricing: 3 tiers (Free/Basic, Pro, Premium with `#FFD700` Gold accent; optional monthly/annual toggle).
- faq: Accessible accordion (5-6 items) + optional FAQ search input.
- cta: Full-width Final CTA band with Galactic Blue/Emerald glow + optional newsletter signup input.
- footer: Secondary links (About, Privacy, Terms, Support, Social).

## DO / DONT
- do: Keep dark mode as default cyber mood while making light mode (`#fefefe` / `#F8F8F8`) equally polished; reserve `#FFD700` Gold for premium pricing tier; build `.fold-animation`, `.ai-camera-effect`, and 3D device mockups in CSS; disable animations/glows under `prefers-reduced-motion`.
- dont: No pure `#ffffff` light canvas; no raw inline SVGs or local icon files; no non-English/non-ASCII copy or identifiers; no color-only state indicators.
