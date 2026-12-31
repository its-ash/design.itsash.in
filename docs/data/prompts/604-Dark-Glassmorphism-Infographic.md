# THEME: Dark Glassmorphism Infographic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Infographic; 2020s Glassmorphism; premium, modern UI; frosted glass containers (`backdrop-filter: blur`) floating over dark ambient `#1A1A2E`, neon cyan/purple accent lighting, layered glass depth, glow effects
- brand: Invent a plausible premium tech product name and value proposition with realistic English marketing copy; CSS-drawn visuals only (initials, gradients, glow orbs), no external raster assets

## TOKENS
- light: none (dark-only theme; declare dark palette in `:root` and mirror in `.dark` and `@media (prefers-color-scheme: dark)` so dark aesthetic renders identically under any OS setting; omit light/dark toggle)
- dark: `--primary: #00D4FF` (Cyan); `--secondary: #E0AAFF` (Lavender); `--bg-primary: #1A1A2E` (Dark Navy base); `--bg-secondary: #232344` (elevated navy solid surfaces); `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.72)`; `--text-success: #4ADE80`; `--text-error: #FF6B9D` (Rose); `--border-default: rgba(255,255,255,0.15)`; `--border-error: rgba(255,107,157,0.65)`; `--border-success: rgba(74,222,128,0.65)`; accents `--accent-pink: #FFB6FF`, `--accent-rose: #FF6B9D`, `--accent-purple: #9D4EDD`, `--accent-deep-purple: #3A0CA3`, `--glow-cyan`, `--glow-purple` (low-alpha neon shadows), `--neon-text-shadow`; mandatory glass baseline `--glass-bg: rgba(255,255,255,0.08)`, `--glass-border: rgba(255,255,255,0.15)`, `--glass-shadow: 0 8px 32px rgba(0,0,0,0.3)`, `--glass-blur: blur(20px) saturate(150%)`; dark/glass surfaces pair exclusively with light text (`--text-primary`/`--text-secondary`)
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; Tailwind utilities allowed only for layout/spacing referencing `var(--...)` (no hardcoded hex), visual identity in BEM classes in `style.css`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; reusable CSS keyframes/classes: glass panel fade-in, blur depth animations (`blur -> 0` + `translateY` on reveal), glow pulse on hover, staggered layered reveal transitions (`transition-delay` or custom-property index + IntersectionObserver `.is-visible`), 2-3 slowly drifting blurred glow orbs; `prefers-reduced-motion: reduce` disables orb drift, pulses, shimmer, reveal transforms (instant opacity only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: geometric display face e.g. `Sora` or `Space Grotesk` (`--font-display`), `Inter` (`--font-base`)
- scale: fluid `clamp()` sizing; neon `text-shadow` on accent headlines only
- icons: Google Material Symbols (Rounded variant) exclusively; no inline SVGs, local icon files, emoji-as-icons, or third-party icon libraries

## COMPONENT OVERRIDES
- btn: `.btn--primary` (neon cyan->purple gradient + glow shadow); `.btn--glass` (frosted glass + 1px glass border); `.btn--danger` / `.btn-danger` (rose-tinted glass/border + icon + label); hover = glow pulse (neon box-shadow intensifies + slight brightness lift); focus = 2px `--primary` cyan ring with offset visible on glass
- card: `.glass-card` using `--glass-bg`, `--glass-blur` (`-webkit-backdrop-filter` + `backdrop-filter`), 1px `--glass-border`, `--glass-shadow`, `--radius-lg`; hover = `translateY(-2px)` + low-alpha cyan/purple neon glow pulse; focus-within = border brightens toward `rgba(255,255,255,0.35)` or cyan tint; skeleton = glass-tinted shimmer
- other: `.glass-panel` mandatory baseline (`--glass-blur`, `--glass-bg`, `1px solid var(--glass-border)`, `--glass-shadow`, `#FFFFFF` text); modal backdrop `rgba(0,0,0,0.6)` + `backdrop-filter` with glass scale/blur-in transition; input focus = cyan outline ring via `box-shadow`

## SECTIONS
- header: sticky frosted semi-transparent glass navbar; logo, anchor links to every section, primary CTA; mobile collapses to glass hamburger panel at `--z-dropdown` (`aria-expanded`, closes on `Esc`); fixed pure-CSS dark ambient layer behind all panels: base `#1A1A2E` + layered low-alpha radial gradients (cyan, purple, deep purple, lavender) + 2-3 large drifting blurred glow orbs
- hero: full-viewport glass composition; display headline with cyan->lavender neon gradient text + subtle neon `text-shadow`; subcopy; dual CTAs (`.btn--primary` + `.btn--glass`); layered glass infographic visual (stacked translucent stat panels with Material Symbols + 2-3 glass stat chips with real metrics) entering with staggered layered reveal
- features: 3 glass cards; Material Symbols icon inside neon-glowing glass badge, title, description; hover = glow pulse + `translateY(-2px)`; staggered scroll fade-in
- how_it_works: 3 numbered glass step panels (`01`/`02`/`03`) connected by glowing gradient connector line (CSS pseudo-element; flex `stretch` allowed), icon + short copy; layered scroll reveal
- testimonials: 3 glass quote cards; CSS-drawn glass-circle initials avatar (no external images), quote, name, role, decorative quote Material icon
- pricing: 3 glass panels; middle tier featured (`.glass-card--featured`) with neon gradient border, elevated glow/scale, "Most Popular" badge; name, price, Material check feature list, CTA button
- faq: 4-6 glass accordion panels; `<button>` (`aria-expanded`, `aria-controls`) or `<details>/<summary>`, animated expansion, rotating chevron Material icon
- cta: large glass panel with glow pulse, headline, email-capture `.input-group` (glass input + button, full validation + `aria-live` inline feedback)
- footer: glass-bordered footer; brand, 3 secondary link columns (Product, Company, Support), Material Symbols social icons, copyright, "back to top" control

## DO / DONT
- do: prefix every `backdrop-filter` with `-webkit-backdrop-filter`; keep fixed ambient gradient/orb layer behind all glass panels so frost effect is visible; keep neon `text-shadow`/glow decorative only; add `scroll-padding-top` for sticky header
- dont: never invent a light palette or add a light/dark toggle; never use `#ffffff` as background (near-white only as low-alpha glass tints); never place white text on light surfaces; no inline SVGs or raster images
