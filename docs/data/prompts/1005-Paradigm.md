# THEME: Paradigm
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: High-trust B2B data/research intelligence; nocturnal hero dawn transitioning to crisp light editorial surfaces, sharp 4px architectural corners, tabular numeric density, restrained electric-iris blue reserved for in-product actions.
- brand: Invent fictional B2B data/research brand, product, and copy; never use "Paradigm", real company names, logos, trademarks, or product names; consistent BEM naming convention.

## TOKENS
- light: `--color-midnight-ink`: `#080b12` (`--text-primary`, hero bg); `--color-paper`: `#fefefe` (`--bg-primary`; `#ffffff` permitted ONLY for hero primary btn fill and product mockup card surface); `--color-fog`: `#f6f7f8` (`--bg-secondary`, trust bar); `--color-pearl`: `#edeef1` (`--bg-tertiary`); `--color-stone`: `#d9d9d9`; `--color-lavender-mist`: `#dbdbee` (table row dividers/hero tint); `--color-mist`: `#b5b9c4` (`--border-default`); `--color-pewter`: `#9898ae`; `--color-steel`: `#848a9c`; `--color-smoke`: `#acacae`; `--color-ash`: `#9d9ea1`; `--color-iron`: `#606167`; `--color-graphite`: `#6c6d73` (`--text-secondary`); `--color-slate`: `#4f535e`; `--color-charcoal`: `#2b2b2c`; `--color-electric-iris`: `#0a33ff` (`--primary`); `--color-periwinkle`: `#7f90ce` (`--secondary`); `--color-hero-dawn`: `linear-gradient(180deg, #010b18 0%, #010818 16%, #103b91 49%, #4c7de8 78%, #bad0ff 97%)`; category/status pairs: `--color-sky-whisper` `#e2efff` / `--color-sapphire-ink` `#061353`; `--color-mint-whisper` `#e4f3e2` / `--color-forest-ink` `#03350f` (`--text-success`, `--border-success`); `--color-sprout-whisper` `#d6ffe0`; `--color-saffron-whisper` `#faeed1` / `--color-amber-ink` `#423301`; `--color-blossom-whisper` `#ffe6f7` / `--color-mulberry-ink` `#600537`; `--color-plum-ink` `#21034d`; `--color-crimson-ink` `#580101` (`--text-error`, `--border-error`); `--color-apricot-whisper` `#fee8dd` / `--color-russet-ink` `#581c01`.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; `--bg-primary: #0b0f17`; `--bg-secondary: #121826`; `--bg-tertiary: #1a2130`; `--text-primary: #f4f6fa`; `--text-secondary: #a9b0bf`; `--text-muted: #7f8696`; `--border-default: #2a3142`; `--border-subtle: #1f2533`; `--primary: #0a33ff`; `--primary-hover: #4c7de8`; hero surface stays dark in both themes.
- shape: max-width `1200px`; section gap `80px` desktop; card pad `16px`; element gap `8px` (`--spacing-gap`); spacing `4,5,6,7,8,9,10,12,14,16,24,32,40,60,120,188px`; radius `--radius-sm`/`--radius-md`: `4px`, `--radius-lg`: `16px`, `--radius-pill`: `100px`; shadows `--shadow-sm: rgba(0,0,0,0.04) 0px 1px 3px 0px`, `--shadow-md: rgba(0,0,0,0.06) 0px 1px 3px 0px`, `--shadow-lg: rgb(255,255,255) 0px 0px 24px 0px inset`, `--shadow-xl: rgba(0,0,0,0.09) 0px 4px 40px 0px`, `--shadow-focus: rgba(76,120,250,0.14) 0px 0px 0px 3px`.
- motion: `--transition-fast: 150ms ease`, `--transition-normal: 250ms ease`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`, `--z-modal: 1000`, `--z-toast: 1100`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `--font-display: "Lora", Georgia, serif` (Atacama VAR sub, 44px+, wt 400-500, tracking `-0.06em` to `-0.05em`, lh `1.0-1.1`); `--font-base: "Inter", system-ui, sans-serif` (wt 400/500/600/700, tabular numerals on numeric data); `--font-mono: "Inter", ui-monospace, monospace`.
- scale: `--text-caption: 12px`, `--text-body-sm: 14px`, `--text-body: 16px`, `--text-subheading: 18px`, `--text-heading-sm: 21px`, `--text-heading-lg: 44px`, `--text-display: 54px`.
- icons: Material Symbols Outlined mandatory; only SVG exception is thin-stroke (`~1.5px` in `#080b12`/`#6c6d73`) outlined X/check list markers and monochrome trust logos.

## COMPONENT OVERRIDES
- btn: `4px` radius; hero primary (`#ffffff` fill, `#080b12` text); hero secondary (transparent, white text); outlined (slate border, `#080b12` text); danger (crimson); accent blue `#0a33ff` ONLY for in-product actions (table "Enrich", active tabs, active steps, selected-row checks), never landing CTAs.
- card: `4px` radius, `16px` pad, subtle border, `--bg-primary`, `--shadow-sm`; product mockup card: `4px` radius, `#ffffff` surface, `rgb(255,255,255) 0 0 24px 0 inset` glow, optional `linear-gradient(135deg, #7b95c4, #dfecff)` low-opacity backdrop, `16px` interior pad.
- other: Data Table (white surface, `1px #dbdbee` row dividers; `13px` Inter 500 `#6c6d73` header; `14px` wt 400 `#080b12` tabular cells, `~44px` row height, `9-12px` v pad; `#0a33ff` square checkbox on first selected row; `4px` status pills `4px/8px` pad `12px` wt 500 w/ `1px` border: Forest Ink "Highest"/"High", Crimson Ink "Low"; right-edge `#0a33ff` "Enrich" btn `4px` radius `6px/12px` pad `13px` wt 500 white; category tags `4px` radius `2px/8px` pad `12px` wt 500 pastel wash + matching dark ink + `1px` border); Tabs (`100px` pills on transparent bar; inactive `14px` Inter 450 `#6c6d73` `1px #b5b9c4` border; active `#080b12` text `1px #080b12` border white fill); Step Indicator (`100px` pills `13px` Inter 500 `6px/12px` pad; active `#0a33ff` white "Step 1"; inactive white fill `1px #b5b9c4` `#2b2b2c`).

## SECTIONS
- header: Minimal top bar; brand mark left, 4 nav items center, "Log in" text + "Request a demo" outlined btn right + theme toggle.
- hero: Full-bleed `#080b12` (with `--color-hero-dawn`), `1200px` inner container; left-aligned `54px` Lora white headline, `18px` Inter muted gray subhead, 2 side-by-side CTAs (hero primary white + hero secondary transparent), tabs row, and edge-to-edge product mockup card w/ realistic B2B data table (`#dbdbee` tint/dividers).
- extra: Trust Logo Bar (`#f6f7f8` full-width band, `48px` v pad, centered `14px` Inter 400 `#6c6d73` eyebrow, single horizontal row of 5 monochrome fictional logos at `24px` height, `72px` gap).
- features: 3 cards with icon, heading, description.
- how_it_works: Centered heading over horizontal row of 3 `100px`-pill step indicators with titles and descriptions.
- testimonials: 3 cards with quote, author, role, company; no people photos (initials in circle or Material Symbol avatar only).
- pricing: 3 tiers (realistic B2B data copy); middle tier highlighted with `1px #0a33ff` border + "Most popular" pastel/dark-ink badge; outlined/secondary CTAs (not blue filled).
- faq: 5 FAQ items in accessible `<details>`/`<summary>` or button/panel accordion.
- cta: Dark band with white primary button.
- footer: Secondary links, brand mark, copyright.

## DO / DONT
- do: Use `#fefefe` for near-white surfaces (reserve `#ffffff` only for hero primary btn fill and product mockup card); use Tailwind + `@layer components` + strict BEM; reserve `100px` pills strictly for tabs and step indicators; enable tabular numerals on numeric data.
- dont: No `#0a33ff` blue filled buttons on landing/pricing CTAs; no people photos in testimonials; no inline SVGs beyond thin-stroke X/check list markers and monochrome trust logos; no switching hero out of dark mode.
