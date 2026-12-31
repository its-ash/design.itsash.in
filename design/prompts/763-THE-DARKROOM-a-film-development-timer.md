# THEME: THE DARKROOM
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary analog time/clock aesthetic; safelight amber glow, animated gradients, neumorphism, generous border radii; Light mode primary on first paint, Dark mode mandatory
- brand: "THE DARKROOM", a film development timer app for analog photographers; original English product copy

## TOKENS
- light: default primary theme; `--bg-primary: #f7efe4` (warm paper cream, never pure white); `--bg-secondary: #fefefe`; `--text-primary: #1c0d06`; `--text-secondary: #8a4a2a` (verify >=4.5:1 on cream); `--primary: #ff8a4a` (CTA fill, dark text `#1c0d06`); `--secondary: #e8a06a`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` on `<html>` (`localStorage` persisted, fallback `prefers-color-scheme`); `--bg-primary: #0d0503`; `--bg-secondary: #1c0d06`; `--text-primary: #ffb88a`; `--text-secondary: #e8a06a`; accents `#ff8a4a` / `#e8a06a` retained; text on accent fills stays dark `#1c0503`; WCAG AA in both modes
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, plus dual box-shadow neumorphic tokens (`--shadow-neu-out`, `--shadow-neu-in`: soft grey-beige in Light, deep brown-black in Dark); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; clean custom CSS (no framework)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; animated hero gradient blending `#e8a06a`, `#ff8a4a`, `#8a4a2a`; live JS timer countdown tick; `prefers-reduced-motion: reduce` disables/reduces decorative animations to opacity-only fades

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + preconnect: Space Grotesk (`--font-display`), Inter (`--font-base`), JetBrains Mono (`--font-mono` for timer digits)
- scale: fluid `clamp()` typography; gradient text effect on hero `h1`
- icons: Google Material Symbols (Rounded) exclusively (`timer`, `light_mode`, `dark_mode`, `menu`, `close`, `star`, `check`, etc.); decorative animated orbs/film-grain glow `aria-hidden="true"`

## COMPONENT OVERRIDES
- btn: `.btn` + `.btn--primary`, `.btn--secondary` (neumorphic lift on hover), `.btn--ghost`, `.btn--danger` (distinct in both themes); loading spinner/Material icon on Final CTA submit
- card: `.card` with `--bg-secondary`, `--border-default`, neumorphic elevation variables; hover `translateY(-2px)` + elevation shift; `:focus-within` border highlight; shimmer skeleton + empty-state layout defined in CSS even if unused
- other: `.input-group` (valid/invalid/disabled/read-only, `aria-describedby`, `aria-invalid`, `aria-live="polite"`); no modal requested (only add full modal spec if popup introduced); strict BEM naming (`.card`, `.card__title`, `.card--pricing`, `.btn--primary`)

## SECTIONS
- header: sticky nav; wordmark "THE DARKROOM" + `timer` icon, anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, primary CTA, mobile hamburger (`menu`/`close`) with animated slide-down menu at `--z-dropdown`
- hero: full-viewport animated gradient (`#e8a06a`, `#ff8a4a`, `#8a4a2a`); gradient `h1`, subcopy, `.btn--primary` "Start Developing", `.btn--ghost` "See How It Works"; large neumorphic timer card in `--font-mono` ticking via JS (e.g. `07:45` countdown + recipe label "HP5+ · Ilford DD-X 1:4"); subtle scroll cue
- features: 3 neumorphic `.card`s (Precision Timer Presets, Agitation Reminders, Development Logs) with Material icon, title, copy, hover lift, `:focus-within` highlight
- how_it_works: 3 numbered steps (01/02/03) with icons, connected by gradient line, stacking vertically on mobile
- testimonials: 3 quote cards; `star` icons (`aria-label="Rated 5 out of 5"`), quote, gradient initials avatar circle, name + role
- pricing: 3 tiers (e.g. Darkroom Lite / Pro / Studio); middle tier highlighted with gradient border + "Most Popular" badge; `check` icon feature lists; tier CTAs use full button state system
- faq: 5-6 accessible accordion items (button + panel, `aria-expanded`/`aria-controls`, animated height, rotating chevron)
- cta: gradient panel with headline, email `.input-group` (loading -> inline check + success confirmation), privacy microcopy
- footer: logo, multi-column secondary links (Product, Company, Support, Legal), Material Symbols social icons, copyright, back-to-top link; stacks to single column on mobile

## DO / DONT
- do: redefine dual neumorphic shadows (`--shadow-neu-out`/`--shadow-neu-in`) per theme; enforce strict BEM; use clean custom CSS without frameworks; run live JS timer countdown in hero
- dont: add a modal unless necessary; use pure `#ffffff` bg, inline SVGs, emoji icons, JS libraries, or mixed naming conventions
