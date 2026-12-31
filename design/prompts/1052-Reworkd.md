# THEME: Reworkd
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Crisp daylight SaaS; airy white-to-lavender washes, editorial serif headlines with blue gradient second lines, strict 6px rectangular geometry, browser-chrome data mockup, single Mint Pulse active signal.
- brand: Invent fictional brand name, product, and English copy; never use "Reworkd", its logo, trademarks, or product names.

## TOKENS
- light: daylight primary; `--bg-primary`: `#fefefe`; `--bg-secondary`: `#f0f5fe`; `--text-primary`: `#272c30`; `--text-secondary`: `#526068`; `--border-default`: `#e3e8ea`; palette: `--color-iris-blue`: `#3161df`, `--color-cobalt`: `#3e79ea` (primary CTA only), `--color-sky-glow`: `#3e9ed0` (minor accent), `--color-mint-pulse`: `#89ecb0` (Active status/success only), `--color-midnight-iris`, `--color-ink` (text/borders, never large fills except sunset banner), `--color-pure-white`, `--color-lavender-mist`, `--color-pale-slate` (`1px` hairline border), `--color-dove-gray`, `--color-iron` (hero subtext), `--color-graphite` (hero eyebrow), `--color-slate-mist`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`. Closed gradients (no stacking): Headline Fill `linear-gradient(#5897f7, #3872e6)` (text-clip line 2 only); Hero Aurora radial at `57% 0%` (`rgb(0,89,255)` -> `rgba(129,118,255,0.73)` at `36.5%` -> transparent) over Lavender Mist -> white linear wash; Section Wash linear Lavender Mist -> `rgb(195,217,250)` sparingly.
- dark: `--bg-primary`: `#1a1d21`; `--bg-secondary`: `#272c30`; `--text-primary`: `#fefefe`; `--text-secondary`: `#a6b4ba`; `--border-default`: `#3a4148`.
- shape: `--radius-sm`/`--radius-md`/`--radius-lg`: `6px` (all rectangles; no intermediate radii); `--radius-pill`: `9999px` (pills, tags, circular icons only); shadows `--shadow-sm`, `--shadow-md`, `--shadow-xl`, `--shadow-product-mockup` (layered shadow stack on hero product mockup and hover states only; static cards use `1px` Pale Slate border, no shadow); spacing `4px` base (`--spacing-4` to `--spacing-136`), `--max-width`: `1200px`, `--section-gap`: `64px`, `--card-padding`: `12px`, `--element-gap`/`--spacing-gap`: `12px`; `--z-dropdown`: `100`, `--z-modal`: `1000`, `--z-toast`: `2000`.
- motion: `--transition-fast`: `150ms`; `--transition-normal`: `250ms`; `--ease-standard`: `cubic-bezier(0.4,0,0.2,1)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-selecta`: `Fraunces` (Selecta substitute, display headlines `40px+` only, never body); `--font-suisse-intl`: `Inter` (Suisse Intl substitute, all UI chrome); `--font-geist-mono`: `Geist Mono` (code/eyebrows); `--font-geist-sans`: `Inter` (Geist Sans substitute).
- scale: `--text-caption`: `10px` (eyebrows `10-12px` Geist Mono `0.15em` tracking); `--text-body`: `14px` (Suisse Intl `0.01-0.05em` positive tracking); `--text-heading-sm`: `18px`; `--text-heading`: `40px`; `--text-heading-lg`: `56px`; `--text-display`: `80px`; tight negative tracking on Selecta `40px+` down to `-0.025em`.
- icons: Google Material Symbols exclusively (no raw inline SVGs or local icon files).

## COMPONENT OVERRIDES
- btn: Primary CTA uses `--color-cobalt` (`#3e79ea`, only filled chromatic button); outlined Sign Up button in nav.
- card: Elevated Card (`6px` radius, `12px` pad, `1px` Pale Slate hairline border, no static shadow; layered shadow stack + `translateY(-2px)` on hover).
- other: Mint Pulse (`#89ecb0`) reserved exclusively for Active status badges/success; Hero Product Mockup card features browser chrome (3 dots + tab bar) and data table (Geist Mono IDs, Suisse Intl descriptions, Mint Pulse Active badges, `--shadow-product-mockup`).

## SECTIONS
- header: logo left, ghost nav items (Features, Pricing, Blog, Docs), outlined Sign Up button right + theme toggle.
- hero: radial Iris Blue aurora (`57% 0%`) over Lavender Mist -> white wash (never flat white); centered Geist Mono `10-12px` (`0.15em` tracking) Graphite eyebrow, Selecta `80px` 2-line headline (line 1 solid Ink, line 2 `#5897f7 -> #3872e6` gradient text-clip), Suisse Intl `16px` Iron subtext, single Cobalt CTA; wide product mockup card below with browser chrome + data table.
- features: 3 Elevated Cards (`6px` radius, `12px` pad, `1px` Pale Slate border, hover shadow stack), icon + title + body.
- how_it_works: 3 numbered steps with Selecta title and body.
- testimonials: centered quotes with author name and role.
- pricing: 3 Elevated Card tiers; middle tier highlighted with Cobalt border or shadow.
- faq: keyboard-accessible accordion (`aria-expanded`).
- cta: centered Selecta headline + single Cobalt CTA button.
- footer: secondary links, logo, copyright, theme toggle.
- extra: Sunset Banner above nav (full-width Ink bar, white `12px` text, underlined Cobalt email link).

## DO / DONT
- do: keep daylight system with closed 2-blue palette (`#3161df` Iris Blue, `#3e79ea` Cobalt, `#3e9ed0` Sky Glow); apply `#5897f7 -> #3872e6` text-clip gradient to line 2 of hero/section headlines only; keep `6px` for rectangles and `9999px` for pills/tags/circles.
- dont: reference "Reworkd" or its trademarks; use Selecta (`Fraunces`) below `40px` or for body text; put aurora backgrounds on cards or stack gradients; use dark backgrounds for cards/sections or large Ink fills; use green outside `#89ecb0` Active/success indicators; use intermediate border radii.
