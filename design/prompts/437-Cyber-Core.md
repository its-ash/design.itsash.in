# THEME: Cyber Core
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark-default Cyberpunk / Retro-OS terminal ("Cyber Core"); neon cyan/matrix green glow, OS window frames, circuit-board CSS gradients, CRT scanlines, RGB-split glitch hover, metallic chrome headlines.
- brand: "Cyber Core"; tech/gaming English copy ("Initialize", "System Online", "Deploy Now"); real copy across all sections, no lorem ipsum.

## TOKENS
- dark: DEFAULT theme; `--primary: #00FFFF` (Neon Cyan); `--secondary: #00FF41` (Matrix Green); `--accent-pink: #FF00FF`; `--accent-blue: #0066FF`; `--bg-primary: #0A0A0A` (Deep Black); `--bg-secondary: #1A1A2E` (Dark Grey); `--text-primary: #00FFFF`; `--text-secondary: #C0C0C0` (Chrome Silver); `--text-success: #00FF41`; `--text-error: #FF3333` (Warning Red); `--border-default: rgba(0,255,255,0.4)`; `--border-error: #FF3333`; `--border-success: #00FF41`.
- light: `@media (prefers-color-scheme: light)` and `.light` toggle; light backgrounds paired with dark text (`#fefefe` for near-white, never `#ffffff`).
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm` / `--shadow-md` heavy drop shadows (`0 8px 24px rgba(0,0,0,0.8)`); neon glow `border: 1px solid var(--primary); box-shadow: 0 0 15px rgba(0,255,255,0.5)`; `--spacing-gap: 1rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `0.3s` RGB-split glitch keyframe (`text-shadow` cyan/pink offsets, or CSS `clip-path` alternative without extra DOM) on heading/button hover; respects `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Share Tech Mono` bound to `--font-base` + display tech font `Orbitron` for headings.
- scale: neon text glow `text-shadow: 0 0 10px rgba(0,255,255,0.5)` on headings/key copy; metallic chrome silver `linear-gradient` with `-webkit-background-clip: text; color: transparent` on logo and hero headline.
- icons: Google Material Symbols only (window titlebar glyph, feature icons, pricing checks, social icons, modal close).

## COMPONENT OVERRIDES
- btn: hover brightness shift + intensified neon glow; focus `--primary` outline ring; active `scale(0.97)`; `.btn-danger` Warning Red `#FF3333`, distinct in both themes.
- card: `.window-frame` OS-window styling (title bar with 3 pure-CSS circular dot controls + Material Symbol, inset-bordered content area, `--bg-secondary`, neon border, heavy drop shadow); hover `translateY(-2px)` + glow/shadow shift; `:focus-within` highlighted neon border.
- other: fixed `body::after` CRT scanline overlay (low-opacity horizontal repeating gradient, `pointer-events: none`); pure-CSS repeating linear/radial gradient circuit board backgrounds; OS-style "system dialog" modal for CTA confirmation.

## SECTIONS
- header: sticky nav, metallic-gradient text logo, nav links, light/dark toggle, primary CTA.
- hero: full-viewport OS window frame on circuit-pattern background, metallic gradient headline with neon glow, subheading, dual CTAs.
- features: 3 OS-window cards (Material Symbol, title, description).
- how_it_works: 3 numbered steps connected by CSS connector lines, icon + copy.
- testimonials: 2+ OS-window cards with quote, name, role.
- pricing: 3 tiers; middle tier highlighted with neon glow border; name, price, Material Symbol check list, CTA.
- faq: `<details>`/`<summary>` OS-window accordion with CSS-animated open/close.
- cta: full-width section with glitch-on-hover headline and large primary button (opens OS system dialog modal).
- footer: logo, secondary link groups, Material Symbol social icons, copyright.

## DO / DONT
- do: keep dark mode default with `.light` fallback; Tailwind CDN or `@layer`/`@apply` custom CSS mapped to tokens; BEM (`block__element--modifier`) exclusively; CSS-only pseudo-element or `clip-path` glitch.
- dont: extra DOM nodes for glitch effects; pure `#ffffff` in light mode; inline SVGs, local icons, or non-Google fonts.
