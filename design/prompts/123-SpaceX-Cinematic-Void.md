# THEME: SpaceX Cinematic Void
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cinematic, void, industrial, universal uppercase, positive tracking, ghost buttons, full-viewport photography, spectral white, aerospace stencil, zero shadows; 2024-2026 Aerospace Engineering; terse declarative mission-control voice (no exclamation marks).
- brand: fictional commercial launch-services company (suggested: "AETHER DYNAMICS"); never use SpaceX name, logo, or assets; English copy (translate any Portuguese source copy).

## TOKENS
- light: none (dark-only mode; `<meta name="color-scheme" content="dark">` + `color-scheme: dark`; mirror palette in `:root`, `.dark`, `@media (prefers-color-scheme: dark)`; omit light palette and theme toggle).
- dark: `--primary: #f0f0fa` (Spectral White); `--secondary: rgba(240,240,250,0.10)` (Ghost Surface); `--bg-primary: #000000` (Spatial Black); `--bg-secondary: #000000` (no lifted surfaces); `--text-primary: #f0f0fa`; `--text-secondary: rgba(240,240,250,0.72)`; `--text-success: #57e389`; `--text-error: #ff5c5c`; `--border-default: rgba(240,240,250,0.35)` (Ghost Border); `--border-error: rgba(255,92,92,0.60)`; `--border-success: rgba(87,227,137,0.60)`; `--overlay: rgba(0,0,0,0.50)`; `--white-100: #fefefe` (never `#ffffff`).
- shape: `--radius-sm: 0`; `--radius-md: 0`; `--radius-lg: 32px` (reserved for ghost button ONLY); `--shadow-sm: none`; `--shadow-md: none` (`box-shadow` forbidden site-wide; focus uses `outline`); `--spacing-gap: 2rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; `.scene__content` max-width 1200px, inline padding `clamp(1.25rem, 5vw, 4rem)`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; scroll reveal via IntersectionObserver (16px rise + fade); scroll cue pulse; `prefers-reduced-motion: reduce` disables all animations, pulses, reveals, and smooth scrolling.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-base: 'Barlow', Arial, Verdana, sans-serif` (weights 400/500/700; DIN-heritage substitute for D-DIN); author copy in sentence case in HTML and apply `text-transform: uppercase` via CSS only; hand-authored layered CSS in `style.css` (no Tailwind CDN; BEM naming only).
- scale: `--tracking-display: 0.96px`; `--tracking-nav: 1.17px`; `--tracking-body: 0.96px`; `--leading-display: 1.00`; `--leading-body: 1.60`; hero `h1` `clamp(40px, 6vw, 48px)` / 700 / line-height 1.00 / tracking 0.96px (48px ceiling); section `h2` 32px/700; item titles 20px/700; body 17px/400 / line-height 1.60 / tracking 0.96px; nav, buttons, labels, eyebrows 12-14px / 500-700 / tracking 1.17px.
- icons: Google Material Symbols Outlined via Google Fonts (`menu`, `close`, `arrow_forward`, `progress_activity`, `rocket_launch`, `schedule`, `public`, `check`, `expand_more`, `check_circle`, `error`); no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn-ghost` is the ONLY button style; bg `var(--secondary)`, `1px solid var(--border-default)`, `border-radius: var(--radius-lg)` (32px), padding `0.75rem 2rem`, uppercase, tracking 1.17px; hover bg `rgba(240,240,250,0.20)`, border `rgba(240,240,250,0.60)`; focus-visible `outline: 2px solid var(--text-primary); outline-offset: 3px`; active `scale(0.97)`; `.btn-ghost--loading` rotating `progress_activity` or CSS ring; `.btn-ghost--danger` defined with error tokens for future destructive actions (unused on page).
- card: zero cards, zero filled containers, zero shadows, zero rounded surfaces; render as flat borderless text columns with 1px hairlines only.
- other:
  - scene: `.scene` (`min-height: 100vh`/`100svh`, `#000000` fallback bg, `background-size: cover`, `background-position: center`, `scroll-margin-top: 80px`); `.scene::before` gradient scrim from `var(--overlay)` stronger toward bottom, content at `z-index: 1`; photography declared in `style.css` scene modifiers (hotlink dark high-res Unsplash/Pexels aerospace stock: night launch, engine test, Earth from orbit, starfield).
  - input: `.form-group` (Final CTA); transparent bg, `1px solid var(--border-default)`, radius 0, spectral text, uppercase, >=48px height, placeholder `--text-secondary`; focus 2px spectral outline ring; valid `--border-success` + `check_circle`; invalid `--border-error` + `error` + inline status (`aria-invalid`, `aria-describedby`).
  - toast: optional `.toast` bottom-center, `#000000` bg, 1px `var(--border-default)`, radius 0, uppercase 13px, `--z-toast`, `role="status"`, auto-dismiss ~4s, `close` icon button.
  - omitted: no modals, skeletons, or empty states.

## SECTIONS
- header: fixed (`--z-dropdown`); brand wordmark left, anchor nav (CAPABILITIES / PROTOCOL / TRANSMISSIONS / TIERS / BRIEFING), compact ghost CTA "RESERVE" right; scroll >8px toggles `var(--overlay)` bg + 1px bottom hairline; mobile (<768px) `menu`/`close` opens fixed full-screen black flex-column overlay with focus trap, Esc close, scroll lock.
- hero: Scene 01; full-viewport night-launch photo, bottom-anchored content; eyebrow ("COMMERCIAL LAUNCH SERVICES - LOW EARTH ORBIT AND BEYOND"), single `h1` (<=8 words), 1 support sentence (`--text-secondary`), ghost button "RESERVE YOUR LAUNCH" + `arrow_forward`, scroll cue ("SCROLL" + thin vertical pulsing hairline).
- features: Scene 02; 3 flat borderless text columns (no cards/bg/shadow/radius), 1px top hairline (`var(--border-default)`) only; Material Symbol (`rocket_launch`, `schedule`, `public`), 20px title, 2-line description; non-interactive.
- how_it_works: Scene 03; eyebrow "02 / PROTOCOL" + headline; 3 flat columns with oversized stencil numerals "01 / 02 / 03" (display font, reduced opacity), title, description; joined by 1px horizontal hairlines desktop / vertical hairline mobile; non-interactive.
- testimonials: Scene 04; eyebrow "03 / TRANSMISSIONS"; 3 flat text blocks (no quote card backgrounds); quote 24px/500, attribution (name + role) 13px uppercase, tracking 1.17px, `--text-secondary`, preceded by short 1px hairline; non-interactive.
- pricing: Scene 05; eyebrow "04 / MISSION TIERS"; 3 flat columns (SUBORBITAL / ORBITAL / INTERPLANETARY) separated by 1px vertical hairlines (horizontal mobile); middle tier ORBITAL is the ONLY bordered element (`1px solid var(--border-default)` outline, no fill/radius/shadow) + "MOST POPULAR" eyebrow; name, price, `check` feature list, full-width `.btn-ghost` CTA per tier.
- faq: Scene 06; eyebrow "05 / BRIEFING"; 5-6 native `<details>`/`<summary>` items (max-width 760px), 1px hairline dividers; 18px uppercase summary + `expand_more` rotating 180deg on `[open]`, >=56px tap target; zero JS.
- cta: Scene 07; full-viewport Earth-from-orbit photo, centered; display headline, 1 support line, `.form-group` launch-manifest email capture + ghost button "JOIN THE MANIFEST" (~1.2s simulated async submit -> success state).
- footer: exempt from 100vh scene rule (auto height); pure black `#000000`, 1px top hairline; brand wordmark + 1-line tagline, 3 link columns (COMPANY / MISSIONS / LEGAL), bottom copyright (current year) + small uppercase legal line.

## DO / DONT
- do: keep `#000000` fallback on every `.scene`; write sentence-case HTML with CSS `text-transform: uppercase`; declare scene backgrounds in `style.css`; use `outline` for focus rings.
- dont: never use `box-shadow`, cards, filled containers, or border-radius outside `.btn-ghost` (32px); never use `#ffffff` (use `#fefefe`); never add light mode, theme toggle, modals, skeletons, Tailwind CDN, inline styles, exclamation marks, or SpaceX branding.
