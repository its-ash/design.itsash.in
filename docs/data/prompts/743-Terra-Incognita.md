# THEME: Terra Incognita
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: artistic cartography & atlas aesthetic; aged parchment maps, compass roses, contour lines, latitude/longitude grids, ink-and-cream exploration mood with 2020s contemporary polish
- brand: "Terra Incognita"; exploration/cartography English voice; no lorem ipsum

## TOKENS
- light: `--primary: #20180f`; `--secondary: #5c3a1e`; `--accent-parchment: #e8d9b8`; `--bg-primary: #f3ecdb` (warm parchment; `#fefefe` only if near-white genuinely required); `--bg-secondary: #faf5e7`; `--text-primary: #20180f`; `--text-secondary: #5c3a1e`; `--text-success: #3e6b35`; `--text-error: #a63d2a` (cartographic red ink); `--border-default: #d8c8a6`; palette extras `#2b2115`, `#3a2c1a`, `#211709`
- dark: `--bg-primary: #20180f`; `--bg-secondary: #2b2115`; `--text-primary: #e8d9b8`; `--text-secondary: #c9b489`; `--border-default: #3a2c1a`; `--text-success: #a8c98e`; `--text-error: #e08a70`; light-first default (render light on first visit; `.dark` class only, no bare `@media (prefers-color-scheme: dark)` override)
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; neumorphic dual shadows (`--shadow-sm`, `--shadow-md`: one dark + one light offset shadow per surface); warm `--glow` (light `0 0 24px rgba(92,58,30,0.25)`, dark `0 0 24px rgba(232,217,184,0.35)`)
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; keyframes for compass rotation, glow pulse, gradient drift, scroll-cue bounce

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Fraunces` (`--font-display: 'Fraunces', serif`, display/headings/numerals) + `Inter` (`--font-base: 'Inter', sans-serif`, body)
- scale: fluid `clamp()` sizing
- icons: Google Material Symbols (Outlined) only; glyphs `explore`, `travel_explore`, `map`, `terrain`, `layers`, `navigation`, `route`, `auto_stories`, `workspace_premium`, `check_circle`, `expand_more`, `arrow_forward`, `close`, `menu`, `mail`, `alternate_email`, `light_mode`, `dark_mode`

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--primary` ink bg, `--accent-parchment`/cream text, warm `--glow` hover; `.btn--secondary` outlined/ghost on parchment with `--secondary` border; active `scale(0.97)`; `.btn--danger` visually distinct in light & dark
- card: `--bg-secondary` surface, visible `--border-default` (never soft shadows alone), neumorphic `--shadow-sm`, hover `translateY(-2px)` + shadow/glow shift
- other: `.pricing-card--featured` highlighted via "Most Popular" badge + stronger border + slight scale/elevation; CSS `@layer` cascade (`tokens -> base -> components -> utilities`); strictly BEM naming

## SECTIONS
- header: sticky (`--z-dropdown`); `explore` compass icon + Fraunces "Terra Incognita" wordmark; anchor links (`#features`, `#how-it-works`, `#testimonials`, `#pricing`, `#faq`) with animated underline hover; `light_mode`/`dark_mode` toggle; primary CTA; solid/blurred backdrop on scroll; mobile hamburger slide-down panel
- hero: ~90vh centered composition; layered bg blending `#3a2c1a -> #5c3a1e -> cream wash`, repeating-gradient contour-line/latitude-longitude grid, slow glow pulse + gradient drift; slowly rotating compass-rose Material Symbol; eyebrow, Fraunces `<h1>` with subtle glow `text-shadow`, copy, primary CTA ("Begin the Expedition") + secondary CTA ("Explore the Atlas", smooth-scrolls to `#features`), bouncing scroll cue
- features: eyebrow + `<h2>` + lede; 3-card grid (`travel_explore`, `terrain`, `layers` icons), Fraunces titles, exploration copy
- how_it_works: 3-step grid with large Fraunces numerals (`01`, `02`, `03`), step icons, titles, copy; CSS pseudo-element dashed connector line between steps (vertical on mobile)
- testimonials: 3 quote cards; neumorphic medallion initial avatars (no external images), quote, realistic name & role
- pricing: 3 tiers (`Surveyor`, `Cartographer`, `Expedition`); middle tier `.pricing-card--featured`; `check_circle` feature lists; static "per month" pricing + small disclaimer
- faq: 5-6 themed Q&As; `grid-template-rows: 0fr -> 1fr` accordion with rotating `expand_more` chevron
- cta: full-width gradient panel (ink -> umber -> cream glow), Fraunces headline, copy, email-capture form with "Join the Expedition" submit button
- footer: multi-column grid (brand + tagline; Explore: Features, Pricing, FAQ; Company: About, Journal, Careers, Contact; Legal: Privacy, Terms, Sitemap); bottom bar with copyright + Material Symbol contact/social glyphs; scroll-triggered back-to-top control

## DO / DONT
- do: keep visible borders on neumorphic surfaces; retune glow and dual shadows for dark espresso-ink surfaces (`#20180f`, `#2b2115`); pause hero/scroll-cue/accordion animations under reduced motion
- dont: pure white `#ffffff` backgrounds, bare `prefers-color-scheme: dark` auto-switch, inline SVGs/local icon files/emoji icons, color-only tier or state distinction, lorem ipsum
