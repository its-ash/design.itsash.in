# THEME: PRISMA - Membership
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s digital neumorphism with holographic-foil accents; hologram, foil, card, neumorphism, animated gradients, blur, drifting ambient orbs.
- brand: PRISMA, premium digital membership club; English copy only; invented realistic names/roles/benefits/pricing.

## TOKENS
- light: default primary presentation; `--bg-primary: #edf0f6` (neumorphic canvas); `--bg-secondary: #fefefe` (elevated surfaces, never `#ffffff`); `--text-primary: #0a0c10`; `--text-secondary: #8b93a3`; `--text-success: #137a4e`; `--text-error: #c2333d`; `--primary: #6fdcff` (holographic cyan); `--secondary: #f5c451` (foil gold); `--glass: rgba(255,255,255,0.13)` (`#ffffff22`); `--border-default: rgba(139,147,163,0.35)`; `--border-success: #137a4e`; `--border-error: #c2333d`; `--shadow-neu-out` (extruded dual shadow) + `--shadow-neu-in` (inset pressed shadow).
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; surfaces derived from `#0a0c10` (`--bg-primary: #0e1116`, `--bg-secondary: #141922`, inverted text tokens); flipped neumorphic shadows (deep black outer + faint white highlight); re-verified vivid foil gradients, glass, glows.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; hero card `aspect-ratio: 1.586`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard`; slow `background-position` foil shimmer; floating hero card + drifting blurred gradient orbs; pointer-driven 3D `perspective` tilt via JS `element.style.setProperty()` on CSS custom properties ONLY (sole exception to no-inline-JS-style); all keyframes/parallax/tilt/reveals disabled under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Space Grotesk; `--font-base`: Inter via Google Fonts.
- scale: fluid sizing from 320px to 1440px+; no fixed pixel container widths.
- icons: Google Material Symbols Rounded (`star`, `check`, sun/moon, close, chevron, social); zero inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (animated holographic gold->cyan gradient + glow), `.btn--ghost` (neumorphic extruded surface), `.btn--danger` (distinct error-colored, referenced in modal cancel flow); hover `filter: brightness(1.05)` + deepened `--shadow-neu-out`; active `scale(0.97)` + `--shadow-neu-in` pressed swap; `.btn--loading` fixed-dimension spinner.
- card: `.card`; `--bg-secondary`, `--border-default`, `--shadow-neu-out`, `--radius-lg`; hover `translateY(-2px)` + cyan/gold glow; `.card--skeleton` shimmer; `.card--empty` Material Symbol + guidance.
- other: `<details>`/`<summary>` FAQ styled as neumorphic rows (`--shadow-neu-in` when open, rotating chevron); "Join PRISMA" modal (`role="dialog"`, `aria-modal="true"`, `--z-modal`, fade+scale open/close, focus trap, `Esc`/backdrop/button close, cancel `.btn--danger`, internal loading/success/error); `.input-group` uses `--shadow-neu-in`; `--glass` + `backdrop-filter: blur()` with `@supports` solid fallback; `mix-blend-mode` on orb/foil overlays; Tailwind or layered custom CSS mapping to tokens; strict BEM.

## SECTIONS
- header: sticky neumorphic glass bar (`is-scrolled` via JS); Material Symbol + "PRISMA" wordmark; nav (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; "Join" CTA.
- hero: 2-column flex (stacks mobile); left: eyebrow `.badge`, H1 with holographic `background-clip: text` accent word (`--text-primary` fallback), subcopy, primary CTA + ghost CTA; right: floating 3D-tilt holographic foil membership card (`aspect-ratio: 1.586`) over drifting blurred gradient orbs.
- features: 3 neumorphic cards with icon inside inset circle, H3, one-paragraph benefit copy.
- how_it_works: 3 numbered steps (neumorphic number badges, Material icons, copy), visually connected on desktop, stacked mobile.
- testimonials: 3 cards with quote, `aspect-ratio: 1` gradient-initial avatar, name, role, Material `star` icons + text label.
- pricing: 3 tiers; middle `.pricing__tier--featured` with holographic gradient border, cyan/gold glow, "Most Popular" badge; `check` icon feature lists; CTA buttons open "Join PRISMA" modal.
- faq: 5-6 native `<details>`/`<summary>` neumorphic rows with rotating chevron and `--shadow-neu-in` when open.
- cta: full-width holographic panel with H2, copy, email `.input-group` + submit button showing Loading -> Success with `aria-live`.
- footer: secondary link columns (Product / Company / Legal), Material Symbol social icons, copyright, small print.

## DO / DONT
- do: allow JS `element.style.setProperty()` strictly for runtime parallax/tilt CSS custom properties; verify >=4.5:1 contrast over neumorphic and gradient surfaces in both themes; limit blended/animated layers and use `will-change` sparingly.
- dont: use `#ffffff` (`#fefefe` for elevated white); author static styles inline; rely on 3D tilt/motion for content access; omit `.btn--danger` definition.
