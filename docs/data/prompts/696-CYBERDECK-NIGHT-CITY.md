# THEME: CYBERDECK // NIGHT CITY
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cyberpunk, 2020s Contemporary; cyberdeck terminal HUD, animated neon gradients, glow, neumorphism, scanline overlay; Light default, Dark mandatory
- brand: Fictional cyberdeck/terminal product in English; no external images (CSS initial monogram avatars only); Tailwind CSS `@layer`/`@apply` or custom CSS bound to CSS variables and strict BEM

## TOKENS
- light: `--bg-primary:#e9f7ee` (pale mint, never `#ffffff`); `--bg-secondary:#fefefe`; `--text-primary:#050607`; `--text-secondary:#1d3a24`; `--primary`/`--secondary` using `#33ff66` for glows/borders/gradients/large decor and `#1d5c33` or `#2b8f4b` for body text/links (>=4.5:1); `--text-success`/`--border-success:#2b8f4b`; `--text-error`/`--border-error:#ff3b5c` (adjusted >=4.5:1)
- dark: `--bg-primary:#050607`; `--bg-secondary:#0d1a12` (or `#1d3a24`-derived); `--text-primary:#fefefe`; `--text-secondary:#aaffcc`; `#33ff66` neon accents + glow; `--text-success`/`--border-success:#33ff66`; `--text-error`/`--border-error:#ff3b5c` (adjusted >=4.5:1)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--glow-sm`, `--glow-md` (`rgba(51,255,102,...)` box-shadows); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; light neumorphism dual shadows (`#050607`-tinted + `#aaffcc`-tinted); dark neumorphism subtle shadows + faint neon inner glow
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; keyframes: typing boot lines, scanlines, animated neon gradient position drift, glitch-on-hover/focus `text-shadow`, pulsing glow; `prefers-reduced-motion` disables/reduces keyframes and renders full typing text immediately

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Share Tech Mono (or JetBrains Mono) for headings, terminal UI, code copy; `--font-base`: Inter (or Space Grotesk) for body
- scale: fluid sizing; glitch `text-shadow` triggers on H1 hover/focus only
- icons: Google Material Symbols (`terminal`, `bolt`, `shield`, `memory`, `rocket_launch`, `check_circle`, `close`, `expand_more`, `light_mode`, `dark_mode`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` (neon green gradient + `--glow-md`); `.btn--ghost` (terminal-outlined, monospace label); `.btn--danger` (distinct in both themes); hover brightness/glow boost; active `scale(0.97)`
- card: `--bg-secondary`, `--border-default`, `--shadow-sm`, theme-adapted neumorphism; hover `translateY(-2px)` + glow/shadow shift; `focus-within` border highlight; CSS shimmer `.skeleton`; `.empty-state` with Material Symbol + guidance
- other: Flexbox layout (`align-items:center` default); accessible demo/plan-details modal triggered from Hero/Pricing CTAs (`close` icon, focus trap, Esc/overlay close)

## SECTIONS
- header: Sticky; `terminal` icon + `--font-display` wordmark; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); `light_mode`/`dark_mode` toggle; CTA; mobile hamburger (`aria-expanded`, animated open/close)
- hero: "SYSTEM ONLINE" eyebrow badge; H1 with hover/focus glitch `text-shadow`; subheadline; `.btn--primary` + `.btn--ghost`; mac-style dots monospace terminal window with CSS/JS typing animation cycling cyberdeck boot lines; bg: animated keyframed neon gradient + subtle scanline pseudo-element
- features: 3 cards with Material Symbols (speed, security, power), title, description
- how_it_works: 3 numbered steps (`01`/`02`/`03`) with icons, visually connected, vertical stack on mobile
- testimonials: 3 cards with quote, CSS monogram avatar, name + role/handle
- pricing: 3 cyberpunk-named tiers; middle tier elevated (glow border, `--glow-md`, "Most Popular" badge, `.btn--primary`)
- faq: 5-6 `<button aria-expanded>` accordion items, rotating `expand_more` chevron, height/opacity transition
- cta: Full-width gradient + glow band, headline, primary CTA, email `.input-group` (`aria-live="polite"` feedback)
- footer: Brand block, 4 link columns (Product, Company, Resources, Legal), Material Symbol social icons, copyright

## DO / DONT
- do: Use strict BEM (`block__element--modifier`); pair light/dark surfaces with opposite-contrast text; trigger glitch only on hover/focus; keep animated glows/gradients subtle under text
- dont: Use `#ffffff`; use `#33ff66` for body text/links on light bg; run continuous glitch animations; include external images, inline SVGs, local fonts/icons, or lorem ipsum
