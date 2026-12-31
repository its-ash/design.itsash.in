# THEME: Soft UI Evolution
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glass & Soft UI; evolved soft/neumorphic depth with WCAG AA/AAA contrast, pastel accents, subtle multi-layer shadows, full light/dark parity
- brand: Fictional modern product (invent plausible name, value prop, polished English copy; no real brand logos or placeholder text)

## TOKENS
- light: `--bg-primary:#eef2f7`; `--bg-secondary:#fefefe`; anchors `--primary:#87CEEB` (Soft Blue), `--secondary:#FFB6C1` (Soft Pink), `--accent:#90EE90` (Soft Green); darkened ink companions (>=4.5:1) `--primary-ink:#1a5e8a`, `--secondary-ink:#9c2f44`, `--accent-ink`/`--text-success`~`#1e6b34`; plus `--text-primary`, `--text-secondary`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--focus-ring`
- dark: `--bg-primary:#1c2333`; `--bg-secondary:#263042`; pastels usable directly as text/accent only where >=4.5:1 (`#87CEEB` passes; verify/brighten pink & green before text use); deeper subtler shadow overrides
- shape: `--radius-sm:8px`; `--radius-md:10px`; `--radius-lg:12px`; `--shadow-sm:0 1px 2px rgba(23,32,51,.06), 0 2px 8px rgba(23,32,51,.06)`; `--shadow-md:0 2px 4px rgba(23,32,51,.07), 0 10px 28px rgba(23,32,51,.10)`; optional `--shadow-lg` (hero & popular tier); `--spacing-gap`; `--z-dropdown` (header), `--z-modal`, `--z-toast`
- motion: `--transition-fast:200ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.25, 0.8, 0.25, 1)`; `scroll-margin-top` on anchor targets for sticky header; `prefers-reduced-motion:reduce` disables float/transforms

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (`<link>` + preconnect): `Plus Jakarta Sans` (600-800, `--font-heading`), `Inter` (400-600, `--font-base`)
- scale: H1 hero, H2 per section, H3 card/step titles; fixed `min-width` on pricing numbers to prevent toggle layout shift
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded" aria-hidden="true">name</span>`); glyphs: sun/moon, `menu`, `star`, `check_circle`, chevron, `progress`, `mail`, `rss_feed`, `forum`

## COMPONENT OVERRIDES
- btn: `--radius-md`, soft shadow, 44x44px min; `.btn--primary` soft blue fill + `--primary-ink` text; `.btn--secondary` transparent + `--border-default` + `--text-primary` + hover tint; `.btn--danger` distinct in light/dark; active `scale(0.97)`; loading swaps in CSS spinner or animated `progress` icon
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` (interactive) or subtle shadow shift (static); centered Material Symbol + guidance text empty-state pattern
- other: Framework-free custom CSS + strict BEM (`block__element--modifier`); Flexbox defaults `align-items:center` unless commented (e.g. column card stacks); translucent glass restricted to sticky header; no modal component

## SECTIONS
- header: Sticky glass bar (`--bg-primary` ~80% opacity, `backdrop-filter:blur(12px)`), 1px `--border-default` bottom, `--z-dropdown`; Material Symbol + wordmark logo, links (Features, How It Works, Pricing, FAQ), sun/moon toggle, primary CTA; mobile `menu` drawer
- hero: 2-col desktop flex (copy left, visual right); eyebrow badge, H1, subheadline, `.btn--primary` "Get Started" + `.btn--secondary` "See How It Works", compact trust row; visual: CSS-composed faux dashboard card with pastel icon chips, soft shadows, pastel gradient blobs behind (optional reduced-motion-safe float)
- features: H2 + subheading; 3 `.card` blocks in flex row; rotating soft blue/pink/green icon chips with ink-colored Material Symbols, H3, description
- how_it_works: 3 steps with numbered soft-shadow pastel circles + ink numerals, connected by desktop horizontal line (hidden/re-oriented mobile); Material Symbol, H3, supporting text
- testimonials: 3-card grid; 5 `star` icons (`aria-label="Rated 5 out of 5"`), quote, pastel initials circle avatar, name, role
- pricing: 3 tiers; middle tier elevated (stronger shadow, pastel border, "Most Popular" `.badge`, `.btn--primary`; others `.btn--secondary`); keyboard-operable monthly/annual segmented control (`aria-pressed`, weight + check icon, `aria-live="polite"`, fixed `min-width` price box); `check_circle` feature items
- faq: 5-6 Q&As accordion (`.faq__trigger`, `role="region"`); 300ms height/opacity transition, chevron rotates 180deg
- cta: Full-width pastel gradient wash band (light: pastel + dark ink >=4.5:1; dark: deepened gradient + light text), H2, copy, email form with icon+text `aria-live` feedback
- footer: Brand blurb + 3 link columns (stacked mobile), auto-updating year, optional back-to-top link, optional generic Material Symbol social links (`mail`, `rss_feed`, `forum`)

## DO / DONT
- do: Enforce >=4.5:1 ink pairings on pastel tints; define dark tokens under both `.dark` and `@media (prefers-color-scheme: dark)` with early `localStorage` sync; use CSS-composed visuals and initials avatars
- dont: Never use `#ffffff` or pure black `#000000`; never use raw pastel tokens as text/unpaired text backgrounds; never use hard dual-light neumorphic embossing; never use Tailwind/utility CDNs, inline SVGs, emoji icons, external images, modals, or fabricated brand logos
