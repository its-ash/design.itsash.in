# THEME: Luxury Chic Minimalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalist luxury fashion e-commerce, timeless elegance (2026+), Luxury & Editorial; generous whitespace, large-scale imagery, discreet nav, slow transitions, refined English editorial copy
- brand: Original luxury fashion maison; hand-authored `style.css` (no framework); BEM naming (`.hero__title`, `.card__title`, `.btn--gold`, `.pricing-card__badge`) preserving exact classes `.nav-elegant`, `.campaign-video`, `.product-grid`

## TOKENS
- light: `--primary: #D4AF37` (Soft Gold: accents, hairlines, featured borders, CTAs, large display numerals; fails small-text contrast on light bg); `--secondary: #36454F` (Charcoal Gray); `--bg-primary: #F8F8F8` (Off-White; never `#ffffff`); `--bg-secondary: #F5F5DC` (Beige alternating bands); `--bg-surface: #FEFEFE` (cards; never `#ffffff`); `--text-primary: #000000`; `--text-secondary: #36454F`; `--text-success: #228B22` (Forest Green); `--text-error: #A63D40` (muted oxblood red); `--border-default: #E0E0E0`; `--border-error: #A63D40`; `--border-success: #228B22`
- dark: Noir variant (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, mandatory despite source omission): `--bg-primary: #0A0A0A`; `--bg-secondary: #161616`; `--bg-surface: #1C1C1E`; `--text-primary: #F8F8F8`; `--text-secondary: #C9CDD1`; `--primary: #E5C558` (brightened gold); `--border-default: #2A2A2A`; re-pair success/error contrast
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px` (near-square luxury radii); `--shadow-sm`, `--shadow-md` (soft diffuse low-opacity); `--spacing-gap`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 0.25s ease-in-out`; `--transition-normal: 0.5s ease-in-out` (signature slow timing); `--ease-standard: ease-in-out`; initial ~800ms shimmer skeleton on `.product-grid` cards and hero media

## TYPOGRAPHY & ICONS
- fonts: `--font-heading: "Playfair Display", serif` (400, 500, 600, italic; headlines, pull-quotes); `--font-base: "Inter", sans-serif` (or Jost; 300, 400, 500; body, nav, UI)
- scale: fluid `clamp()` typography and spacing; uppercase letter-spaced sans-serif button labels
- icons: Google Material Symbols Outlined exclusively (`checkroom`, `diamond`, `workspace_premium`, `local_shipping`, `star`, `check`, `close`, `arrow_forward`, `mail`, `light_mode`, `dark_mode`, `add`, `remove`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--gold`, `.btn--outline`, `.btn--dark`, `.btn-danger`; uppercase letter-spaced sans-serif labels; focus ring using `--primary`; loading spinner demonstrated on newsletter and consultation form submits
- card: `.card` on `--bg-surface`, `1px solid var(--border-default)`, `--shadow-sm`, `--radius-md`; hover `translateY(-2px)` + `--shadow-md` + gold hairline border reveal, card image scales `1.03` inside `overflow: hidden`; `:focus-within` highlights gold border; ~800ms shimmer skeleton on `.product-grid` and `.campaign-video`
- other: `.input-group` (footer newsletter + consultation modal); "Private Consultation" modal (`--transition-normal` fade + scale) opened by Final CTA and hero secondary CTA

## SECTIONS
- header: `.nav-elegant` sticky, `background: #F8F8F8` (token-driven), `border-bottom: 1px solid #E0E0E0`, discreet serif wordmark, sans-serif links with gold hairline underline reveal on hover, theme toggle (`light_mode`/`dark_mode`), refined bag icon; mobile hamburger (`aria-expanded`) at `--z-dropdown`
- hero: near-full-viewport editorial composition; large Playfair Display `clamp()` headline, refined subcopy, primary gold CTA "Explore the Collection" + secondary outline CTA "Book a Private Consultation" (opens modal); `.campaign-video` large media block (`https://picsum.photos` fixed seed with grayscale/duotone filter, `object-fit: cover`, initial shimmer)
- features: `.product-grid` 3 cards: Curated Selection (`diamond`), Atelier Craftsmanship (`workspace_premium`), White-Glove Delivery (`local_shipping`); each includes a small `picsum.photos` editorial image with `1.03` hover zoom
- how_it_works: 3 steps with oversized gold serif numerals (`01`, `02`, `03`) connected by hairline rules on desktop, vertical timeline on mobile
- testimonials: `--bg-secondary` (`#F5F5DC`) beige editorial band; italic Playfair pull-quotes in `blockquote`/`cite`, `star` icons
- pricing: 3 tiers (Essential, Signature, Couture); middle tier featured with gold border and "Most Exclusive" badge; `check` feature lists; buttons demonstrate full state suite
- faq: accessible accordion with rotating gold `add`/`remove` icons
- cta: full-width charcoal (`#36454F`) editorial band, off-white serif headline, gold button opening Private Consultation modal
- footer: hairline top border; 4 secondary link columns (Maison, Client Care, Shop, Legal), social Material icons, newsletter `.input-group` with `aria-live` feedback, copyright line

## DO / DONT
- do: preserve exact `.nav-elegant`, `.campaign-video`, `.product-grid` classes alongside BEM; use fixed-seed `https://picsum.photos` URLs; default flex `align-items: center`; apply `0.5s ease-in-out` motion token
- dont: never use pure `#ffffff` bg/surface; never use `#D4AF37` gold for small text on light bg; no CSS frameworks, raw SVGs, emoji, local icon files, or lorem ipsum
