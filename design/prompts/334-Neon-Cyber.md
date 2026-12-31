# THEME: Neon Cyber
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cyber Future (2024-2026); futuristic, techy, confident, neon.
- brand: One cohesive fictional tech product identity in confident, tech-forward English; keep brand, headlines, features, testimonials, pricing, and FAQ consistent; no lorem ipsum.

## TOKENS
- light: None; dark-only theme (`color-scheme: dark`); no light-mode variant, no theme toggle, and no `localStorage` theme persistence required.
- dark: Default and only theme in `:root`: `--primary: #00ffcc` (Cyan Accent); `--secondary: #ff00aa` (Magenta); `--bg-primary: #0a0f1c` (Deep Navy); `--bg-secondary: #0d1a3a` (Dark Blue); `--text-primary: #ffffff`; `--text-secondary: #9aa7c7` (>=4.5:1 on both dark backgrounds); `--text-success: #00ffcc`; `--text-error: #ff4d6d`; `--border-default: rgba(0,255,204,0.15)`; `--border-success: #00ffcc`; `--border-error: #ff4d6d`; `--accent-purple: #8b00ff`; `--accent-blue: #0066ff`; `--glow-cyan-soft`. Contrast: cyan fills pair with `--bg-primary` (`#0a0f1c`); magenta (`#ff00aa`, ~5.3:1) reserved for accents, badges, large display text only.
- shape: `--radius-sm: 6px`, `--radius-md: 12px`, `--radius-lg: 20px`; neon-tinted `--shadow-sm`, `--shadow-md`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--transition-fast: 200ms`; `--transition-normal: 200ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; ambient loops only: `@keyframes float` (particle drift + opacity), `pulse` (neon glow intensity), `shimmer` (skeleton); disabled/minimized under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Clash Display'`, `--font-base: 'Satoshi'`, loaded via Fontshare CDN (sole permitted exception to Google Fonts rule) with generic sans-serif fallbacks; any additional/fallback text face via Google Fonts.
- scale: Large Clash Display hero H1, oversized `01`/`02`/`03` numerals, large Clash Display pricing prices, cyan uppercase eyebrow; magenta only on accents/badges/large display text.
- icons: Google Material Symbols (Rounded) via Google Fonts CDN (`menu`, `format_quote`, `star`, `check`); no inline SVGs, emojis, or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (cyan fill, `--bg-primary` text, `--glow-cyan-soft`, brighter glow on hover, 2px offset magenta or white `:focus-visible` ring, `scale(0.97)` active); `.btn--ghost` (transparent, 1px cyan border, cyan text, neon glow fill on hover); `.btn--danger` (`#ff4d6d`, visually distinct from brand magenta); `.btn--loading` (cyan CSS border-ring spinner).
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-lg`, subtle inner glow; hover `translateY(-2px)` + intensified neon border/glow; `.card--skeleton` shimmer; `.card--empty`).
- other: Tailwind CSS (Play CDN OK) for layout utilities only (never hardcode hex in utilities), paired with BEM classes in `style.css`; canonical CSS recipes bound to variables: `.neon-text` (`text-shadow: 0 0 10px var(--primary), 0 0 20px var(--primary), 0 0 40px var(--primary)` + `.neon-text--magenta` using `var(--secondary)`), `.neon-box` (`box-shadow: 0 0 15px rgba(0,255,204,0.3), inset 0 0 15px rgba(0,255,204,0.1)`), `.grid-bg` (`40px x 40px` `rgba(0,255,204,0.05)` CSS linear-gradient grid), `.particle` (2px circular CSS dot, `animation: float 6s infinite`, CSS-only, no canvas/JS particles, varied via `nth-child` only).

## SECTIONS
- header: Sticky translucent deep-navy bar with backdrop blur at `--z-dropdown`, Clash Display logo (glow on hover), anchor links, `.btn--primary` CTA, mobile `menu` hamburger disclosure.
- hero: `min-height: ~90vh`; `.grid-bg` + 12-18 CSS `.particle` dots (cyan/magenta mix, position/delay/duration via `nth-child` only) + radial cyan/magenta glow orbs via pseudo-elements (`overflow: hidden` container); Clash Display H1 with `.neon-text` key word + magenta-glow accent word, `--text-secondary` subhead, `.btn--primary` + `.btn--ghost`.
- features: Cyan uppercase eyebrow + H2 + subtitle; 3 `.card`s (row -> column <768px), each with Material icon in neon-ringed circle (alternating cyan/magenta), H3, copy, "Learn more" link.
- how_it_works: 3 steps with oversized Clash Display neon-glow numerals (`01`/`02`/`03`), connected by cyan->magenta gradient line (horizontal desktop, vertical mobile), icon, title, description.
- testimonials: 3 `.card` quotes with `format_quote` icon, cyan `star` ratings, initials avatar in circle with cyan->magenta gradient ring, name + role in `--text-secondary`.
- pricing: 3 `.card--pricing` tiers; middle `.card--featured` elevated with stronger magenta glow and glowing magenta pill "Most Popular" badge; Clash Display prices, cyan `check` feature lists, `.btn--primary` on featured / `.btn--ghost` on others.
- faq: Centered `max-width: ~48rem`, 5-6 items (`<details>/<summary>` or ARIA button/region), 200ms expand animation, rotating chevron, neon `:focus-visible` ring.
- cta: Full-width band with `.grid-bg` + radial glow, `.neon-text` H2, supporting copy, `.input-group` email capture (cyan focus ring) + `.btn--primary` (~1s loading spinner -> success + `aria-live`, or `--border-error` invalid).
- footer: Cyan->magenta gradient top hairline, flex columns (brand + tagline, 2-3 secondary link groups, icon links with `aria-label`), bottom bar with copyright + Privacy/Terms links.

## DO / DONT
- do: Use BEM for all custom classes (`.hero__title`, `.card--featured`, `.btn--primary`) and Tailwind only for layout primitives; position/animate `.particle` dots via `nth-child` CSS only.
- dont: Never add a light mode or theme toggle; never use JS/canvas for particles or `style=""` attributes anywhere; never use small magenta body text or confuse `.btn--danger` (`#ff4d6d`) with brand magenta (`#ff00aa`).
