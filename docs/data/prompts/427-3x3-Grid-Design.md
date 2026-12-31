# THEME: 3x3 Grid Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: structured, modular, uniform, grid-based; modern digital Instagram-feed/moodboard system with rigid 1px-bordered boxes and a single blue accent
- brand: "Ninefold" ("your portfolio, built from nine perfect blocks") modular portfolio & moodboard builder for creatives; English copy, no lorem ipsum, no placeholder images

## TOKENS
- light: `:root` (`color-scheme: light`); `--primary: #2563EB`; `--primary-hover: #1D4ED8`; `--primary-text: #2563EB`; `--secondary: #FF6B6B` (Accent Coral); `--bg-primary: #F5F5F5` (Soft Grey); `--bg-secondary: #FEFEFE` (near-white, NEVER `#FFFFFF`); `--text-primary: #333333` (Charcoal); `--text-secondary: #9CA3AF` (Medium Grey, light-mode constraint: use ONLY for `>=24px` / `>=18.5px` bold or decorative labels, smaller copy uses `--text-primary`); `--text-on-primary: #FEFEFE`; `--text-success: #16A34A`; `--text-error: #DC2626`; `--border-default: #E5E5E5`; `--border-success: #16A34A`; `--border-error: #DC2626`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` gated by `html:not(.light):not(.dark)` (`color-scheme: dark`, `localStorage` key `theme`); `--primary-hover: #3B82F6`; `--primary-text: #60A5FA`; `--bg-primary: #1F2937`; `--bg-secondary: #374151`; `--text-primary: #F5F5F5`; `--text-secondary: #9CA3AF` (AA-compliant on dark); `--text-success: #4ADE80`; `--text-error: #F87171`; `--border-default: #4B5563`; `--border-success: #4ADE80`; `--border-error: #F87171`; `--shadow-sm: 0 1px 3px rgba(0,0,0,0.40)`; `--shadow-md: 0 4px 12px rgba(0,0,0,0.50)`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm: 0 1px 3px rgba(0,0,0,0.05)`; `--shadow-md: 0 4px 12px rgba(0,0,0,0.10)`; `--spacing-gap: 16px`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `@layer tokens, base, layout, components, utilities`; no Tailwind CDN; BEM only; breakpoints: base 1-col (`<768px`), `>=768px` 3-col (`repeat(3, minmax(0, 1fr))`), `>=1024px` centered `max-width: 1200px`; sanctioned CSS Grid exception for 3x3 hero & 3-col section grids
- motion: `--transition-fast: 150ms`; `--transition-normal: 200ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; scroll reveal via `IntersectionObserver` (~0.15 threshold, unobserve after reveal) adding `.is-visible` with CSS `nth-child` stagger (up to 9 steps); hidden pre-reveal state (`opacity: 0; translateY(8px)`) gated on `.js` class on `<html>`; `prefers-reduced-motion` shows reveal instantly and disables hover scale, active press, and smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`): `--font-base: 'Inter', system-ui, -apple-system, sans-serif` (weights 400, 500, 600, 700, 800); headings `-0.02em` letter-spacing, fluid `clamp()` sizing
- scale: `clamp()` headings; `scroll-margin-top` for sticky header
- icons: Google Material Symbols Outlined (`<span class="material-symbols-outlined">`) only (`dark_mode`, `light_mode`, `person`, `star`, `check`, `error`, `expand_more`, `close`); no inline SVGs, local icons, image icons, or emoji icons

## COMPONENT OVERRIDES
- btn: `.btn` `--radius-md`, `font-weight: 600`; `.btn--primary` (`--primary` / `--text-on-primary`, hover `--primary-hover`); `.btn--secondary` (transparent, `1px solid var(--border-default)`, `--text-primary`, hover `--bg-secondary`); `.btn--danger` (`--secondary` coral + `#1F2937` text, never white-on-coral); focus-visible `outline: 2px solid var(--primary-text); outline-offset: 2px`; active `scale(0.97)`
- card: `.cell` `background: var(--bg-secondary)`, `1px solid var(--border-default)`, `--radius-md`, `padding: 1.5rem`, `min-width: 0`, flex column `align-items: center` centered text (`.cell--prose` left-aligns >2-line copy, commented exception); hover `scale(1.02)` + `--shadow-sm` (`cursor: pointer` only on interactive cells); `:focus-within` border `var(--primary)`; `.cell--skeleton` shimmer + `.cell--empty`
- other: `<dialog>` "Get Started" modal (`showModal()`, `::backdrop` `rgba(31,41,55,0.5)`, `--z-modal`, `close` icon button, reusable email form with ~800ms `setTimeout` submit); `.input-group` validates email on blur & submit, clears on correction

## SECTIONS
- header: slim sticky (`--z-dropdown`), `--bg-secondary`, `1px solid var(--border-default)` bottom border; text-only "Ninefold" wordmark left, theme toggle (`dark_mode`/`light_mode`, dynamic `aria-label`, `aria-pressed`) right
- hero: 3x3 grid (`repeat(3, minmax(0,1fr))` cols & rows, `min-height: clamp(480px, 70vh, 720px)`); center cell (row 2, col 2) has `<h1>`, 1-line subcopy, "Get started" primary CTA (opens `<dialog>`) + "See how it works" secondary CTA (smooth-scrolls); other 8 cells: big-number stat ("9 blocks. Infinite layouts."), 3-4 mini-feature cells (Material chip + title + 1-liner), social proof (overlapping avatar chips + "Trusted by 2,000+ creatives"), quote snippet, tagline/moodboard cell; `<768px` collapses to 1-col with headline cell `order`ed first
- features: 3-col grid row; Material icon in tinted square chip, title, <=2-line description
- how_it_works: 3-col grid; oversized accent `01`/`02`/`03`, Material icon, title, description; optional pseudo-element connectors only (no extra DOM nodes)
- testimonials: 3-col grid; circular tinted `person` avatar chip, quote, name, role, 5 `star` icons with accessible text ("Rated 5 out of 5")
- pricing: 3-col grid; middle tier featured (`2px solid var(--primary)` border, coral "Most popular" badge with `#1F2937` text, subtle elevation); plan name, price, billing note, `check` feature list, CTA opening `<dialog>` with chosen plan in headline
- faq: centered `max-width: 768px` single column of uniform bordered cells; 5-6 Q&As; `<button aria-expanded aria-controls>` + rotating `expand_more` + `role="region"` with CSS `grid-template-rows: 0fr -> 1fr`; one open at a time
- cta: full-width `--radius-lg` bordered cell; headline, supporting line, inline email capture form exercising all states + ~800ms simulated submit + `aria-live` confirmation
- footer: 3-col link grid (Product, Company, Resources) + brand block with 1-line mission + secondary links (Privacy, Terms, Contact; `href="#"` permitted ONLY here) + copyright

## DO / DONT
- do: enforce `minmax(0, 1fr)` on all grid tracks and `min-width: 0` on cells; implement `#FFFFFF` as `#FEFEFE`; initialize theme as very first statements of deferred `script.js` and add `.js` on `<html>` for scroll-reveal gating
- dont: use `#ffffff` anywhere; use `--text-secondary` (`#9CA3AF`) for small text in light mode; put white text on `#FF6B6B` coral; use bare `1fr` tracks, Tailwind CDN, or `href="#"` outside the footer
