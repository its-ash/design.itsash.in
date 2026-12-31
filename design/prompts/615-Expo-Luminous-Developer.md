# THEME: Expo Luminous Developer
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luminous Canvas, Pill Geometry, Strict Monochromatic, Gallery Spacing (96px+), Inter Full Range; cool-white gallery (`#f0f0f3`) where product screenshots are the sole color source; `#000000` reserved for headlines and primary CTAs; luminous-first default with mandatory Quasi-Black (`#1c2024`) dark adaptation.
- brand: Cross-platform developer tool in genuine English copy; CSS-built monochrome hero screenshot mock is the sole allowed placeholder.

## TOKENS
- light: `--primary:#000000`; `--secondary:#fefefe`; `--bg-primary:#f0f0f3` (Cloud Gray canvas); `--bg-secondary:#fefefe` (floating cards/nav); `--bg-inverse:#000000` (Final CTA); `--text-primary:#1c2024`; `--text-heading:#000000`; `--text-secondary:#60646c`; `--text-muted:#b0b4ba`; `--text-on-inverse:#ffffff`; `--accent:#0d74ce` (inline links + focus rings ONLY); `--text-success`/`--border-success:#1a7f37`; `--text-error`/`--border-error:#c5221f`; `--border-default:#e0e1e6`.
- dark: `@media (prefers-color-scheme: dark)` overridden by `.dark`/`.light` class via `localStorage`; `--primary:#fefefe`; `--secondary:#262b31`; `--bg-primary:#1c2024` (Quasi-Black); `--bg-secondary:#262b31`; `--bg-inverse:#fefefe`; `--text-primary:#fefefe`; `--text-heading:#ffffff`; `--text-secondary:#b0b4ba`; `--text-muted:#878c94`; `--text-on-inverse:#1c2024`; `--accent:#5aa4e6`; `--text-success`/`--border-success:#4caf7d`; `--text-error`/`--border-error:#f28b82`; `--border-default:#343941`.
- shape: `--radius-sm:6px` (buttons); `--radius-md:24px` (containers/cards); `--radius-lg:9999px` (pills); `--shadow-sm:0 3px 6px rgba(0,0,0,0.08)` light / `0 3px 6px rgba(0,0,0,0.45)` dark (whisper resting); `--shadow-md:0 12px 32px rgba(0,0,0,0.10)` light / `0 12px 32px rgba(0,0,0,0.55)` dark; `--spacing-gap:1.5rem`; `--section-gap:clamp(96px, 10vw, 128px)` (gallery rhythm); `.container` max-width ~1120px; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; optional `IntersectionObserver` scroll-reveal adding `.is-visible` (visible by default without JS, disabled under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (Google Fonts weights 400;500;600;700;800;900, sole typeface).
- scale: `.display-xl` `clamp(44px,7vw,64px)` / 900 / `-3px` tracking at 64px (~`-0.047em`); `.display-lg` `clamp(36px,5vw,48px)` / 800 / `-2.4px` at 48px; `.display-md` `clamp(30px,4vw,40px)` / 800 / `-1.6px` at 40px; `.heading-lg` 28px / 700 / `-0.8px`; `.heading-md` 20px / 700 / `-0.3px`; body 17px / 400 / normal.
- icons: Google Material Symbols (Rounded); nav `deployed_code`; theme `dark_mode`/`light_mode`; mobile `menu`/`close`; hero `arrow_forward`; features `devices`, `bolt`, `cloud_upload`; quote `format_quote`; pricing `check`; FAQ `expand_more`; footer `arrow_outward`; loading `progress`.

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`--primary` fill, `--text-on-inverse`, 6px radius); `.btn-secondary` (`--secondary` fill, 1px `--border-default`, `--text-primary`); `.btn-pill` modifier (9999px radius for hero CTAs); `.btn-danger` distinct in both themes; cobalt `--accent` `0 0 0 3px` focus ring; state classes `.is-loading`, `.is-disabled`, `.is-success`, `.is-error`.
- card: `.card` (`--bg-secondary`, 24px radius, 1px `--border-default`, `--shadow-sm`); hover `translateY(-2px)` + `--shadow-md`; ship `.card--skeleton` shimmer and `.card--empty` classes in CSS.
- other: Naming: fixed kebab-case class set (`.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`, `.btn-pill`, `.card`, `.badge`, `.input-group`, `.faq-item`, `.section`, `.container`, `.panel-inverse`, `.is-*`) + Tailwind Play CDN (layout utilities only; minimal inline Tailwind config mapping CSS vars permitted); FAQ `.faq-trigger` + `grid-template-rows: 0fr -> 1fr` + 180deg `expand_more` rotation (no modals in scope).

## SECTIONS
- header: Sticky frosted `--bg-secondary` + `--border-default` bottom; `deployed_code` logo + wordmark, links (Features, How It Works, Pricing, FAQ), theme toggle, `.btn-primary` CTA; mobile `menu`/`close` dropdown (`--z-dropdown`).
- hero: Gallery-spaced; `.badge` pill ("Now with over-the-air updates"), `.display-xl` (`-3px` tracking), `--text-secondary` subhead, two `.btn-pill` CTAs (`.btn-primary` "Start building" + `.btn-secondary` "Read the docs" + `arrow_forward`); below: `.card` holding CSS-built monochrome product-screenshot mock (browser dots + gray content blocks).
- features: `.display-md` heading + intro; 1->3 col grid of `.card`s with 9999px muted-surface pill chip (`devices`, `bolt`, `cloud_upload`), `.heading-md` title, `--text-secondary` copy.
- how_it_works: 3 steps ("01", "02", "03" black pill number chips), `.heading-md` title, short copy (create project -> instant previews -> ship to stores with OTA); desktop horizontal row connected by `--border-default` line, vertical mobile.
- testimonials: 3 `.card`s with `format_quote` icon, quote, initials avatar in 9999px circle, 600-weight name, `--text-muted` role; strictly monochrome.
- pricing: 3 `.card` tiers (e.g. Hobby $0, Pro $19/mo, Team $49/mo); middle tier featured ("Most popular" `.badge`, `--text-heading` border, `--shadow-md`, `.btn-primary`; others `.btn-secondary`); `check` icons; 800-weight tight-tracked prices.
- faq: 5-6 questions (platforms, native code, update shipping, offline, billing) via `grid-template-rows` accordion.
- cta: `.panel-inverse` locally flipping `--bg-secondary`, `--text-primary`, `--border-default` on `--bg-inverse` (black light / `#fefefe` dark); `.display-lg` headline, `.input-group` email capture, `.btn-primary` submit (idle -> `.is-loading` -> `.is-success` or `.is-error`), one-line `--text-muted` privacy microcopy.
- footer: `--bg-secondary`, 3-4 link columns (Product, Resources, Company, Legal) in `--text-secondary` hovering to `--accent`, text social links with `arrow_outward` (no brand SVGs), bottom bar with logo, copyright, `--text-muted` note.

## DO / DONT
- do: Keep UI strictly grayscale except `--accent` for inline links/focus rings and functional success/error/danger states; use `#fefefe` for near-white backgrounds (`#ffffff` only as text on dark/black).
- dont: Never use `#ffffff` as a background; never use `--accent` or semantic colors decoratively; never mix BEM into the fixed kebab-case class set; never add modals or inline SVGs.
