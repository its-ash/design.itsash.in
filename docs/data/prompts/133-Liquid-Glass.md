# THEME: Liquid Glass
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Translucent, Fluid, Reflective, Modern (2020s); flowing glass surfaces, morphing shapes, animated blur, iridescent rainbow gradients, chromatic aberration (red-cyan) accents, holographic oil-spill blends, 400-600ms fluid transitions
- brand: Invent a fictional SaaS product with fitting name and real English marketing copy

## TOKENS
- light: pearlescent cool off-white base (`#f4f6fb`-family, never pure white; `#fefefe` near-white only if needed); frosted white glass surfaces; `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `text-primary` / `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; glass tokens `--glass-bg`, `--glass-border`, `--glass-highlight`, `--iridescent-gradient` (multi-stop rainbow conic/linear), `--chromatic-red`, `--chromatic-cyan`, `--blur-glass` (16-24px), `--saturate-glass` (160-180%)
- dark: deep luminous glass base (`#0b0e1a`-family); smoked luminous glass surfaces; glowing iridescent gradients via `blend-mode: screen`
- shape: generous soft `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast` (~200ms micro-feedback); `--transition-normal` (400-600ms fluid morphs); `--ease-standard` (e.g. `cubic-bezier(0.4, 0, 0.2, 1)`); morphing blobs animate border-radius or SVG `<path>` in 400-600ms loops + slow `hue-rotate`

## TYPOGRAPHY & ICONS
- fonts: `--font-display` geometric display face (e.g. Sora or Space Grotesk); `--font-base` Inter
- scale: fluid `clamp()` typography
- icons: Google Material Symbols Rounded (`light_mode`/`dark_mode`, `star`, `menu`/`close`); inline `<svg>` forbidden for UI icons, permitted ONLY for decorative animated `<path>` morphing background blobs

## COMPONENT OVERRIDES
- btn: `.btn--primary` (iridescent gradient fill + subtle red-cyan chromatic aberration on hover), `.btn--glass` (translucent), `.btn--ghost`, `.btn-danger` (distinct in both themes); `--primary` focus ring
- card: `--bg-secondary`/`--glass-bg`, `--radius-lg`, `--shadow-md`; hover `translateY(-2px)` + elevation + subtle iridescent border glow
- other: Tailwind CSS with `@layer`/`@apply` mapped to vars + BEM (`.glass-panel`, `.btn`, `.card`, `.input-group`); `.glass-panel` uses rgba/`color-mix` bg, `backdrop-filter: blur(var(--blur-glass)) saturate(var(--saturate-glass))`, 1px `--glass-border`, inner top highlight (inset shadow/gradient border), `--shadow-md`, `@supports` solid translucent fallback, >=4.5:1 text contrast guard; chromatic aberration on logo + `.btn--primary` hover via layered pseudo-elements or dual text-shadow (`--chromatic-red`/`--chromatic-cyan`); glass toast at `--z-toast` (`aria-live="polite"`, auto-dismiss) for CTA feedback if no modal; `.modal` fades+scales 400-600ms at `--z-modal`

## SECTIONS
- header: sticky `.glass-panel`, logo (subtle chromatic aberration), smooth-scroll anchor links, theme toggle, mobile menu (`menu`/`close`)
- hero: 2-4 absolutely-positioned morphing SVG/CSS blobs behind (`blend-mode: screen` in dark, adjusted for light legibility); iridescent gradient headline text; CTAs (optional "Watch demo" modal trigger)
- features: 3 glass `.card`s
- how_it_works: 3 steps joined by `--iridescent-gradient` connector line
- testimonials: 3 glass cards with initials in glass circle, Material `star` rating (`aria-label`), quote, name, role
- pricing: 3 tiers; middle `.card--featured` with elevated scale, gradient border, text "Most Popular" badge, CTA
- faq: glass-styled accordion, 400-600ms height/opacity transition, rotating Material chevron
- cta: morphing background blobs behind + email capture `.input-group` (optional footer newsletter) + loading->success button + glass toast
- footer: Product/Company/Resources/Legal link groups, Material Symbol social icons, copyright

## DO / DONT
- do: ship `@supports` fallback for `backdrop-filter`; limit simultaneous morph animations; disable morph loops, `hue-rotate`, parallax under `prefers-reduced-motion`; keep >=4.5:1 contrast on glass in both themes
- dont: use inline SVGs for UI icons (blobs only); use pure `#ffffff`; use color alone for "Most Popular" or input/accordion states
