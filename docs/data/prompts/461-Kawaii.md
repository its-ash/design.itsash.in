# THEME: Kawaii
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Japanese cute culture (1970s-present); pastel, rounded (24-32px radii), adorable, cartoon-like, soft, bubbly, friendly; bouncy overshoot physics, soft pastel gradients, kawaii face mascots (dot eyes, tiny mouth, blush), sparkle/star motifs, gentle wobble, cloud dividers; hand-authored custom CSS, BEM only
- brand: coherent kawaii English concept (e.g. "Mochi - the cutest way to plan your day", planner app); bubbly, friendly English voice

## TOKENS
- light: `--primary:#FFB6C1` (Pastel Pink); `--secondary:#ADD8E6` (Pastel Blue); `--accent-yellow:#FFFACD`; `--accent-mint:#B2F2BB`; `--accent-lavender:#D8B4FE`; `--accent-peach:#FFDAB9`; `--accent-grey:#E8E8E8`; `--bg-primary:#FFF5F5` (never `#ffffff`); `--bg-secondary:#FFFACD`; `--bg-card:#FEFEFE`; `--text-primary:#5A4A5A` (Soft Plum; always pair with pastel fills, never white body text on pastels); `--text-secondary:#8A7590`; `--text-success:#2F7D5D`; `--text-error:#D94A6E`; `--border-default:#FFB6C1`; `--border-success:#B2F2BB`; `--border-error:#FF9FB6`
- dark: mandatory despite source "Not Recommended" note; soft deep-plum night palette via `.dark` on `<html>` and `@media (prefers-color-scheme: dark){:root:not(.light){...}}`, `localStorage` key `kawaii-theme`; `--bg-primary:#2B2233`; `--bg-secondary:#352A40`; `--bg-card:#3C3048`; `--text-primary:#FFF5F5`; `--text-secondary:#D9C7DC`; `--text-success:#8FE3B8`; `--text-error:#FF9FB6`; `--border-default:rgba(255,182,193,0.45)`; `--border-success:rgba(178,242,187,0.5)`; `--border-error:rgba(255,159,182,0.6)`; `--shadow-sm:0 4px 12px rgba(0,0,0,0.35)`; `--shadow-md:0 8px 24px rgba(0,0,0,0.5)`; keep pastel `--primary`/`--secondary`/`--accent-*` unchanged
- shape: `--radius-sm:16px`; `--radius-md:24px`; `--radius-lg:32px`; `--radius-pill:999px`; `--shadow-sm:0 4px 12px rgba(255,182,193,0.2)`; `--shadow-md:0 8px 24px rgba(255,182,193,0.35)`; `--spacing-gap:1.5rem`; `.container` max-width `1200px` with `clamp()` padding
- motion: `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)` (bouncy overshoot); `--transition-fast:150ms cubic-bezier(0.34,1.56,0.64,1)`; `--transition-normal:300ms cubic-bezier(0.34,1.56,0.64,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; required keyframes `wobble` (+-2.5deg rotate 0.5s), `float` (translateY +-8px), `twinkle` (opacity/scale), `shimmer`, `spin`; disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-heading:'Nunito', sans-serif` (700-800), `--font-base:'Quicksand', sans-serif` (500-700)
- scale: fluid `clamp()`, Nunito 800 hero `h1`, bold 700 `.btn`
- icons: Google Material Symbols Rounded (`FILL 1`) for all functional icons: `cruelty_free`, `favorite`, `auto_awesome`, `check_circle`, `star`, `expand_more`, `dark_mode`, `light_mode`, `menu`, `close`, `mail`, `person`, `celebration`, `error`, `task_alt`, `palette`, `forum`, `share`, `arrow_forward`; exception: bespoke inline SVGs permitted ONLY for custom kawaii face mascots, cloud dividers, and sparkle/star art (`aria-hidden="true"`, `pointer-events:none`)

## COMPONENT OVERRIDES
- btn: `--radius-pill`, 2px border, `padding:0.75rem 1.75rem`, weight 700; `.btn--primary` (pink fill, plum text), `.btn--secondary` (pastel blue, plum text), `.btn--ghost` (transparent, pink border), `.btn--danger` (deep rose); hover `translateY(-2px) scale(1.03)` + `--shadow-md` bouncy; focus 3px `--accent-lavender` outline; active `scale(0.97)`; `.btn--is-loading` `::after` CSS border spinner (fixed `min-width`); `.btn--success` (mint) / `.btn--error` (rose)
- card: `--bg-card`, 2px `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` bouncy; `:focus-within` lavender border + soft ring; `.card--skeleton` shimmer; `.card--empty` Material Symbol in pastel circle
- other: `.input-group` `--radius-md` 2px border, lavender focus ring, mint+`check_circle` valid, rose+`error` invalid, friendly copy ("Yay! You're on the list!" + `celebration`); FAQ uses `<button class="faq-item__question" aria-expanded aria-controls>` + `role="region"` + `expand_more` 180deg rotation + `grid-template-rows:0fr->1fr`

## SECTIONS
- header: sticky translucent `backdrop-filter` bar; `cruelty_free` bunny in pink circle + Nunito wordmark, nav links, theme toggle, "Get Started" CTA; mobile `menu` dropdown (`--z-dropdown`)
- hero: 2-col flex (`text | mascot`); Nunito 800 `h1` with pastel marker underline on one accent word, `--text-secondary` subcopy, `.btn--primary` "Get Started" + `.btn--ghost` "See How It Works"; right: kawaii cloud mascot SVG (`float` + `wobble`), `auto_awesome` sparkles (`twinkle`), low-opacity floating pastel blobs (pink/blue/mint); bottom cloud-shaped SVG divider
- features: 3 `.card`s with Material Symbol in pastel circle rotating `--primary` / `--secondary` / `--accent-mint` or lavender; hover bounce
- how_it_works: 3 steps with numbered pastel badges (1/2/3), Material icon, title, desc, dashed connector line (hidden on mobile)
- testimonials: 3 `.card`s (optional playful +-1deg tilt), pastel avatar circle (`person` or initials), quote, name+role, 5 `star` icons (`aria-label="Rated 5 out of 5 stars"`)
- pricing: 3 equal-height `.card`s (`align-items:stretch`); middle `.card--featured` with lavender "Most Popular" pill badge, slight scale/lift, pink glow shadow, `.btn--primary` (others `.btn--ghost`/`.btn--secondary`); mint `check_circle` feature lists
- faq: 5-6 product Q&As via accessible `<button aria-expanded>` accordion
- cta: full-width `.card`-style panel with `linear-gradient(135deg,#FFB6C1,#D8B4FE,#ADD8E6)` at reduced opacity over `--bg-card` (deep-plum-tinted in dark), sparkles, headline, email capture (loading -> success)
- footer: cloud divider above; `--bg-secondary` bg; brand+tagline, 3 link cols (Product, Company, Support), social row (`mail`, `forum`, `share`), copyright with pink `favorite` icon; hover `--primary` with bouncy underline

## DO / DONT
- do: pair pastel fills with `--text-primary` (Soft Plum); mark mascots/sparkles/clouds/blobs `aria-hidden="true"` and `pointer-events:none` and disable under reduced motion
- dont: white body text on pastel fills, `#ffffff` (use `#fefefe`), inline SVG for functional icons
