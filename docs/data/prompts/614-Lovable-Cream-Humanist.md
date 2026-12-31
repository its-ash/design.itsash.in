# THEME: Lovable Cream Humanist
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Approachable Dev Tool; warm cream notebook canvas (`#f7f4ed`), shadcn-inspired uncluttered compositions, humanist rounded sans, opacity-driven grays, inset button shadows, pill icon chips; light cream is the default primary experience, with mandatory warm-dark companion.
- brand: Realistic English AI/dev-tool product; genuine marketing copy only, zero lorem ipsum.

## TOKENS
- light: `--primary:#1c1c1c`; `--secondary:#5f5f5d` (muted gray, sole solid gray exception for body text); `--bg-primary:#f7f4ed` (cream canvas); `--bg-secondary:#fcfbf8` (off-white cards/elevated); `--text-primary:#1c1c1c`; `--text-secondary:#5f5f5d`; `--text-faint:rgba(28,28,28,0.55)`; `--text-success:#15803d`; `--text-error:#b91c1c`; `--border-default:#eceae4` (warm cream); `--border-interactive:rgba(28,28,28,0.4)`; `--border-error:rgba(185,28,28,0.5)`; `--border-success:rgba(21,128,61,0.5)`; `--tint:rgba(28,28,28,0.04)`; `--tint-hover:rgba(28,28,28,0.08)`; `--ring-blue:#3b82f6`; all light grays derived from `rgba(28,28,28,alpha)`.
- dark: Warm-dark mirror via `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary:#1c1c1c`; `--bg-secondary:#262625`; `--text-primary:#f7f4ed`; `--text-secondary:rgba(247,244,237,0.64)`; `--border-default:rgba(247,244,237,0.12)`; `--border-interactive:rgba(247,244,237,0.4)`; `--tint:rgba(247,244,237,0.06)`; all dark grays derived from `#f7f4ed` transparencies; primary button inverts to cream bg + charcoal text preserving inset shadow.
- shape: `--radius-sm:6px` (buttons/inputs); `--radius-md:12px` (cards); `--radius-lg:16px` (CTA panel); `--radius-pill:9999px` (badges/icon pills); `--shadow-sm:0 1px 2px rgba(28,28,28,0.05)`; `--shadow-md:0 4px 12px rgba(28,28,28,0.08)`; `--shadow-inset-button:rgba(255,255,255,0.2) 0px 0.5px 0px 0px inset, rgba(0,0,0,0.2) 0px 0px 0px 0.5px inset`; `--spacing-gap:1.5rem`; max-width container ~1152px; `--z-dropdown:1000`, `--z-modal:1050`, `--z-toast:1100`.
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Nunito Sans', system-ui, sans-serif` (Google Fonts variable weight 200-1000, rounded humanist terminals; `system-ui` fallback only).
- scale: Display H1 `clamp(2.25rem, 5vw, 3.75rem)` (60px desktop), weight 600, tracking `-1.5px`; body `--font-weight-body:480`; fluid `clamp()` scale throughout.
- icons: Google Material Symbols (Rounded); theme toggle swaps `light_mode` / `dark_mode`; checkmarks in pricing/forms, rotating chevron in FAQ.

## COMPONENT OVERRIDES
- btn: `.btn-primary` charcoal bg (`#1c1c1c` light / cream dark), cream/charcoal text, `--shadow-inset-button`, 6px radius; `.btn-ghost` transparent bg, `1px solid --border-interactive`, hover `--tint`; focus ring `0 0 0 2px var(--bg-primary), 0 0 0 4px var(--ring-blue)`; `.btn-danger` distinct in both themes.
- card: `--bg-secondary`, `1px solid --border-default`, 12px radius, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; focus-within border shifts to `--border-interactive`; empty state uses `.pill-icon` + guidance text.
- other: Naming: BEM for component classes (`.hero__title`, `.pricing-card--featured`, `.accordion__item`) + Tailwind CSS for layout utilities only (shadcn-inspired subtle borders/muted surfaces); `.pill-icon` (9999px); `.input-group` with 6px input radius, `--bg-secondary`, `--border-default`, blue focus ring; FAQ native `<button>` + `role="region"` panel with 180deg chevron rotation and smooth CSS height transition (no FAQ modals).

## SECTIONS
- header: Sticky translucent cream bg with backdrop blur + `--border-default` bottom edge; logo (`.pill-icon` + wordmark), links (Features, How It Works, Pricing, FAQ), theme toggle, compact `.btn-primary` CTA; mobile hamburger (`aria-expanded`).
- hero: `--radius-pill` badge (`--tint` bg), H1 (60px / 600 / `-1.5px` tracking), `--text-secondary` subhead, `.btn-primary` + `.btn-ghost` side by side (stacked mobile), social-proof row; product mock built purely from styled HTML/CSS blocks (no external images).
- features: Heading + 1->3 col grid of `.card`s; each has 9999px `.pill-icon` (`--tint` bg + Material Symbol), title, description, hover lift.
- how_it_works: 3 numbered steps with pill number badges (1, 2, 3), connecting line on desktop, title + description.
- testimonials: 3+ cards with pure-CSS circular initials avatars (no images), quote, name, role (`--text-secondary`).
- pricing: 3 tiers; middle tier featured (inverted charcoal card or `--tint` + `--border-interactive` + "Most popular" pill badge, `.btn-primary`); others `.btn-ghost`; check Material Symbols; optional accessible monthly/yearly toggle (`aria-pressed` or radio group).
- faq: 5-6 realistic Q&A accordion items (native button + `role="region"`).
- cta: Full-width `--radius-lg` (16px) panel (charcoal or `--tint`), headline, supporting text, email capture `.input-group` with validation + `aria-live` inline success.
- footer: `--border-default` top edge, logo + tagline, link columns (Product, Company, Resources, Legal), Material Symbol social links with `aria-label`, copyright.

## DO / DONT
- do: Express all light grays as `rgba(28,28,28,alpha)` (except `--secondary`) and dark grays as `rgba(247,244,237,alpha)`; use `#fefefe` if a near-white is required; keep `theme-color` meta synced to active theme.
- dont: Never use pure `#ffffff` background in light mode; never introduce foreign hex grays; never mix non-BEM naming with component classes; never use `system-ui` as primary font or inline SVGs/emojis as icons.
