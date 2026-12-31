# THEME: DEPARTURES - The Split-Flap Board
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: mid-century Solari airport split-flap departure board reimagined in 2020s contemporary style; warm cream paper venue with soft neumorphic embossing, deep espresso hardware panels, glowing amber flaps; keywords: split-flap, Solari, neumorphism, 3D tilt, parallax, CSS Grid; light primary mode with mandatory dark mode.
- brand: DEPARTURES, creative launchpad tool taking ideas from "runway" to "departure"; flight/departure vocabulary throughout (ideas as flights, launching as departing, plans as fare classes); `localStorage` key `departures-theme`.

## TOKENS
- light: `--primary: #ffb52e` (amber); `--secondary: #8a7a58` (bronze); `--bg-primary: #e8dcc0` (warm cream, never `#ffffff`; `#fefefe` max); `--bg-secondary: #0d0b08` (deep espresso board panels); `--bg-card: #efe4cc`; `--text-primary: #16130e`; `--text-secondary: #6b5d3d` (AA-darkened bronze); `--text-on-dark: #e8dcc0`; `--text-success: #256b45`; `--text-error: #b3362b`; `--border-default: rgba(22, 19, 14, 0.18)`; `--border-error: rgba(179, 54, 43, 0.6)`; `--border-success: rgba(37, 107, 69, 0.6)`; tile bg `#1a1610`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`:root:not(.light)` + authorized 1-line inline `<head>` theme bootstrap to prevent flash); `--primary: #ffb52e` (constant); `--bg-primary: #0a0806`; `--bg-secondary: #16130e`; `--bg-card: #14110c`; `--text-primary: #e8dcc0`; `--text-secondary: #b8a988`; `--text-success: #6fce97`; `--text-error: #ff9a8a`; `--border-default: rgba(232, 220, 192, 0.16)`; darkened `--shadow-*` & neumorphic shadows (`rgba(0,0,0,0.55)` dark / `rgba(255,240,210,0.05)` light).
- shape: `--radius-sm: 4px` (flap tiles); `--radius-md: 12px` (buttons/inputs); `--radius-lg: 22px` (cards/boards); `--shadow-sm: 0 2px 6px rgba(22, 19, 14, 0.10)`; `--shadow-md: 0 10px 30px rgba(22, 19, 14, 0.18)`; `--shadow-neu: 8px 8px 18px rgba(22, 19, 14, 0.14), -8px -8px 18px rgba(255, 252, 240, 0.85)`; `--shadow-neu-inset: inset 4px 4px 10px rgba(22, 19, 14, 0.15), inset -4px -4px 10px rgba(255, 252, 240, 0.8)`; `--spacing-gap: 1.5rem`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`; keyframes: `flap-in`, `shimmer`, `status-pulse`, scroll-cue bounce, `spin`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Bebas Neue', sans-serif` (signage headings); `--font-mono: 'IBM Plex Mono', monospace` (board tiles, codes, uppercase button labels); `--font-base: 'Inter', sans-serif` (body).
- scale: fluid `clamp()` (`h1: clamp(2.75rem, 6vw, 5rem)`), section padding `clamp(4rem, 10vw, 7rem)`.
- icons: Google Material Symbols (Outlined) (`dark_mode`/`light_mode`, `menu`, `sync`, `check`, `error`, `close`, `keyboard_arrow_down`, `flight`, `alt_route`, `groups`, `insights`, `star`, `expand_more`).

## COMPONENT OVERRIDES
- btn: mono uppercase labels; `.btn-primary` amber gradient (`linear-gradient(180deg, #ffc85c, #ffb52e)`) + espresso `--text-primary` + subtle text-shadow; `.btn-secondary` neumorphic cream (`--shadow-neu`); `.btn-dark` espresso surface + cream text; `.btn-danger`; `:focus-visible` `2px solid var(--primary)` + inner dark `box-shadow` ring; `.is-loading` rotating `sync` icon/ring.
- card: `.card-neu` (features/steps, `--bg-card`, `--shadow-neu`), `.card-fare` (pricing), `.card-boarding` (testimonials); `.skeleton` shimmer (`1.5s infinite`); `.state-empty`.
- other: CSS Grid authorized for split-flap board, hero 2-col, card rows, footer cols; `.input-group` uses `--shadow-neu-inset` inputs + blur/submit validation; pricing "Fare details" modal (`--z-modal`, `fade + scale(0.96)->1`, simulated fare-rule fetch); FAQ `<button aria-expanded>` allowing multiple open panels with rotating `expand_more`.

## SECTIONS
- header: sticky blurred cream/dark; Bebas "DEPARTURES" + amber flap-square accent; anchors (Features, How It Works, Testimonials, Pricing, FAQ) with `scroll-margin-top`; theme toggle; "Book a seat" CTA; mobile `menu` dropdown (`--z-dropdown`).
- hero: 2-col grid over warm radial amber glow; mono eyebrow `NOW BOARDING · GATE 26`; Bebas `h1` ("NOW BOARDING: IDEAS WORTH LAUNCHING" with amber gradient on key word); `.btn-primary` "Start boarding" + `.btn-secondary` "View flight classes"; mono trust row (`12,409 IDEAS DEPARTED · 98% ON-TIME LAUNCHES`); right col: **`.board` split-flap module** in `perspective` wrapper with mouse-tilt `max +-4deg` (rAF, disabled on touch/reduced motion) + scroll parallax glow; dark `--bg-secondary` panel, top sheen, mono header (`DEPARTURES` + live local clock), cols `FLIGHT · DESTINATION · GATE · STATUS`, square `.board__tile` cells (`#1a1610`, inset shadow, `::after` 1px horizontal split hairline, amber `text-shadow: 0 0 6px rgba(255,181,46,.35)`), 5-6 sample rows (`DP-204 · TOKYO · B12 · BOARDING`, `DP-117 · LISBON · A04 · ON TIME`, `DP-326 · NYC/JFK · C07 · DELAYED`, `DP-058 · BERLIN · B02 · DEPARTED`, `DP-441 · SÃO PAULO · A11 · ON TIME`), `rotateX(-92deg)->0` `flap-in` + periodic row updates (static/readable without JS or under reduced motion, sr-only static description); bouncing scroll cue.
- features: 3 `.card-neu` (3->1 grid): amber icon chip (`alt_route`, `groups`, `insights`), mono `AMENITY 01/02/03`, Runway, Crew, Tower.
- how_it_works: 3 neumorphic step cards (`01 CHECK IN`, `02 BOARD`, `03 DEPART`), oversized mono numbers, connected by dashed bronze line that fills on scroll via IntersectionObserver.
- testimonials: 3 `.card-boarding` boarding passes (3->1 grid): cream surface, punched left edge (`radial-gradient` + dashed divider), mono route codes (`LIS -> BER`), passenger name/role, quote, 5 `star` icons, `repeating-linear-gradient` barcode strip.
- pricing: 3 `.card-fare` tiers (3->1 grid): ECONOMY ($0), BUSINESS ($24/mo, featured dark espresso board-styled card, cream text, amber CTA, mono amber `MOST POPULAR` tag, elevated), FIRST CLASS ($59/mo); `check` lists + "Fare details" modal trigger.
- faq: 5-6 accordion items; multiple panels may stay open; rotating `expand_more`.
- cta: full-width dark espresso panel + amber glow; Bebas `h2` ("CLEARED FOR DEPARTURE"); decorative flap row spelling `DEPART`; `.input-group` + `.btn-primary` "Get my boarding pass" + `aria-live` + optional toast (`--z-toast`).
- footer: espresso strip in both themes; brand + tagline + Material Symbol social icons; Product / Company / Support cols; dynamic copyright year + Privacy/Terms/Cookies.

## DO / DONT
- do: distinguish board statuses (`BOARDING`, `ON TIME`, `DELAYED`, `DEPARTED`) by text/icon (`status-pulse` is decorative only); reserve raw bronze `#8a7a58` for large/decorative text and use `--text-secondary` for AA body text.
- dont: spam screen readers on ambient tile flips; use `#ffffff`; hardcode hex values in component rules; exceed `+-4deg` tilt.
