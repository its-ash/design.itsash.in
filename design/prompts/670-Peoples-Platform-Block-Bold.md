# THEME: People's Platform (Block & Bold)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Neo-Brutalist activist poster; expressive, bold, graphic protest energy; full-bleed color-block section headers, thick Ink borders, hard zero-blur offset shadows, square corners, slight pasted-poster rotations (<=2deg), font collision, Blue/Orange/Red multi-accent
- brand: "People's Platform" (activist community-organizing platform); English copy in honest, punchy protest-poster voice (specific verbs, plain words, zero corporate fluff, zero lorem ipsum, zero emoji, no raster/external images)

## TOKENS
- light: "Daylight Poster" default in `:root`; `--primary: #2C2CDC` (Cobalt Blue); `--secondary: #F2A03A` (Orange); `--accent-red: #E83A2A` (Red); `--bg-primary: #F4E9D6` (Cream ground, never `#ffffff`); `--bg-secondary: #FEFEFE` (input/control surfaces only); `--text-primary: #0E0E14` (Ink); `--text-secondary: #45454F`; `--text-success: #1F7A3C`; `--text-error: #B8231A`; `--border-default: #0E0E14`; `--border-success: #1F7A3C`; `--border-error: #B8231A`; pairings: Ink on Cream, Cream on Blue, Ink on Orange, Ink on Red (Cream on Red only >=24px; Red `#E83A2A` on Cream only >=24px; Orange never small text on Cream)
- dark: mandatory "Midnight Poster" via `@media (prefers-color-scheme: dark)` and `.dark` on `<html>` (overrides source "None"); `--bg-primary: #0E0E14`; `--bg-secondary: #1B1B26`; `--text-primary: #F4E9D6`; `--text-secondary: #C7BDA6`; `--border-default: #F4E9D6`; brightened accent text on Ink (`#7A7AFF` blue, `#FF6B5A` red, `#FFB25A` orange); `--text-error: #FF6B5A`; `--text-success: #4ADE80`; hard shadows switch to Cream offsets; full-bleed accent blocks keep base hexes with unchanged pairings (Cream on Blue, Ink on Orange/Red)
- shape: `--radius-sm/md/lg: 0`; `--shadow-sm: 3px 3px 0 var(--border-default)`, `--shadow-md: 6px 6px 0 var(--border-default)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 2000`; `overflow-x: clip` on `body`
- motion: `--transition-fast: 150ms` (all hover color shifts), `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; under `prefers-reduced-motion` disable transforms/rotations/spins/shimmers (color-only changes remain)

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Alfa Slab One', serif` (400 only, never synthesize bold); `--font-hand: 'Caveat', cursive` (500, 700); `--font-base: 'Archivo', sans-serif` (400, 500, 700, 900; `font-weight: 900` maps to Archivo 900)
- scale: Hero `h1` Alfa Slab One uppercase `clamp(2.75rem, 8vw, 5.5rem)`; signature slab/handwritten collision (Caveat note beside/overlapping hero `h1`, every section header pairs Alfa Slab `h2` + Caveat kicker, rotated Caveat stickers & connector phrases)
- icons: Google Material Symbols Rounded; glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `campaign`, `check_circle`, `error`, `expand_more`, `alternate_email`, `rss_feed`, `public`, `progress`/CSS spinner

## COMPONENT OVERRIDES
- btn: Archivo 700 uppercase tracking 0.05em, 2px Ink border, square corners, hard shadow; `.btn--primary` (Blue bg, Cream text), `.btn--secondary` (Cream bg, Ink text), `.btn--accent` (Orange bg, Ink text), `.btn--on-dark` (Cream bg, Ink text on Blue blocks), `.btn--danger` (Red-driven, distinct in both modes); hover 150ms accent swap/brighten + `translate(-2px, -2px)` + shadow +2px; active Ink bg/Cream text stamp + `translate(2px, 2px)` + shadow 0; focus 3px offset `--primary` ring
- card: Cream bg, 2px Ink border, `--shadow-md`, square corners; hover `translateY(-2px)` + shadow growth (150ms); focus-within border & shadow shift to `--primary`; `.card--skeleton` (shimmer) & `.empty-state` (Material icon in accent block + Archivo copy) defined
- other: clean hand-authored CSS in `style.css` (no Tailwind/CDN); generic classes + BEM modifiers only (`.btn`, `.btn--primary`, `.btn--secondary`, `.btn--accent`, `.btn--danger`, `.card`, `.card--featured`, `.section`, `.section--blue`/`--orange`/`--red`, `.input-group`, `.faq-item`, `.footer__links`); native `<details>`/`<summary>` FAQ (no height animation, `expand_more` 180deg 150ms, Blue left border on open, multiple-open allowed); no modal required; breakpoints `30em` / `48em` / `64em`; `align-items: stretch` commented for equal-height rows

## SECTIONS
- header: sticky, Cream ground, 3px Ink bottom border; Alfa Slab wordmark; Archivo 700 uppercase links with 150ms accent underline-grow; theme toggle; mobile `menu`/`close` flex dropdown (`--z-dropdown`)
- hero: Cream ground; Caveat kicker; Alfa Slab `h1` with one keyword in rotated Orange block (Ink text, hard shadow); Archivo subhead (max ~46ch); `.btn--primary` "Join" + `.btn--secondary` anchor to How It Works; CSS poster props: rotated placard with Caveat message, `campaign` icon mark, tri-color Blue/Orange/Red bar
- features: full-bleed `.section--blue` header (`h2` Cream Alfa Slab + Caveat note); 3 `.card`s whose header bars rotate Blue/Orange/Red, Material icon in Ink-bordered badge, Alfa Slab title, Archivo body
- how_it_works: full-bleed `.section--orange` header (Ink text); 3 step cards with giant Alfa Slab numerals on rotated accent squares, Archivo 900 uppercase titles, Archivo descriptions, Caveat connector phrases ("start here ->"), dashed Ink connector desktop-only
- testimonials: full-bleed `.section--red` header (Ink slab text); placard cards rotated +/-1.5deg, oversized Caveat quote mark, Archivo quote, accent square with Alfa Slab initial + Archivo 700 name + Caveat role
- pricing: 3 tier `.card`s (`.card--featured` highlighted, Caveat sticker badge) matching protest-poster card & button matrix
- faq: Cream ground, `h2` with tri-color underline; native `<details>`/`<summary>` items (Archivo 700 Q, `expand_more`, Blue left border on open, Archivo answer)
- cta: full-bleed Red block with Ink Alfa Slab statement + Caveat note; inset Cream rotated placard card (Ink border, hard shadow) holding email `.input-group` + submit `.btn` + `aria-live` confirmation inside card
- footer: Ink ground in both modes (dark mode adds Cream top border), Cream text; Alfa Slab wordmark + Caveat tagline; Platform/Resources/Legal columns (hover Orange 150ms, Cream/Blue focus rings); text social links with `alternate_email`, `rss_feed`, `public`; bottom bar with © + back-to-top; any destructive link uses `.btn--danger`
- extra: unified `.section--blue`/`.section--orange`/`.section--red` full-bleed section-header bands (`.container` max-width ~72rem, Alfa Slab `h2` + Caveat annotation)

## DO / DONT
- do: tokenize only the 5 authoritative hexes (`#2C2CDC`, `#F2A03A`, `#E83A2A`, `#F4E9D6`, `#0E0E14`); map `font-weight: 900` to Archivo 900; keep rotated elements <=2deg inside container padding
- dont: never mix alternate hexes (`#F5F0E0`, `#1A1A6E`, `#E8821E`, `#D42B1E`); never apply bold weight to Alfa Slab One (400 only); no raster/external images, carousels, analytics, emoji, or inline SVGs
