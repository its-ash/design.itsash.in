# THEME: Luxury & Elegant
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Classic Luxury Reimagined; sophisticated, timeless, editorial, premium; generous whitespace, champagne hairline "filete" borders, discreet gradient sheen, refined elevation; no bounce easings or neon glows; canonical look is dark Midnight Navy; 60/30/10 hierarchy (60% Midnight Navy, 30% Pearl White + Dusty Rose, 10% Champagne) preserved in both themes
- brand: invent 1 coherent luxury brand (atelier, private members' club, or estate jewelry house) with consistent refined English voice; no lorem ipsum

## TOKENS
- dark: canonical default (`.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; default to dark navy if OS has no preference); `--navy: #192A56`; `--pearl: #FCFBFB`; `--rose: #EDA6A3`; `--champagne: #F7D794`; `--bg-primary: #192A56`; `--bg-secondary: #1F3262`; `--text-primary: #FCFBFB`; `--text-secondary: #EDA6A3`; `--primary: #F7D794`; `--border-default: 1px solid rgba(247,215,148,0.26)`; define `--secondary`, `--text-success`, `--text-error`, `--border-success`, `--border-error`
- light: `:root` tokens; `--bg-primary: #FCFBFB` (never `#ffffff`; use `#fefefe` only if near-white needed); `--bg-secondary: #F4EDEA` (rose-ivory); `--text-primary: #192A56`; `--text-secondary: #4A5878` (muted navy); `--border-default: 1px solid rgba(25,42,86,0.18)`; `#F7D794` restricted to fills, borders, and dividers with navy text (never text on light bg); pearl dominates surfaces while navy carries typography and alternating sections
- shape: `--radius-sm: 2px`; `--radius-md: 6px`; `--radius-lg: 12px` (restrained, never bubbly); `--shadow-sm: 0 4px 14px rgba(25,42,86,0.25)`; `--shadow-md: 0 10px 30px rgba(25,42,86,0.45)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 240ms ease`; `--transition-normal: 280ms ease`; `--ease-standard: ease`; 240-320ms transitions; `IntersectionObserver` scroll reveals and discreet sheen disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Playfair Display` (400-700, italic) for `--font-display`; `Inter` or `Jost` for `--font-base`
- scale: base `letter-spacing: 0.01em`; serif display headings; uppercase eyebrow labels with `0.14-0.2em` tracking
- icons: Google Material Symbols (`dark_mode`, `light_mode`, `star`, check, chevron, close)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#F7D794` fill, `#192A56` text in both themes), `.btn--ghost` (transparent, 1px champagne hairline, theme text), `.btn--danger` (distinct in both themes); hover brightness + subtle shadow lift + optional discreet 240-320ms champagne sheen sweep; champagne focus ring
- card: `--bg-secondary`, hairline `--border-default`, `--radius-md`; hover `--shadow-md` + `translateY(-2px)`; focus-within champagne border highlight
- other: `.input-group` with champagne focus ring; BEM throughout (`.card`, `.card__title`, `.card--featured`, `.btn--primary`)

## SECTIONS
- header: sticky; logo with champagne accent, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, hairline bottom border; scroll adds shadow elevation
- hero: full-viewport Midnight Navy backdrop; uppercase champagne eyebrow, large serif `<h1>`, subcopy, `.btn--primary` + `.btn--ghost`, champagne hairline divider, discreet sheen, optional scroll cue
- features: 3 `.card`s in flex row; 1 Material icon, serif title, concise refined copy
- how_it_works: 3 steps with champagne serif numerals `01`/`02`/`03` and hairline connector; Material icon, title, copy
- testimonials: `.card` quotes in serif italic, rose/champagne `star` icon ratings, name + role attribution
- pricing: 3 `.card`s; middle `.card--featured` has champagne hairline border + visible "Most Popular" text badge; check-icon feature lists, CTA per tier
- faq: 5-6 item accordion (`<button aria-expanded>` + rotating chevron)
- cta: Navy panel (retained in light mode for dramatic contrast); serif headline, email `.input-group`, `.btn--primary` submit with loading -> success + `aria-live`
- footer: champagne hairline top border, logo, grouped secondary link columns (Company, Legal, Connect), Material icon social links, copyright

## DO / DONT
- do: default to dark Midnight Navy when OS preference is unset; retain navy Final CTA panel in light mode; enforce 60/30/10 balance and champagne hairline details
- dont: use `#F7D794` as text on light backgrounds; use `#ffffff`, bubbly radii, bounce easings, or heavy/neon glows
