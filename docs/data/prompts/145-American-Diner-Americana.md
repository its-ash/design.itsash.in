# THEME: American Diner Americana
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nostalgic, bold, playful; 1950s American diner; keywords: diner, retro, 50s, americana, checkerboard, neon, chrome, red
- brand: fictional 1950s diner (e.g., "Rosie's Diner", "Since 1955"); real English diner copy; no lorem ipsum

## TOKENS
- light: `--bg-primary: #9ED9CC` (diner mint); `--bg-secondary: #FFC1CC` (milkshake pink); `--primary: #E84E45` (diner red); `--secondary: #E0E0E0` (chrome silver); `--chrome: #E0E0E0`; `--check-black: #111111`; `--check-white: #fefefe`; `--text-primary: #111111`; `--text-secondary: #3d3d3d`; `--text-success: #1E7A46`; `--text-error: #B3261E`; `--border-default: #111111`; `--border-error: #B3261E`; `--border-success: #1E7A46`; pairing: mint/pink/chrome/`#fefefe` take `#111111` text; `#E84E45` takes `#FFFFFF` only for >=18.66px bold display text and `#111111` for smaller text
- dark: "Neon Night" variant via `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`; `--bg-primary: #141414` (chrome black); `--bg-secondary: #1F1F1F`; `--text-primary: #F5F5F5`; `--text-secondary: #C9C9C9`; `--primary: #E84E45` (neon red); `--secondary: #FFC1CC` (neon pink); `--border-default: #E0E0E0`; `.checker` stops `#111111`/`#2A2A2A`; intensified `--shadow-neon` glows
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 16px`; `--shadow-sm`; `--shadow-md`; `--shadow-neon`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1050`; `--z-toast: 1100`; retro frame `border: 5px double #E84E45` (`var(--primary)`)
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional slow `.neon-sign` flicker animation disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` for `'Lobster'` and `'Poppins'`; `--font-display: 'Lobster', cursive` (logo, section headlines, card titles, big numerals); `--font-base: 'Poppins', sans-serif` (body, buttons, forms, nav)
- scale: `#FFFFFF` on `#E84E45` restricted to >=18.66px bold display text; never set long-form body copy in Lobster
- icons: Google Material Symbols only (`restaurant`, `local_dining`, `icecream`, `coffee`, `star`, `check`, `arrow_forward`, `expand_more`, `close`, `dark_mode`, `light_mode`, `check_circle`, `error`); inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: `.btn--primary` glossy diner red with chrome sheen (`box-shadow: inset 0 1px 0 rgba(255,255,255,0.6)`); `.btn--chrome`/`.btn--secondary` silver gradient `linear-gradient(180deg, #FFFFFF, #E0E0E0 45%, #B8B8B8 55%, #F5F5F5)` with `#111111` text; `.btn--danger` distinct in both Light and Neon Night modes
- card: `.card` uses `--bg-secondary`, `--border-default`, `--shadow-sm`; featured card adds `5px double var(--primary)` retro frame
- other: `.checker` (`repeating-linear-gradient(45deg, ...)` using `var(--check-black)`/`var(--check-white)` or `var(--primary)`/`var(--check-white)`, tile scale via `background-size`); `.chrome-text` (silver gradient + `background-clip: text`, `--text-primary` fallback); `.neon-sign` (layered `text-shadow`/`box-shadow` glows in `--primary`/`--secondary`, AA contrast on base text); `.halftone` (`radial-gradient(circle, rgba(17,17,17,0.08) 1px, transparent 1.5px)`, `background-size: 12px 12px`); chrome arrow connectors (metallic gradient on `arrow_forward` or `clip-path` chevrons); `.input-group` email form pairing color with `check_circle`/`error` Material icons

## SECTIONS
- header: sticky; Lobster logo (e.g., "Rosie's Diner"); anchor nav (Features, How It Works, Pricing, FAQ); "Neon Night" theme toggle; mobile menu at `--z-dropdown`
- hero: split-screen mint (`#9ED9CC`) / pink (`#FFC1CC`) via `linear-gradient` or `clip-path` (stacks vertically on mobile) with `.halftone` texture; `.neon-sign` Lobster headline with layered glow; subhead; `.btn--primary` "See the Menu" + `.btn--chrome` "Watch Our Story" modal trigger; "Since 1955" badge; `.checker` bottom divider strip
- features: 3 cards (e.g., "Flame-Grilled Classics", "Hand-Spun Milkshakes", "All-Day Breakfast"); chrome Material icon badge, Lobster title, short copy
- how_it_works: 3 steps ("Grab a Booth" -> "Order at the Counter" -> "Dig In"); numbered chrome-gradient badges linked by chrome arrow connectors; desktop flex row, mobile column with arrows rotated 90deg
- testimonials: 3 quote cards; 5-star Material `star` ratings; pink initial avatars; customer name + descriptor
- pricing: 3 tiers (e.g., "The Single", "The Double Deck" featured, "The Grand Slam"); featured tier gets `5px double var(--primary)` frame, `.neon-sign` "Most Popular" badge, elevated scale/shadow; feature lists with Material `check` icons; one `.btn` per tier
- faq: accordion of 4-5 real diner questions with rotating `expand_more` chevrons
- cta: full-width `.checker`-framed panel; big Lobster headline; email `.input-group` + glossy submit
- footer: `.checker` top border; link columns (Menu, About, Locations, Careers, Privacy, Contact); Material Symbols social icons; copyright line

## DO / DONT
- do: tokenize mandated base surface (`#9ED9CC`/`#111111`), Lobster display face, `5px double #E84E45` frame, and `.checker` pattern in CSS variables/classes; ship mandatory "Neon Night" dark variant; keep neon glows decorative while text meets AA contrast
- dont: use pure `#ffffff` as background (use `#fefefe`); place pink text on mint or mint text on pink; use `#FFFFFF` on `#E84E45` below 18.66px bold; use raw `#ccc`/`#fff` stops in `.checker`; set body copy in Lobster; use inline SVGs, local icon files, or lorem ipsum
