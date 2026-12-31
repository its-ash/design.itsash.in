# THEME: LUMEN CAVERNS - an explorable crystal cave
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s digital Glassmorphism; keywords: crystal, cave, glass, translucent, gradient, blur; light "cavern dawn" (soft luminous mist + drifting aurora cyan -> violet -> mint behind frosted glass) vs dark "deep cave" (near-black stone `#07090e` -> `#151b26` pierced by glowing crystal accents)
- brand: "LUMEN CAVERNS - an explorable crystal cave", immersive explorable crystal-cave experience; original English copy; Tailwind CSS CDN allowed for structural layout utilities only + `style.css` strict BEM classes (`.glass-panel`, `.card`, `.card--featured`, `.card__title`, `.btn--primary`, `.input-group__error`)

## TOKENS
- light: "cavern dawn" default; `--bg-primary:#eef3f9` (never `#ffffff`, `#fefefe` max); `--bg-secondary:rgba(255,255,255,0.55)` (glass + dark text); `--text-primary:#07090e`; `--text-secondary:#3c4657`; `--primary:#9a6cf0` (violet); `--secondary:#3fd8e8` (cyan); `--crystal-mint:#57e6b0`; `--primary-deep`/`--secondary-deep` (AA-safe darkened variants for light-bg text/UI); `--glass-bg`, `--glass-border` (1px translucent), `--glow-cyan`, `--glow-violet`, `--glow-mint`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: "deep cave" (`.dark` + `prefers-color-scheme:dark`); stone palette `#07090e`, `#0d1119`, `#151b26`; `--bg-primary:#07090e`; `--bg-secondary:#151b26` or `rgba(21,27,38,0.6)` glass; `--text-primary:#f2f6fb`; bright crystal accents usable as text where AA passes
- shape: `--radius-sm` (chips), `--radius-md` (buttons/inputs), `--radius-lg` (glass cards), `--shadow-sm`, `--shadow-md`, glow tokens; `--spacing-gap:1.5rem`; `--z-dropdown`, `--z-modal` (mobile drawer/backdrop), `--z-toast` (highest); `-webkit-backdrop-filter` + `backdrop-filter:blur() saturate()` + `@supports not (backdrop-filter:blur(1px))` higher-alpha fallback
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; slow floating aurora blobs, scroll-cue chevron, optional `.is-visible` IntersectionObserver reveals; reduced motion disables float/transform/smooth-scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Sora (`--font-display`) + Inter (`--font-base`)
- scale: fluid `clamp()` typography; H1 has one gradient-clipped accent word + subtle `text-shadow` glow
- icons: Google Material Symbols Rounded; glyphs: `diamond`, `explore`, `auto_awesome`, `layers`, `visibility`, `star`, `check_circle`, `expand_more`, `close`, `arrow_forward`, `dark_mode`, `light_mode`, `mail`, `menu`; CSS-only crystal shards (`clip-path` diamonds + gradient) and aurora blobs (radial gradients + heavy blur)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (crystal gradient CTA with AA dark ink `#07090e` or deepened gradient + white text), `.btn--secondary` (glass outline), `.btn--danger`
- card: glass `.card` (`--glass-bg`, `backdrop-filter`, 1px `--glass-border`, `--radius-lg`, `--shadow-sm`); hover lift + glow + border brighten; `.card--featured`, `.card--skeleton`, `.card--empty` defined in CSS
- other: Flexbox layout engine across all containers (`align-items:center` default; justify exceptions with CSS comments e.g. `/* exception: equal-height cards */`); mobile nav drawer uses `--z-modal` with backdrop, `close` icon, focus trap

## SECTIONS
- header: sticky glass bar (`backdrop-filter`, translucent bottom border), skip link, gradient-text wordmark "LUMEN CAVERNS", anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, compact CTA, mobile `menu` drawer (`--z-modal`)
- hero: full-viewport flex column; `aria-hidden` drifting aurora blobs + `clip-path` diamond crystal shards (`pointer-events:none`); glass panel with eyebrow chip, `h1` (1 gradient-clipped word + text-shadow glow), copy, `.btn--primary` + `.btn--secondary` (smooth-scrolls to `#pricing`), animated scroll-cue chevron
- features: 3 equal-height glass cards (flex row -> column); Material icon inside gradient glass chip, `h3`, copy, "Learn more" ghost link (`:focus-within`)
- how_it_works: 3 numbered glass cards (01/02/03 gradient-clipped numerals), icon, title, copy; pseudo-element gradient connector line (horizontal desktop -> vertical mobile)
- testimonials: 3 glass cards; CSS-only gradient circle + initials avatar, 5 Material `star` glyphs (`aria-label="Rated 5 out of 5 stars"`), quote, name, role
- pricing: 3 glass cards (flex row -> column); middle `.card--featured` ("Most popular" badge, gradient border, stronger glow, desktop lift); price, blurb, `check_circle` list, CTA (featured `.btn--primary`, others `.btn--secondary`) smooth-scrolling to `#final-cta`
- faq: centered single column (`max-width ~720px`), 5-6 Q&As, `expand_more` rotation, CSS accordion (`grid-template-rows:0fr->1fr` or `max-height`)
- cta: `id="final-cta"`, full-width glass panel over dense aurora gradient; `h2`, copy, inline `.input-group` email form (`novalidate`, loading -> success), secondary link to Pricing
- footer: flex-wrap columns: brand block (wordmark, tagline, social glass chips with text/Material glyphs), Product (in-page anchors), Company/Resources/Legal (`href="#"` for non-existent pages), copyright + "Back to top"

## DO / DONT
- do: include `-webkit-backdrop-filter` + `@supports not (backdrop-filter:blur(1px))` fallback; contain aurora blobs inside `overflow:hidden` sections; pair dark ink `#07090e` on bright crystal gradient CTAs
- dont: use bright crystal accents (`#3fd8e8`, `#9a6cf0`, `#57e6b0`) as small text/UI on light backgrounds (use `--primary-deep` / `--secondary-deep`); hardcode hex colors inside HTML Tailwind utilities; omit `.card--skeleton`/`.card--empty` in CSS
