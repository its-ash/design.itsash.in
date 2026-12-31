# THEME: Degraded Colorful / Vibrant Gradient
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Vibrant Infographic; high-key luminous bright lighting in light mode, glowing gradients on near-black in dark mode; rainbow-spectrum transitions, glossy sheen overlays, soft blurred color-bleed radial blobs, animated color flows, color-coded sections
- brand: Invent fictional gradient/color design platform (e.g., "ChromaFlow" or "Prism"); energetic contemporary English copy; no lorem ipsum

## TOKENS
- light: `--primary:#9400D3` (violet lead); `--secondary:#4B0082` (indigo); `--bg-primary:#fefefe` (never `#ffffff` for page bg); `--bg-secondary:#F6F4FB` (light tint); `--text-primary:#222222`; `--text-secondary:#55555E`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `#FFFFFF` allowed ONLY for card surfaces, glossy sheen layers, and button fills paired with `#222222` text; spectrum tokens (decorative/borders/glows only): `--spectrum-red:#FF0000`, `--spectrum-orange:#FF7F00`, `--spectrum-yellow:#FFFF00`, `--spectrum-green:#00FF00`, `--spectrum-blue:#0000FF`, `--spectrum-indigo:#4B0082`, `--spectrum-violet:#9400D3`; text-safe light variants (e.g. `--spectrum-yellow-text:#8A6D00`, `--spectrum-green-text:#047857`, `--spectrum-orange-text:#B45309`); gradients: `--gradient-rainbow` (`135deg`), `--gradient-features` (Blue->Indigo), `--gradient-steps` (Green->Blue), `--gradient-testimonials` (Orange->Red), `--gradient-pricing` (Indigo->Violet), `--gradient-faq` (Yellow->Orange), `--gradient-cta` (rainbow), `--gloss-overlay` (translucent white sheen)
- dark: near-black canvas (e.g. `#0C0C14`), light text (e.g. `#F4F4F8`), brightened text-safe spectrum variants (e.g. `--spectrum-yellow-text:#FFE066`, `--spectrum-blue-text:#748FFC`), brighter gradient-text stop ranges, glowing gradients against dark bg
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--shadow-glow` (colored soft glow), `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `@keyframes gradient-shift` (`0%{0% 50%} 50%{100% 50%} 100%{0% 50%}`) on `background-size:200% 200%`+ continuously on Hero & CTA; static `filter:saturate(1.2)` (never animated on large surfaces); `IntersectionObserver` scroll-triggered entrance reveals; animate only `transform`, `opacity`, `background-position`; disable `gradient-shift`/morphing/smooth-scroll and make reveals instant under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Sora'` or `'Poppins'`; `--font-base:'Inter'`
- scale: gradient text (`background-clip:text; -webkit-background-clip:text; color:transparent`) ONLY on large display headings (`h1` and section headings >=`2rem`) with >=3:1 stop contrast (red->violet on light, brighter stops on dark); solid `--text-primary` for body copy
- icons: Google Material Symbols exclusively (`expand_more`, `check`, etc.); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (gradient with >=4.5:1 label contrast at every stop via stop-range selection or scrim), `.btn--secondary` (outline), `.btn--ghost`
- card: `.card` + modifiers; `--bg-secondary`, subtle border, `--gloss-overlay` sheen, color-coded gradient accent (top border or icon badge) per section
- other: Tailwind CSS allowed ONLY compiled behind BEM classes via `@apply` (HTML carries BEM only, e.g. `.hero__title`, `.pricing-card__feature-list`) or clean custom CSS with `@layer`; color-coded section scoping via `--section-gradient` and `--section-accent`; optional confirmation modal if implemented

## SECTIONS
- header: sticky (`scroll-padding-top`); gradient-text logo, anchor links, theme toggle, primary CTA; mobile hamburger (`aria-expanded`/`aria-controls`, closes on `Esc`/link click, `--z-dropdown`)
- hero: full rainbow animated gradient (`gradient-shift`), oversized `background-size`, soft blurred color-bleed radial blobs, high-key lighting; gradient-text `h1`; subheadline; primary gradient + secondary outline CTAs; optional infographic stats strip (big numbers + Material icons); staggered entrance reveals
- features: color-coded Blue->Indigo (`--gradient-features`); 3 cards with gradient Material icon badge, title, description
- how_it_works: color-coded Green->Blue (`--gradient-steps`); infographic style; 3 numbered gradient step markers, pure-CSS connecting gradient line (stacks vertically on mobile), icon + title + text
- testimonials: color-coded Orange->Red (`--gradient-testimonials`); 3 cards with quote, 5-star Material rating (`aria-label` "Rated 5 out of 5 stars"), gradient-circle initials avatar, name, role
- pricing: color-coded Indigo->Violet (`--gradient-pricing`); 3 tiers; middle "Most Popular" with gradient border/glow and elevated styling; `check` icons + CTA; optional keyboard-operable monthly/yearly switch (`aria-checked`)
- faq: color-coded Yellow->Orange (`--gradient-faq`); 5-6 accordion items (`<button>` + rotating `expand_more` + CSS `grid-template-rows`)
- cta: full-spectrum gradient panel + `--gloss-overlay`; headline, copy, email `.input-group` -> loading -> success/error (`aria-live`)
- footer: dark surface with light text in light mode; subtle animated spectrum top border; Product/Company/Resources link groups; Material Symbol social icons; dynamic year copyright; small gradient-text brand mark

## DO / DONT
- do: use text-safe darkened/brightened spectrum tokens for text, meaningful icons, and focus rings; scope section colors via `--section-gradient` / `--section-accent`
- dont: never apply gradient text to body copy or headings <2rem; never use raw `#FFFF00`/`#00FF00` for text/icons; never animate `filter:saturate(1.2)` on large surfaces
