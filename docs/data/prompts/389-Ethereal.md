# THEME: Ethereal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: soft, delicate, dreamlike, otherworldly, timeless-romantic luxury-editorial; translucent layers, soft gaussian blur, `0.5px` hairline borders, wide-tracked thin serif type
- brand: invent 1 coherent fictional artisanal fragrance, slow-living, or mindfulness-journal brand; refined, poetic editorial English copy; no external images (CSS-gradient avatars only)

## TOKENS
- light: default; `--primary:#C9A0A0` (Dusty Rose), `--secondary:#D4C5A0` (Soft Gold), `--bg-primary:#F0F0F5` (Mist White), `--bg-secondary:#F8E8E0` (Soft Blush), `--text-primary:#4A4A5A`, `--text-secondary:#84849A`, `--text-success:#5E7E66`, `--text-error:#A85F6A`, `--border-default:rgba(200,200,210,0.4)`, `--border-success:rgba(94,126,102,0.55)`, `--border-error:rgba(168,95,106,0.55)`; accents `--accent-lavender:#E6E0F3`, `--accent-sky:#B8D4E3`, `--accent-whisper:#F5E0E8`, `--accent-cloud:#D8D8E0`; glass `--surface-glass:rgba(254,254,254,0.45)`, `--surface-glass-strong:rgba(254,254,254,0.62)`, `--blur-glass:blur(8px)`; `#fefefe` near-white only, never `#ffffff`
- dark: Moonlit variant via `@media (prefers-color-scheme: dark)` & `html.dark`; `--bg-primary:#211E2B` (twilight-plum), `--bg-secondary:#2C2839`, `--text-primary:#F0F0F5` (Mist White), `--primary:#D9B3B3` (lightened Dusty Rose), softened Soft Gold, dark glass `rgba(44,40,57,0.55)`, dimmed `--border-default` (~0.16 alpha); re-tune accents & verify AA contrast
- shape: `--radius-sm:8px`, `--radius-md:16px`, `--radius-lg:28px`; `--shadow-sm:0 2px 16px rgba(74,74,90,0.06)`, `--shadow-md:0 12px 40px rgba(74,74,90,0.10)`; `0.5px solid var(--border-default)` hairline borders; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:250ms ease`, `--transition-normal:800ms ease`, `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; staggered 800ms hero fade-in on load & IntersectionObserver scroll fade-ins; transition specific properties rather than `all`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Cormorant Garamond',serif`, `--font-base:'Cormorant Garamond',serif` (weights 300, 300 italic, 400; display & body at weight 300, `--tracking-wide:0.08em`, light subtle `text-shadow` on large headings), `--font-ui:'Jost',sans-serif` (weights 300, 400 for small UI text only: buttons, labels, form errors, footer links)
- scale: oversized Cormorant 300 display headings, Jost small UI copy; collapse multi-column rows below `~48em`
- icons: Google Material Symbols Outlined (weight 200, thin look: `dark_mode`, `light_mode`, `progress`, `expand_more`, `menu`, `format_quote`, `check`, `mail`, `public`, `rss_feed`); no inline SVGs, local files, or emojis

## COMPONENT OVERRIDES
- btn: Jost 300 uppercase wide-tracked, `--radius-sm`; `.btn--primary` Dusty Rose fill + dark text >=4.5:1; `.btn--ghost` transparent + `0.5px` hairline border + `backdrop-filter:var(--blur-glass)`; `:focus-visible` `outline:2px solid var(--primary); outline-offset:3px` (never rely on 0.5px border); `.is-loading` spinning `progress` icon; define `.btn--danger` only if destructive actions added
- card: `.card` uses `var(--surface-glass)`, `backdrop-filter:var(--blur-glass)`, `0.5px solid var(--border-default)`, `--radius-lg`, generous padding; `.card--featured` uses stronger glass + slight elevation; `.card--skeleton` & `.card--empty`
- other: `.field` input wrapper with hairline borders (except focus ring); `.accordion` via `grid-template-rows:0fr->1fr` at `--transition-fast` + `expand_more` 180deg rotation; decorative layers opacity `0.3-0.6`; vanilla hand-written CSS (`tokens -> base/reset -> layout -> components -> utilities`), no frameworks

## SECTIONS
- header: sticky glass-blurred backdrop, hairline bottom border; Cormorant wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ) with `scroll-margin-top`, theme toggle (`dark_mode`/`light_mode`), mobile disclosure `menu` button (`aria-expanded`/`aria-controls`)
- hero: `min-height:88vh`, centered flex column; `aria-hidden` CSS radial-gradient orbs (Dusty Rose, Pale Lavender, Pale Sky, opacity 0.3-0.6, soft blur, feathered `mask-image`/gradient fades); oversized Cormorant 300 headline (`0.08em` tracking + light `text-shadow`), subcopy, `.btn--primary` + `.btn--ghost`, staggered 800ms load fade, floating scroll-cue icon
- features: 3 cards (1 col -> 3 cols >=48em), Material icon inside soft glass chip, title, 2-3 line copy, staggered scroll fade
- how_it_works: 3 steps with oversized Cormorant numerals (`01`/`02`/`03`), Material icon, title, short text; delicate connecting hairline (horizontal desktop, vertical mobile)
- testimonials: 3 quote cards, Cormorant 300 italic quote + `format_quote` icon, CSS-gradient circular initials avatar, name, role
- pricing: 3 tiers; middle `.card--featured` (stronger glass, slight elevation, `"Most Loved"` badge in Soft Gold); large Cormorant price, `check` list, `.btn--primary` on featured / `.btn--ghost` on others
- faq: 5-6 accordion items inside a glass panel
- cta: full-bleed glass panel over soft gradient wash; headline, `.field` email form, submit showing loading -> success/error (`aria-live`), privacy microcopy
- footer: hairline top border; brand wordmark + 1-line blurb, link groups (Explore, Company, Legal), text contact/social links with generic Material icons (`mail`, `public`, `rss_feed`), dynamic copyright year

## DO / DONT
- do: use `0.5px` hairline borders & `backdrop-filter:var(--blur-glass)`; keep Jost strictly for small UI text; use `2px` focus outline instead of hairline border; verify light Mist White & dark Moonlit AA contrast
- dont: use `#ffffff`, inline `<svg>`, external images, or CSS frameworks; animate on `prefers-reduced-motion` (show all content immediately)
