# THEME: Modern Minimalist
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Clean, refined, geometric, editorial minimalism; strict 60/30/10 balance (60% `#FFFFFF` + `#DFE6E9`, 30% `#2D3436`, 10% `#D3B037` gold reserved exclusively for CTAs, key icons, micro-details); 1px hairlines, generous whitespace, zero heavy decoration.
- brand: Coherent fictional minimalist product identity in polished English marketing copy; zero lorem ipsum.

## TOKENS
- light: `--primary:#2D3436`; `--secondary:#DFE6E9`; `--bg-primary:#FFFFFF` (explicit exception: pure white permitted ONLY here; all elevated surfaces/cards/inputs/chips must use `#FEFEFE`); `--bg-secondary:#DFE6E9`; `--text-primary:#2D3436`; `--text-secondary:#636E72`; `--accent:#D3B037` (<=10% usage, never body text on light bg); `--text-on-accent:#2D3436`; `--text-success:#2E7D32`; `--text-error:#D63031`; `--border-default:rgba(45,52,54,0.12)`; `--border-success:#2E7D32`; `--border-error:#D63031`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>` (class wins, key `theme`); `--bg-primary:#22282A`; `--bg-secondary:#2D3436`; `--text-primary:#FEFEFE`; `--text-secondary:#B2BEC3`; `--primary:#DFE6E9`; `--secondary:#2D3436`; `--border-default:rgba(223,230,233,0.14)`; `--text-success:#6BCB77`; `--text-error:#FF8A80`; `--border-success:#6BCB77`; `--border-error:#FF8A80`; shadows `rgba(0,0,0,0.4)`; `--accent:#D3B037` & `--text-on-accent:#2D3436` unchanged
- shape: `--radius-sm:4px`; `--radius-md:8px`; `--radius-lg:12px`; `--shadow-sm:0 2px 8px rgba(45,52,54,0.06)`; `--shadow-md:0 10px 28px rgba(45,52,54,0.12)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1050`; `--z-toast:1100`; container `~1200px` (FAQ `~800px`); section padding `clamp(4rem,8vw,7rem)`
- motion: `--transition-fast:200ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; optional subtle IntersectionObserver reveal (opacity + 8px translate, never hidden without JS, off under reduced motion)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (300, 400, 500, 600, 700) bound to `--font-base:'Inter',sans-serif`; hierarchy via weight
- scale: hero `clamp(2.5rem,6vw,4.5rem)`, tracking `-0.02em` to `-0.03em`; body `16px`, `line-height:1.6`
- icons: Google Material Symbols (Outlined, CSS `font-variation-settings`); glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `format_quote`, `star`, `check`, `expand_more`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn--primary` gold `--accent` bg + `--text-on-accent`; `.btn--secondary` transparent + 1px `--border-default` + `--text-primary`; `.btn--danger` distinct in both themes; `.is-loading` rotating `progress_activity` or CSS spinner without dimension shift
- card: `#FEFEFE` surface (light), `--border-default`, `--shadow-sm`, `--radius-md`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` gold border highlight; `.card--skeleton` shimmer; `.card--empty`
- other: `.input-group` (inline input+button `align-items:center`; stacked fields `align-items:stretch` with CSS comment) + `aria-describedby` + `aria-live="polite"`; `.accordion__trigger` + `role="region"` (`grid-template-rows:0fr -> 1fr`, 180deg `expand_more`)

## SECTIONS
- header: sticky minimal header: wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle, compact gold CTA; scroll adds `--shadow-sm` + hairline bottom border; mobile `menu`/`close` panel (`--z-dropdown`); `scroll-padding-top` offset
- hero: full-width centered flex-col: gold eyebrow, `clamp()` headline, subheadline, `.btn--primary` + `.btn--secondary`, subtle pure-CSS geometric accent (soft-grey plane or 1px line composition), minimal trust row with Material Symbols
- features: centered section header (letter-spaced eyebrow, `<h2>`, one-line lede) + 1->3 col grid of `.card`s (charcoal Material Symbol + gold underline micro-detail, `<h3>`, short copy)
- how_it_works: 3 steps (`01`, `02`, `03` gold numerals), title, description; connected by 1px hairline (horizontal desktop, vertical stacked mobile)
- testimonials: 3 `.card`s with gold `format_quote`, quote, name, role, initials circle avatar (`--bg-secondary` + `--text-primary`, zero photos), optional gold `star` icons
- pricing: 3 tiers; `.pricing__card--featured` with 1px gold border, `--shadow-md`, slight scale/elevation, gold "Most Popular" badge (`--text-on-accent`); gold `check` lists; gold primary CTA on featured, ghost on others
- faq: 5-6 Q&As in `.accordion`, single column `max-width:~800px` centered
- cta: inverted contrast band (light: `--primary` charcoal bg `#2D3436` + `#FEFEFE` text + gold CTA; dark: light `--primary` `#DFE6E9` surface + charcoal text to preserve contrast); headline, subline, `.input-group` email capture (loading -> success) + plain gold CTA alternative
- footer: charcoal surface in light mode (inverted paired surface in dark mode), brand/tagline, 3 link columns (Product, Company, Support), minimal text social links, bottom copyright + legal bar

## DO / DONT
- do: enforce 60/30/10 balance; use `#FEFEFE` on all elevated near-white surfaces; reference `var(--...)` exclusively (custom CSS, Tailwind optional via `@layer`/`@apply`); use strict BEM
- dont: use `--accent` gold for body text on light backgrounds; use `#FFFFFF` anywhere except `--bg-primary` in light mode; include photos or inline SVGs; add unrequested modals
