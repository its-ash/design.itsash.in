# THEME: Premium Swiss Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalist, high-end Swiss grid with generous whitespace and 2026+ Quiet Luxury sensibility; strictly symmetrical layouts, charcoal ink on near-white paper, restrained soft-gold accents, subtle hover disclosures, controlled transitions.
- brand: Fictional luxury product brand (e.g., precision timepieces, leather goods, fragrance); original sophisticated English copy; seeded `https://picsum.photos` URLs in `.image-focus` frames with descriptive `alt`.

## TOKENS
- light: Default light experience: `--primary: #2F4F4F` (Charcoal Slate); `--secondary: #B8860B` (Soft Gold, sole accent); `--bg-primary: #fefefe` (replaces `#FFFFFF`); `--bg-secondary: #F5F5DC` (Beige alternating bands/cards); `--text-primary: #2F4F4F`; `--text-secondary: #6B6B6B`; `--text-success: #006400` (Dark Green); `--text-error: #A52A2A` (Brick Brown); `--border-default: rgba(47,79,79,0.15)`; `--border-error: #A52A2A`; `--border-success: #006400`; reserved accent `#000080` (Navy, max 1 use on entire page).
- dark: Overrides light-only source spec; `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` fallback ("quiet luxury" dark): `--bg-primary: #101414`; `--bg-secondary: #1A2020`; `--text-primary: #F5F5DC`; `--text-secondary: #A8A89E`; gold lightened to `#D4A017` for text; borders `rgba(245,245,220,0.14)`.
- shape: `--radius-sm: 2px`, `--radius-md: 2px`, `--radius-lg: 4px` (Swiss near-square corners); `--shadow-sm`, `--shadow-md: 0 8px 24px rgba(0,0,0,0.06)`; `--spacing-gap: 2rem`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`; verbatim `.section-divider-minimal` rule `border-top: 2px solid #B8860B`.
- motion: `--transition-fast: all 0.2s ease-in-out`; `--transition-normal: all 0.4s ease-in-out` (verbatim `transition: all 0.4s ease-in-out` baseline); `--ease-standard: ease-in-out`; `IntersectionObserver` `.is-visible` triggers 12px rise + fade with staggered children; `.image-focus` hover scales `1.02-1.03` with subtle desaturation shift.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', 'Helvetica Neue', Arial, sans-serif` (Google Fonts `Inter` 400/500/600 via `<link>` + `preconnect`, substituting Univers/Akzidenz-Grotesk); hierarchy via weight/scale only (600 headings, 400 body, 500 labels); slight negative tracking on display headings.
- scale: Verbatim `letter-spacing: 0.05em` on all uppercase micro-labels, buttons, and nav links; fluid `clamp()` sizing.
- icons: Google Material Symbols Outlined tuned light via `font-variation-settings`; inline SVGs, local files, and emoji forbidden.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (charcoal fill, near-white text), `.btn-secondary` (ghost: 1px charcoal border, transparent bg), `.btn-danger` (`#A52A2A` fill); uppercase label with `letter-spacing: 0.05em`; hover brightness shift + gold hairline reveal; focus-visible 2px gold outline, 3px offset; active `scale(0.97)`.
- card: `.card`, `.pricing-card`; `--bg-secondary` or paper surface, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + elevation + animating gold `border-top: 2px solid #B8860B`; focus-within gold border; feature cards reveal 1 extra detail line on hover AND `:focus-within`.
- other: Verbatim required classes: `.product-detail-grid` (MUST use Flexbox row->column <768px, NOT CSS Grid), `.image-focus`, `.section-divider-minimal`; lowercase hyphenated classes + `.is-*` states (`.is-visible`, `.is-open`, `.is-loading`); clean custom CSS in `@layer` blocks (`tokens`, `base`, `components`, `sections`, `utilities`); links get left-to-right gold underline on hover.

## SECTIONS
- header: Sticky; wordmark, nav (Features, Process, Testimonials, Pricing, FAQ), sun/moon toggle, mobile hamburger; gold hairline `border-bottom` appears on scroll.
- hero: `min-height: 90vh`, symmetric `.product-detail-grid` (Flexbox split, wraps <768px); uppercase eyebrow, `<h1>`, copy, `.btn-primary` + `.btn-secondary`; hero photo in `.image-focus` with "View details" lightbox trigger.
- features: 3 equal `.card`s; thin Material icon, `<h3>`, description, hover/focus-within detail line.
- how_it_works: 3 steps with oversized light-weight numerals `01 / 02 / 03`, title + copy, thin connecting hairline (horizontal desktop, vertical mobile).
- testimonials: `--bg-secondary` beige band; 3 quotes with typographic quote marks, quote, name, role; subtle hover lift.
- pricing: 3 `.pricing-card` tiers; `check` feature lists; CTA enters `.is-loading` -> success; middle tier featured with 2px gold top border, "Selected" micro-label (sole `#000080` Navy use), higher elevation.
- faq: 5-6 `.faq-item` items; one-open-at-a-time accordion with rotating Material chevron.
- cta: Centered `<h2>` + email `.input-group` with `aria-live` validation and green check confirmation.
- footer: Opens with `border-top: 2px solid #B8860B`; blurb, Company/Support/Legal links, newsletter `.input-group` mini-form, Material social icons, copyright; gold underline link hover.
- extra: Product-detail `.modal` lightbox triggered by Hero "View details" showing enlarged `.image-focus` image + spec copy.

## DO / DONT
- do: Separate every section with `.section-divider-minimal` (`border-top: 2px solid #B8860B`) and open each with uppercase micro-label (`letter-spacing: 0.05em`) + `<h2>`; build `.product-detail-grid` with Flexbox.
- dont: Never use CSS Grid for `.product-detail-grid`; never use `#000080` more than once; never use `#FFFFFF`, `@import` fonts, or hover-only card disclosures without `:focus-within`.
