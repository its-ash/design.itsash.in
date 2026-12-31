# THEME: Dynamic Events Constructivism (CONSTRUCT/26)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop; constructivist poster design; energetic, innovative, structured; angular geometric shapes, image/text collages with duotone overlays, asymmetric layouts, hard offset shadows, condensed uppercase sans-serif display type
- brand: fictional design & innovation conference "CONSTRUCT/26" (Berlin, March 2026); English/ASCII copy, class names, variables, comments; seeded `https://picsum.photos/seed/<seed>/<width>/<height>` photos unified with palette-tinted CSS duotone overlays (`mix-blend-mode`)

## TOKENS
- light: `--primary: #FF5722` (orange); `--secondary: #1A237E` (navy); `--bg-primary: #fefefe` (pure `#FFFFFF` only for text on dark/saturated surfaces); `--bg-secondary: #F4F1EA` (warm paper); `--text-primary: #424242`; `--text-secondary: #616161`; `--text-success: #187A2E`; `--text-error: #C62828`; `--border-default: rgba(0,0,0,0.15)`; `--border-error: #C62828`; `--border-success: #2ECC40`; decorative accents only: `--accent-gold: #FFD700`, `--accent-purple: #673AB7`, `--accent-emerald: #2ECC40`, `--accent-black: #000000`; pairings: orange+black (~6.6:1), navy+white (~13:1), gold+black (~14:1), purple+white (~7:1)
- dark: (mandatory despite source light-only) `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary: #111111`; `--bg-secondary: #1C1C1C`; `--text-primary: #FAFAFA`; `--text-secondary: #B8B8B8`; `--border-default: rgba(255,255,255,0.18)`; lightened accents: `--secondary: #7986CB`, purple `#9575CD`; hard shadows shift to `rgba(0,0,0,0.6)` or accent offsets (e.g., orange `--shadow-md`); `localStorage` key `construct-theme`
- shape: `--radius-sm: 0`; `--radius-md: 2px`; `--radius-lg: 4px`; `--shadow-sm: 4px 4px 0 var(--accent-black)`; `--shadow-md: 8px 8px 0 var(--accent-black)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1050`; `--z-toast: 1100`; section top rules `border-top: 4px solid var(--primary)` (alternate `var(--secondary)` / `var(--accent-gold)`)
- motion: `--transition-fast: 0.2s ease-out`; `--transition-normal: 0.5s ease-in-out`; `--ease-standard: ease-in-out`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: "Bebas Neue", sans-serif` (headings, numerals, buttons, badges, uppercase); `--font-base: "Archivo", sans-serif` (body, 400-800); Google Fonts `<link>` with `preconnect`
- scale: `h1` `clamp(3rem, 8vw, 6.5rem)` Bebas Neue uppercase; section titles `clamp(2.25rem, 5vw, 4rem)`; body `1rem-1.1rem` Archivo, `line-height: 1.6`
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `progress`, `close`, `expand_more`, `menu`, `calendar_month`, `location_on`, `bolt`, `palette`, `groups`, `format_quote`, `check`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (orange + black text), `.btn--secondary` (navy + white text), `.btn--ghost` (transparent, 2px navy border, fills navy on hover), `.btn--loading`, `.btn--success`, `.btn--error`, `.btn--danger`; Bebas Neue uppercase with tracking, `--radius-sm`, `--shadow-sm`; hover grows to `--shadow-md`, `translate(-2px, -2px)`, leading Material icon rotates 15deg; `:focus-visible` 3px solid `var(--secondary)`, 2px offset
- card: `.card--featured`, `.card--skeleton`, `.card--empty`; 2px `--border-default`, hard shadow, `--radius-md`; stagger rotations (`-1.5deg`, `1deg`, `-0.75deg`) via modifiers, hover rotates to `0deg`, `translateY(-2px)`, shadow shift via `--transition-normal`
- other: `.input-group`; `.faq-item` button+region with `grid-template-rows: 0fr -> 1fr` unfold and `expand_more` 180deg rotation; reserved classes: `.collage-section`, `.angular-shape` (clip-path triangles/bars/chevrons, `aria-hidden="true"`, `pointer-events: none`, rotates 8-15deg on parent hover), `.unfolding-transition` (`opacity: 0; transform: perspective(1000px) rotateX(5deg) translateY(24px); transform-origin: top center` -> IntersectionObserver `.is-visible` `rotateX(0)` + staggered child `transition-delay`); Tailwind CDN for structural utilities only referencing CSS vars

## SECTIONS
- header: sticky flex row, two-tone Bebas Neue "CONSTRUCT/26" wordmark, anchor nav, theme toggle, "Get Tickets" `.btn--primary` -> `#pricing`; mobile <=768px Material `menu` hamburger dropdown (`--z-dropdown`), `Esc` closes
- hero: `.collage-section` ~60% text / ~40% overlapping `picsum` collage in rotated (`-3deg`/`+2deg`) angular clip-path frames with duotone overlays + floating `.angular-shape` gold/orange/purple accents; kicker badge ("DESIGN & INNOVATION CONFERENCE - MARCH 2026 . BERLIN"), 3-line Bebas Neue `h1`, supporting copy, dual CTAs (Get Tickets -> `#pricing`, View Program -> `#how-it-works` ghost), date/venue strip (`calendar_month`, `location_on`); staggered load unfold
- features: 3 cards, angular-underlined section title, staggered asymmetric row (middle card offset down), rotated cards color-coded orange/gold/purple, angular icon badge (`bolt`, `palette`, `groups`), Bebas Neue title, Archivo copy
- how_it_works: 3 steps, zigzag alternating layout, oversized outlined Bebas Neue numerals `01 / 02 / 03`, dashed angular CSS/clip-path connector, icon + title + copy; numeral badge rotates on hover
- testimonials: `.collage-section`, 3 overlapping quote cards, rotated duotone `picsum` avatar frames, oversized gold `format_quote`, Archivo medium quote, name + role
- pricing: 3 tiers: Early Bird `$149`, Standard `$299` (`.card--featured`: navy bg + white text, gold angular "MOST POPULAR" badge, `--shadow-md`, slight scale, `.btn--primary`), VIP `$499`; Material `check` lists; equal-height row via documented `align-items: stretch` exception; `.btn--secondary`/`.btn--ghost` elsewhere
- faq: 6 Q&As (tickets & refunds, venue access, workshop sign-up, recordings, accessibility accommodations, contact)
- cta: full-bleed navy block (white text), giant Bebas Neue headline, email `.input-group` ("Get ticket alerts") loading -> success `aria-live`, clipped gold/orange `.angular-shape` edges
- footer: black bg, light text; brand blurb, secondary links (About, Speakers, Code of Conduct, Contact), legal (Privacy, Terms), Material social icons (`aria-label`); bottom bar with dynamic JS year + "Back to top"; link hover shifts to `var(--primary)`, icon hover rotates slightly

## DO / DONT
- do: use Flexbox exclusively (collage overlaps via negative margins + `z-index` + absolute `.angular-shape`, no CSS Grid layout); clip sections with `position: relative; overflow: hidden`; reduce motion to opacity fades only
- dont: never place white text on orange `#FF5722`; never use `#FF5722`, `#FFD700`, or `#2ECC40` as small text on light backgrounds; no raw hex in HTML; no inline SVGs
