# THEME: MiniMax Colorful Cards
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Approachable AI; calm white canvas with vibrant gradient product cards as visual anchors, purple-tinted shadows, sticky pill nav, multi-font hierarchy; light mode default (dark mode marked "Not Recommended" in spec, still implement full dark mode + 1-line `<head>` `.dark` init snippet to prevent FOUC)
- brand: approachable AI product in English; BEM (`block__element--modifier`) with Tailwind `@layer`/`@apply` composed inside BEM classes; labeled `#` social URLs allowed if unspecified

## TOKENS
- light: `--bg-primary: #fefefe` (canvas; never `#ffffff` on page background); `--bg-secondary: #ffffff` (cards/elevated surfaces); `--text-primary: #222222` (Almost Black); `--text-secondary: #45515e` (Gray); `--primary: #1456f0` (Brand Blue); `--secondary: #ea5ec1` (Brand Pink, decorative only); `--accent-blue: #3b82f6`; `--border-default: #e5e7eb`; `--footer-bg: #181e25`; `--text-success: #16a34a`; `--text-error: #dc2626`; `--border-error`, `--border-success`; gradients: `--grad-blue: linear-gradient(135deg, #1456f0, #3b82f6)`, `--grad-pink: linear-gradient(135deg, #ea5ec1, #f472b6)`, `--grad-purple: linear-gradient(135deg, #7c3aed, #a855f7)`, `--grad-orange: linear-gradient(135deg, #f97316, #fb923c)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary: #181e25`; `--bg-secondary: #222933`; `--text-primary: #f5f7fa`; `--text-secondary: #9aa4b0`; `--border-default: rgba(255,255,255,0.10)`; intensified purple shadows (e.g. `rgba(44,30,116,0.35)`); lighten `--primary` (e.g. `#5b8cff`) for AA on `#181e25`; gradient cards stay vibrant with AA text
- shape: `--radius-sm: 8px` (buttons/inputs); `--radius-md: 20px`, `--radius-lg: 24px` (cards); `--radius-pill: 9999px` (nav, toggles, badges); `--shadow-sm: 0 2px 8px rgba(44,30,116,0.10)`; `--shadow-md: 0 0 15px rgba(44,30,116,0.16)`; `--shadow-lg: 0 12px 28px rgba(44,30,116,0.22)`; `--spacing-gap`; max-width `~1200px` centered container; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts (`preconnect` + `display=swap`) with system fallbacks: `--font-base: 'DM Sans'` (400, 500, 700); `--font-display: 'Outfit'` (500, 600); `--font-mid: 'Poppins'` (500, 600)
- scale: hero headline `--font-display` `80px` desktop (`clamp()` mobile), weight `500`, `line-height: 1.10`; `--font-mid` for eyebrows, `.card__title`, step numbers, pricing tier names, badges; `--font-base` for body/UI at universal `line-height: 1.50`
- icons: Google Material Symbols (Outlined) only (feature chips, step badges, `check`, `star`, sun/moon, menu/close, social icons)

## COMPONENT OVERRIDES
- btn: `.btn` `var(--radius-sm)` (`8px`), `.btn--pill` uses `--radius-pill` for header/hero/nav CTAs; `.btn--primary` (`#1456f0`, white text); `.btn--secondary` (white surface, border, dark text); `.btn--danger` distinct red in both themes; purple-tinted hover shadow
- card: `.card` `--bg-secondary`, `1px` `--border-default`, `20px-24px` radius, `--shadow-sm`, hover `--shadow-lg` + `translateY(-2px)`; `.card--gradient` applies `--grad-*` with AA text (darken stop, subtle scrim, or `#222222` on light stops); `.card--skeleton` gradient sweep; `.card--empty` Material Symbol + guidance
- other: `.pill-nav` container and toggles use `--radius-pill`; anchor targets set `scroll-margin-top` for sticky header clearance; omit modal unless a hero "Watch demo" overlay is included

## SECTIONS
- header: sticky `.pill-nav`, logo with `#1456f0`/`#ea5ec1` accents, section anchor links, pill sun/moon theme toggle, pill primary CTA; collapses to mobile column menu
- hero: eyebrow pill badge, `Outfit` 80px/500/1.10 headline (1 accent word may use blue-to-pink `background-clip: text` gradient), `DM Sans` subcopy, dual CTAs, gallery of 3-4 `.card--gradient` cards (e.g. Chat, Voice, Video, Image) with Material Symbols
- features: exactly 3 `.card` items, gradient icon chip, `Poppins` title, `DM Sans` description
- how_it_works: 3 steps with gradient numbered badges (`Poppins` numerals) and CSS connector line on desktop (hidden mobile)
- testimonials: 3 cards with gradient avatar ring, `star` Material Symbol rating, quote, name, role
- pricing: 3 tiers; middle tier highlighted via gradient border or `--shadow-lg` + "Most Popular" pill badge; `Poppins` name, price, `check` feature list, CTA button
- faq: 5+ realistic Q&A items in CSS height/opacity accordion (`aria-expanded`/`aria-controls`, `role="region"`, icon rotation)
- cta: elevated panel (gradient or `--shadow-lg` surface), headline, subcopy, newsletter `.input-group` email form + submit button
- footer: `#181e25` dark surface, `#f5f7fa` light text, logo, secondary columns (Product, Company, Resources, Legal), Material Symbol social links, copyright

## DO / DONT
- do: use purple-tinted shadows `rgba(44,30,116,...)` for all elevation; reserve `#fefefe` for page canvas and `#ffffff` for cards; compose Tailwind via `@apply` inside BEM classes; allow 1-line `<head>` `.dark` init script
- dont: never use `#ea5ec1` pink as text on white or white-text background (fails AA); never use neutral gray shadows; never use raw inline SVGs, local icon files, or emojis as icons; never scatter raw utility classes in HTML
