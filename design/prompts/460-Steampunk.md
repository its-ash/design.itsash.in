# THEME: Steampunk
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Victorian industrial clockwork; aged parchment, brass, copper, mahogany, leather, steam & pressure gauges; Tailwind Play CDN (`https://cdn.tailwindcss.com`, no inline `tailwind.config`) permitted ONLY for structural layout utilities, all skins/tokens in `style.css` using BEM + `.is-*` states; runnable by opening `index.html` directly
- brand: **Aetherworks Foundry** ("steam-powered automation machinery for the modern workshop", Est. 1888; lightly Victorian English SaaS copy)

## TOKENS
- light: `--primary:#B5A642` (Brass Gold); `--secondary:#B87333` (Copper); `--bg-primary:#E8D5B0` (Aged Parchment, never `#ffffff`); `--bg-secondary:#F3E8CE` (Parchment panel); `--bg-elevated:#FEFEFE` (never `#FFFFFF`); `--text-primary:#3C1F0A` (Dark Leather); `--text-secondary:#5A5148` (darkened Steam Grey); `--text-success:#17605B` (deep Verdigris); `--text-error:#8E2A1C` (Oxblood); `--border-default:#B5A642`; `--border-success:#17605B`; `--border-error:#8E2A1C`; extended `--copper:#B87333`, `--steam-grey:#6B6B6B`, `--rivet-silver:#A0A0A0`, `--mahogany:#4E1A0A`, `--leather:#3C1F0A`, `--verdigris:#43B3AE`, `--brass-deep:#8A7A2E`
- dark: `html.dark` (`localStorage` key `aetherworks-theme`, fallback `prefers-color-scheme`); `--bg-primary:#2B1407` (deepened Dark Leather); `--bg-secondary:#3C1F0A`; `--bg-elevated:#4E1A0A` (Deep Mahogany); `--text-primary:#E8D5B0`; `--text-secondary:#A0A0A0` (Rivet Silver); `--text-success:#43B3AE` (Verdigris); `--text-error:#E58A63` (bright copper-red); `--border-success:#43B3AE`; `--border-error:#E58A63`; `--shadow-sm:2px 2px 0 rgba(0,0,0,0.55)`; `--shadow-md:4px 4px 0 rgba(0,0,0,0.55)`; `--shadow-inset:inset 0 0 20px rgba(0,0,0,0.45)`
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px`; `--shadow-sm:2px 2px 0 var(--steam-grey)`; `--shadow-md:4px 4px 0 var(--steam-grey)`; `--shadow-inset:inset 0 0 20px rgba(60,31,10,0.2)`; `--text-emboss:1px 1px 2px rgba(0,0,0,0.3)`; `--spacing-gap:1.5rem`; max-width `~72rem`; `.ornate-frame` (3px brass border + inset 1px secondary border + brass corner accents); CSS-only leather speckles/diagonal grain, pseudo-element brass rivet dot rows with rivet-silver highlights, `.gauge` (3px brass ring, `repeating-conic-gradient` ticks, Roman numerals, needle pseudo-element)
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-header:50`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; gears idle-rotate >=20s linear and wind up 360deg over ~1.2s on hover; radial-gradient steam overlays drift horizontally (`pointer-events:none`); gauge needles sweep on hover; reduced-motion disables gear/steam/needle motion

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-heading:'Cinzel', 'Times New Roman', serif` (400/700/900), `--font-accent:'Special Elite', 'Courier New', monospace` (400; eyebrows, buttons, accents), `--font-base:'EB Garamond', Georgia, serif` (400/500/600 + italic); `.text-metal` brass->copper->brass `background-clip:text` + `drop-shadow` permitted ONLY on dark surfaces (>=3:1 large text), parchment headings use `--text-primary` + `var(--text-emboss)`
- scale: `h1` `clamp(2.25rem, 5vw, 4rem)`, `clamp()` card padding
- icons: Google Material Symbols Outlined (`precision_manufacturing`, `security`, `bolt`, `star`, `check`, `expand_more`, `progress_activity`, `dark_mode`, `light_mode`, `menu`, `close`); exception: decorative rotating gears/cogs may be inline SVG or CSS-drawn (`aria-hidden="true"`), all functional icons must be Material Symbols

## COMPONENT OVERRIDES
- btn: Special Elite uppercase, `--radius-md`, 3px borders; `.btn--primary` brass gradient `linear-gradient(180deg,#C9BA5E,#B5A642 55%,#8A7A2E)` + 3px `--brass-deep` border + Dark Leather text + `--shadow-sm` (hover brightness lift + `--shadow-md`); `.btn--secondary` transparent + 3px `--border-default` + `--text-primary`; focus 3px `--secondary` outline; active `scale(0.97)` + collapsed shadow ("pressed rivet"); `.is-loading` spinning `progress_activity`; `.btn--danger` oxblood/copper-red
- card: `--bg-elevated`, 3px `--border-default`, `--radius-md`, `--shadow-sm` + `--shadow-inset`, corner brass rivets via pseudo-elements; hover `translateY(-2px)`, `--shadow-md`, card gear spins faster; `:focus-within` `--secondary` border + ring; `.skeleton` shimmer, `.empty-state`
- other: `.input-group` (`align-items:stretch`) 3px brass border, `--radius-md`, copper focus ring, dashed brass border for `readonly`; `.modal` "Bespoke Commission" quote dialog (`role="dialog"`, leather-tinted blur backdrop, 0.95->1 scale, loading/success states, focus trap)

## SECTIONS
- header: sticky with brass bottom border + rivet dots, Cinzel "Aetherworks" wordmark, anchor nav, brass gauge theme toggle, mobile `menu` dropdown (`--z-dropdown`)
- hero: 2-col flex (copy left, gauge apparatus right); eyebrow "Est. 1888 - Precision Steam Automation", dark-leather `.ornate-frame` `h1` plaque with `.text-metal`, EB Garamond subcopy, `.btn--primary` "Stoke the Engines" (-> `#pricing`) + `.btn--secondary` "See the Machinery" (-> `#how-it-works`), rotating gears, steam overlay, social-proof `.gauge` ("12,438 workshops stoked")
- features: 3 `.card`s with brass gear medallions (`precision_manufacturing`, `security`, `bolt`), Cinzel titles ("Pressure-Tested Reliability", "Brass-Bound Security", "Aetheric Velocity")
- how_it_works: 3 `.gauge` dials with Roman numerals joined by dotted brass pipeline ("I. Stoke the Boiler", "II. Calibrate the Gears", "III. Release the Steam")
- testimonials: 3 cards with oversized Cinzel quote mark, italic EB Garamond quote, monogram brass-ring medallion avatar (initials, no images), Special Elite name+role (e.g. "Cornelia Ashworth - Chief Engineer, Ironclad Textiles Co."), 5 `star` icons + visible "5/5" + `aria-label`
- pricing: 3 tiers: Apprentice `$0/mo`, Journeyman `$29/mo` (featured `.ornate-frame`, rivets, "Most Fortunate Choice" brass plaque badge, `.btn--primary`), Master Artisan `$99/mo`; verdigris `check` lists; "Request a bespoke quote ->" link below opening `.modal`
- faq: 5-6 native `<details>`/`<summary>` items with brass dividers, Cinzel questions, `expand_more` 180deg rotation (setup time, integrations, aether-safety, Foundry Guarantee, support, team plans)
- cta: full-width dark-leather band (both themes) with steam + gears, `.text-metal` Cinzel headline, "Wire your address" `.input-group` + `.btn--primary` "Join the Guild" (loading -> verdigris check "Your application has been received by the Foundry.")
- footer: dark-leather panel (both themes), brand + tagline, text-only secondary links (About the Foundry, The Gazette, Careers, Contact, Privacy, Terms - no social icons), Special Elite copyright "© 1888-2025 Aetherworks Foundry. All gears reserved.", brass underline hover

## DO / DONT
- do: preserve validated pairings (leather/parchment 10.4:1, leather/brass 6.1:1, brass/dark-leather 6.1:1, rivet-silver/dark 5.8:1, verdigris/dark 5.9:1); keep dark-leather plaques/CTA/footer dark in both modes; use CSS-only textures/rivets/gauges/steam
- dont: raw brass/copper text on parchment or small body text, external image files, inline `tailwind.config`, inline SVGs for functional icons, social icons in footer
