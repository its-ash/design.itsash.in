# THEME: Claymorphism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Soft, playful, toy-like, chunky, bubbly claymorphism; 3-4px thick borders, double inner+outer shadows, 16-24px radii, pastel-to-pastel gradients, squishy micro-interactions.
- brand: Fictional kids' creative-app / playful creative-tool product (e.g., "Squishly - a squishy 3D story-building studio for curious kids"); playful, benefit-driven English copy; zero lorem ipsum; strict BEM naming (`.clay-card`, `.clay-card__icon`, `.clay-card--featured`, `.btn--primary`, `.input-group__error`).

## TOKENS
- light: `--primary:#FDBCB4` (Soft Peach); `--secondary:#ADD8E6` (Baby Blue); `--accent-mint:#98FF98`; `--accent-lilac:#E6E6FA`; `--bg-primary:#FBF3EC` (warm pastel cream, never `#ffffff`); `--bg-secondary:#FEFEFE` (card surface only); `--text-primary:#4A3B44` (deep plum); `--text-secondary:#8A7683` (muted mauve); `--text-on-accent:#4A3B44` (on pastel surfaces); `--text-success:#2E7D5B`; `--text-error:#C25450`; `--border-default:#EFC3BB`; `--border-success:#8FD9B4`; `--border-error:#EBA6A2`; `--gradient-primary:linear-gradient(135deg, #FDBCB4 0%, #F7CDC4 45%, #ADD8E6 100%)`; `--gradient-hero:linear-gradient(135deg, #FDBCB4 0%, #E6E6FA 55%, #ADD8E6 100%)`; `--gradient-mint:linear-gradient(135deg, #98FF98 0%, #ADD8E6 100%)`.
- dark: `.dark` and `@media (prefers-color-scheme: dark) { :root:not(.light) { ... } }`; `localStorage` key `clay-theme` (`light`/`dark`); `--bg-primary:#2B2633` (deep plum-charcoal); `--bg-secondary:#37303F`; accents deepened/desaturated 20-30%: `--primary:#E79B90`, `--secondary:#8FC0D6`, `--accent-mint:#7BD98F`, `--accent-lilac:#C9C2E8`; `--text-primary:#F4EEF3`; `--text-secondary:#B9ABC0`; `--border-default:#4C4256`; adjust `--text-on-accent` for AA contrast; re-tinted clay shadows (inner highlight `rgba(255,255,255,.07)`, outer drop `rgba(0,0,0,.45)`).
- shape: `--radius-sm:16px`, `--radius-md:20px`, `--radius-lg:24px` (`999px` pill for badges/chips only); `--clay-border:3px`, `--clay-border-chunky:4px` (no 1px hairlines except focus ring); `--clay-shadow:inset -2px -2px 8px rgba(255,255,255,.85), 4px 4px 8px rgba(178,148,160,.35)`; `--clay-shadow-hover:inset -2px -2px 8px rgba(255,255,255,.85), 6px 6px 14px rgba(178,148,160,.45)`; `--clay-shadow-pressed:inset 3px 3px 8px rgba(74,59,68,.18), 1px 1px 3px rgba(178,148,160,.30)`; `--shadow-sm:4px 4px 8px rgba(178,148,160,.25)`; `--shadow-md:8px 8px 18px rgba(178,148,160,.35)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:200ms ease-out` (press/hover); `--transition-normal:300ms ease-out`; `--ease-standard:ease-out`; `--ease-bounce:cubic-bezier(0.34, 1.56, 0.64, 1)`; hover `translateY(-2px)` + `--clay-shadow-hover` (`--ease-bounce`); active `scale(0.97)` + `--clay-shadow-pressed` (`--transition-fast`); floating blobs/chips `translateY` +-8px, 6-8s `ease-in-out infinite alternate` staggered; `IntersectionObserver` `.is-visible` (JS hides pre-reveal state only); disable float/bounce/reveal/spin under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Baloo 2", "Nunito", sans-serif` (Google Fonts, 600-700); `--font-base:"Nunito", sans-serif` (Google Fonts, 400-700).
- scale: fluid `clamp()` sizing from 320px up.
- icons: Google Material Symbols Rounded (`font-variation-settings` fill/weight); `light_mode`/`dark_mode` toggle, `menu`, `progress_activity`, `check_circle`, `error`, `star`/`star_half`, `expand_more`, `close`; zero inline SVG, zero emoji icons, zero external images (initials in clay circles for avatars).

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger` (clay-red gradient, distinct in light/dark); `--clay-border-chunky` (4px) solid `--border-default`, `--radius-md`, `--gradient-primary`, `--text-on-accent`, `--clay-shadow`; focus `outline: 3px solid var(--secondary); outline-offset: 3px`; `.is-loading` hides label via `visibility` and centers spinning `progress_activity`.
- card: `.clay-card` (`--bg-secondary`, `--clay-border` 3px `--border-default`, `--radius-lg`, `--clay-shadow`, `--spacing-gap` padding); focus-within shifts border to `--secondary`; `.clay-card--featured` (4px border, `--shadow-md`, desktop `translateY(-4px)`); `.clay-card--skeleton` shimmer; `.clay-card--empty`.
- other: clean custom CSS in `@layer tokens, base, layout, components, utilities` (no Tailwind CDN script tag); `.input-group` + `.input` (same 3px focus ring); `.toast` clay pill/card bottom fixed max 3 stacked 4s auto-dismiss; FAQ `<button>` + `grid-template-rows: 0fr -> 1fr`; optional plan-details modal (`--z-modal`) or pricing button loading->success + toast.

## SECTIONS
- header: sticky (elevated clay shadow on scroll); clay logo mark + brand name, 5 nav links (Features, How It Works, Testimonials, Pricing, FAQ), `clay-theme` toggle, primary CTA; <768px `menu` hamburger -> clay dropdown (`--z-dropdown`, `Esc` + link-click close).
- hero: 2-col desktop (`align-items: center`), stacked mobile; left: clay pill badge, `<h1>` `--font-display`, subheadline, primary + secondary CTAs, trust row (5 `star` icons + e.g. "Loved by 10,000+ junior creators"); right: layered clay composition (1 large clay card + 2-3 floating clay chips with Material Symbols, `aria-hidden`, staggered float).
- features: 3 `.clay-card` grid (3->1 cols); distinct pastel clay icon chip per card (peach, baby blue, mint/lilac) + Material Symbol, `<h3>`, benefit copy.
- how_it_works: 3 steps with numbered clay circle badges (1, 2, 3, distinct pastels), `<h3>`, copy; desktop horizontal flex row joined by soft dashed CSS pseudo-element connector; mobile vertical stack with vertical connector.
- testimonials: 3 `.clay-card`s with quote, `star`/`star_half` row (`aria-label`), clay initials avatar circle, name, role.
- pricing: 3 `.clay-card`s; middle `.clay-card--featured` with "Most Popular" badge, 4px border, `--shadow-md`; 4-5 `check_circle` features; CTA (`.btn--primary` featured, `.btn--secondary` others) triggering loading->success + toast; reassurance line below ("Cancel anytime. No squishy commitments.").
- faq: 4-6 real questions in clay accordion list items (`grid-template-rows` height transition, rotating `expand_more`).
- cta: large `--gradient-hero` clay panel, centered column: `<h2>`, supporting copy, validated email `.input-group` form (loading -> success/error + `aria-live` + toast), `aria-hidden` floating blobs.
- footer: top row brand + tagline + social icon clay circles; 3 link columns (Product, Company, Support); bottom copyright + Privacy/Terms.

## DO / DONT
- do: organize custom CSS in native `@layer` cascade; keep all decorative blobs/chips `aria-hidden`; validate Final CTA email client-side.
- dont: include Tailwind CDN or extra `<script>` tags; use 1px hairlines (except focus ring), harsh saturated colors, external images, emoji icons, or inline SVGs.
