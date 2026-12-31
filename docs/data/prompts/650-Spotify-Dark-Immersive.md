# THEME: Spotify Dark Immersive
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 near-black immersive music streaming UI; `#1ed760` Spotify Green as sole functional accent; pill + circle geometry; heavy dark drop shadows; album art as sole ambient color source
- brand: fictional streaming brand (name, tagline, CSS-type 800 wordmark); English copy; never reproduce Spotify logo, wordmark, or trademarked assets

## TOKENS
- light: light mode "Not Recommended" (no light palette); header toggle switches Default Dark (`:root`) <-> Pure Black/AMOLED (`.theme-black` overriding `--bg-primary:#000000`, `--bg-secondary:#0a0a0a`, `--bg-tertiary:#121212`); first visit defaults to Default Dark regardless of `prefers-color-scheme` + `localStorage` persistence
- dark: `--primary:#1ed760`; `--primary-hover:#1fdf64`; `--on-primary:#000000` (never white-on-green); `--bg-primary:#121212`; `--bg-secondary:#181818`; `--bg-tertiary:#1f1f1f`; `--text-primary:#ffffff`; `--text-secondary:#b3b3b3`; `--text-success:#1ed760`; `--text-error:#f3727f`; `--border-default:#4d4d4d`; `--border-success:#1ed760`; `--border-error:#f3727f`; focus-ring token from `--primary` with `--bg-primary` gap
- shape: `--radius-sm:4px`; `--radius-md:8px` (cards); `--radius-lg:16px`; `--radius-pill:9999px`; `--radius-circle:50%`; `--shadow-sm:0 8px 8px rgba(0,0,0,0.3)` (cards); `--shadow-md:0 8px 24px rgba(0,0,0,0.5)` (elevated/play controls); `--spacing-gap:1rem`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`; `::selection` green bg + black text; breakpoints 640/768/1024px; `scroll-margin-top` for sticky header

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Figtree` (`400;700;800`, `--font-base`, `system-ui` only as last fallback)
- scale: compact 10-24px UI range: micro-labels/eyebrows 10-12px uppercase 700 tracking `1.4px-2px` (buttons 12-14px, `1.6px` tracking); body `14-16px/400` sentence case (`>=14px` floor for functional body copy); card titles `16-18px/700`; `h2` up to `24px`; single exception: hero `h1` `clamp(32px,6vw,56px)` weight 800
- icons: Google Material Symbols Rounded (`play_arrow`/`pause` with `FILL 1`, `menu`, `check`, `error`, `expand_more`, `star`, `music_note` fallback, theme toggle icon)

## COMPONENT OVERRIDES
- btn: `.btn` pill (`--radius-pill`), uppercase, `letter-spacing:1.6px`, 700, 12-14px, `12px 24px` primary padding (`>=44px` target); `.btn--primary` `--primary`/`--on-primary`, hover `--primary-hover` + `--shadow-md`; `.btn--secondary` transparent, `1px --border-default`, hover border/text `#ffffff`; `.btn--icon` `--radius-circle`; `.btn-play` 48-56px circle, green bg, black `play_arrow` (toggles to `pause` + `aria-label` on click), hover `scale(1.06)`
- card: `--bg-secondary`, `--radius-md` (8px), `16-24px` padding, `--shadow-sm`, borderless default; hover `translateY(-2px)` + `--shadow-md` + `--bg-tertiary` + reveals/scales nested `.btn-play` (always keyboard-focusable); `:focus-within` highlights border/ring in `--primary`; `.skeleton` shimmer `#282828 -> #3a3a3a` on album art; failed image fallback (`music_note` + guidance)
- other: pill input in `--bg-tertiary` using inset border-shadow (`box-shadow:inset 0 0 0 1px var(--border-default)`, no `border`), focus swaps to `2px --primary`; FAQ `h3 > button.faq-item__trigger` on `--bg-secondary` (`--radius-md`, hover `--bg-tertiary`, multiple-open, `expand_more` rotates 180deg, `grid-template-rows:0fr->1fr`)

## SECTIONS
- header: sticky translucent `--bg-primary` with blur + scroll shadow class; 800 CSS-type wordmark; 12px uppercase tracked nav links (Features, How It Works, Pricing, FAQ) lifting to white; Default Dark / Pure Black toggle; green pill CTA "Start Free"; mobile `menu` dropdown panel (`--z-dropdown`)
- hero: uppercase micro-eyebrow; `h1` (`clamp(32px,6vw,56px)`, 800); 14-16px silver subcopy; green pill "Try Premium Free" + bordered pill "Explore Plans" (`#pricing`); collage of 3-4 `picsum.photos/seed/<unique-seed>/<w>/<h>.jpg` album-art cards (`8px` radius, `--shadow-md`) with overlapping 56px circular green `.btn-play`; 12px uppercase tracked silver stats row ("100M+ tracks · 600M+ listeners · New releases daily")
- features: `h2` + intro; 1->3 col `.card`s with Material icon in 48px `rgba(30,215,96,0.1)` circle (`--primary` glyph), 16-18px title, 14px silver copy (personalized daily mixes, offline downloads, cross-device sync)
- how_it_works: 1->3 col->stacked steps; 48px circular badge (green border or green fill + black numeral), title, 14px copy, optional 1px `--border-default` desktop connector
- testimonials: 3 cards; 48px circular seeded avatar (`picsum.photos`), 700 white name, 12px silver role, 14-16px quote, 5 `--primary` `star` icons
- pricing: Free ($0), Premium ($9.99/mo, featured), Family ($14.99/mo); featured card uses `--bg-tertiary`, `2px --border-success`, `--shadow-md`, "Most Popular" pill badge (green bg, black 10px uppercase tracked text), `scale(1.02)` desktop; 24px/700 price, green `check` lists, green primary CTA on Premium, outline elsewhere
- faq: intro + 6 accordion items (free tier contents, cancellation, device limits, student discount, offline mode, family sharing)
- cta: full-width elevated panel (`--bg-tertiary`, `--radius-lg` 16px, `--shadow-md`); `h2`, silver line, pill email `.input-group` + green pill "Get Started" (`>=1s` loading -> "You're on the list" + `check` toast via `aria-live`)
- footer: brand col (wordmark, tagline, 40px circular social buttons with `1px --border-default` hovering green); 3 secondary cols (Company: About/Careers/Press; Support: Help Center/Contact/Device Setup; Legal: Privacy/Terms/Cookies) in 12-14px silver->white; bottom bar with JS copyright year + brand name

## DO / DONT
- do: use BEM (`.hero__eyebrow`, `.pricing-card--featured`, `.faq-item__trigger`); pair green accents only with `#000000` text; use `inset` `box-shadow` (no `border`) on inputs; seed `picsum.photos` URLs for album art and avatars
- dont: never put white text on `#1ed760`; never ship a light mode; never use `border` on inputs, `10px` font on functional body copy (`>=14px`), or Spotify trademarks/assets
