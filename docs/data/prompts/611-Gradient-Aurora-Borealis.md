# THEME: Gradient Aurora Borealis
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cosmic-ethereal, infographic-style Aurora Borealis; flowing wave gradients, luminescent light effects, cosmic particles; dark mode is hero identity; Tailwind CSS (CDN or build) or clean custom CSS with `@layer`/`@apply` mapped to CSS variables
- brand: Real, inspiring English copy across all sections (no lorem ipsum)

## TOKENS
- light: Soft ethereal background (e.g., `#fefefe` tinted toward light cyan, never pure `#ffffff`) paired with dark text; full WCAG contrast verification especially for `#FF006E` and `#00FF88`
- dark: Hero identity (`.dark` + `prefers-color-scheme:dark`, `localStorage`); `--deep-space:#0A0E27` bg; `--light-cyan-text:#E8F4F8`; aurora palette: `--aurora-cyan:#00D9FF`, `--aurora-mint:#00FF88`, `--aurora-pink:#FF006E`, `--aurora-sky:#00C9FF`, `--aurora-purple:#7928CA`, `--aurora-teal:#50E3C2`; plus `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `@keyframes aurora-flow` shifting `background-position` (12-20s, infinite alternate); `filter:blur()` + `mix-blend-mode:screen` on aurora layers; pulsing light-wave glow on primary CTA & accents; fixed `<canvas>` behind content (`pointer-events:none`) rendering drifting twinkling cyan/pink/mint particles (paused on `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base`; Google Fonts via `<link>` (e.g., Poppins for headings, Inter for body)
- scale: Fluid `clamp()` typography; hero headings carry cyan/mint `text-shadow` glow
- icons: Google Material Symbols exclusively (sun/moon theme toggle, feature/check/FAQ/modal close icons); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary CTA uses aurora gradient fill with subtle pulsing glow; `.btn-danger` visually distinct in both themes if used
- card: `--bg-secondary`, subtle borders, `--shadow-sm`, `translateY(-2px)` + shadow elevation shift on hover; feature card body text may use `align-items:flex-start`
- other: `.badge`, `.section-title`, `.input-group`; FAQ via `<details>`/`<summary>` or ARIA accordion with animated open/close; optional modal with centered flex backdrop & Material close icon

## SECTIONS
- header: Supporting chrome with visible sun/moon Material Symbol theme toggle (`aria-pressed`, `aria-label`)
- hero: Deep space `#0A0E27` layered `radial-gradient`/`conic-gradient` aurora bands + `text-shadow` glowing headline + pulsing aurora primary CTA
- features: 3 cards (3-col -> 1-col mobile)
- how_it_works: 3 steps (3-col -> 1-col mobile)
- testimonials: Testimonial cards with quotes, names, and roles
- pricing: 3 tiers with tier names, prices, features, and CTAs
- faq: Q&A accordion items
- cta: Newsletter/email capture form with label, input, error container (`aria-live`), full validation states
- footer: Accessible secondary anchor lists (About, Privacy, Terms, Contact, Social)

## DO / DONT
- do: Verify WCAG contrast in both light & dark modes (especially pink `#FF006E` and mint `#00FF88`); pair every state with icon/text; keep cosmic `<canvas>` non-interactive (`pointer-events:none`) and paused under `prefers-reduced-motion`
- dont: Use pure `#ffffff` light background; rely on color alone for states; use inline SVGs or local icon files
