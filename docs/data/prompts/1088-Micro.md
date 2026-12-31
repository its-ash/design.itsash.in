# THEME: Micro
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp productivity-workspace aesthetic; `#f5f5f5` paper canvas and `#ffffff` hairline-bordered product cards paired with a full-bleed blue-to-teal hero sky (`#518bdb` to `#36bab8`), high-contrast serif display type, pastel wash feature blocks, and categorically colored marker icons
- brand: invent fictional productivity brand, product name, and English copy; never use "Micro" or its trademarks

## TOKENS
- light: `--color-ink-black: #221f1c`; `--color-paper-white: #f5f5f5`; `--color-pure-white: #ffffff`; `--color-stone-gray: #797267`; `--color-pebble: #8c8a88`; `--color-slate-edge: #27272a`; `--color-azure-action: linear-gradient(to right in oklab, rgb(81, 139, 219) 0%, rgb(54, 186, 184) 100%)`; `--color-teal-pulse: #36bab8`; `--color-mint-wash: #cbfbf1`; `--color-peach-wash: #f8ebd8`; `--color-lavender-wash: #ede9fe`; `--color-teal-mist: #cff2ef`; `--color-coral-marker: #ed6d68`; `--color-amber-marker: #e5a057`; `--color-orchid-marker: #bf89cd`; `--color-forest-edge: #1a3a12`; `--color-signal-green: #3a6b2a`; `--color-live-lime: #7efa55`; semantic `--primary: #518bdb`, `--secondary: #36bab8`, `--bg-primary: #f5f5f5`, `--bg-secondary: #ffffff`, `--text-primary: #221f1c`, `--text-secondary: #797267`, `--text-success: #3a6b2a`, `--text-error: #ed6d68`, `--border-default: rgba(0,0,0,0.065)`, `--border-error: #ed6d68`, `--border-success: #3a6b2a`
- dark: dark tokens under `@media (prefers-color-scheme: dark)` and `.dark` with enforced contrast pairing
- shape: `--radius-sm: 8px` (buttons/inputs/nav); `--radius-md: 14px` (product cards/rows/audio player); `--radius-lg: 18px` (feature blocks/graph nodes/hero mockup); pills `9999px`; `--shadow-sm: 0 1px 3px rgba(0,0,0,0.1), 0 1px 2px -1px rgba(0,0,0,0.1)`; `--shadow-md: 0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.1)`; bordered card `0 0 0 1px oklab(0.24 0.003 0.007 / 0.065)`; pressed button `inset 0 -2px 0 0 rgba(0,0,0,0.2)`; `4px` base unit (`--spacing-4` to `--spacing-240`, `--spacing-gap: 8px`)
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 300ms ease`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (haffer substitute, weights 400/500/600); display `'Playfair Display', serif` weight `900` (perfectlyNineties substitute; hero and section H1s at 700/900 with `+0.02em` positive tracking)
- scale: eyebrow `10px` (lh `1.4`, tracking `1px`); caption `12px` (lh `1.4`); body-sm `14px` (lh `1.5`); body `16px` (lh `1.5`); subheading `18px` (lh `1.5`); heading-sm `24px` (lh `1.4`, tracking `-0.6px`); heading `30px` (lh `1.25`, tracking `0.6px`); heading-lg `48px` (lh `1.2`, tracking `0.96px`); display `72px` (lh `1.0`, tracking `1.44px`); hero-mark `96px` (lh `1.0`, tracking `-2.4px`)
- icons: Google Material Symbols/Icons; color categorically with Teal Pulse, Coral Marker, Amber Marker, Orchid Marker, and Azure (`#518bdb`), never monochrome

## COMPONENT OVERRIDES
- btn: `8px` radius, `10px 16px` padding, Inter 500 `14px` (`8px 12px` Ghost Text); Dark Filled (`--color-ink-black` bg, white text); White Filled (`#ffffff` bg, Ink Black text); Ghost Text (transparent, Ink Black text)
- card: Product Card (`#ffffff` bg, `1px rgba(0,0,0,0.065)` border, `14px` radius, `12px 16px` padding, `--shadow-sm`); Context Graph Node (`#ffffff` bg, `18px` radius, `16px` padding, `2-3px` marker-colored border); Soft Pastel Feature Block (pastel wash bg, `18px` radius, `32px` padding, no border/shadow)
- other: Search/Prompt Input (`#ffffff` bg, `1px rgba(0,0,0,0.1)` border, `8px` radius, `10px 14px` padding, Pebble placeholder, `2px` azure-action focus ring, leading Stone Gray icon); Pill Nav Tab (transparent, Ink Black 500 `14px`, trailing `6px` Stone Gray chevron, `6px 12px` padding, `8px` radius, active Paper White); Sidebar Nav Item (`20px` row height, `12px` x-pad, `8px` radius, 400 `14px`, active Paper White 500, leading `16px` Stone Gray/Ink Black icon); Badge/Tag (transparent or Paper White, `9999px`, `4px 10px`, 500 `12px`; colored status uses marker at `0.15` bg opacity + full text, borderless); Section Eyebrow Pill (white `0.9` opacity, `9999px`, `4px 12px`, 500 `12px` Ink Black, optional `12px` leading icon); Floating Audio Player (`#ffffff`, `14px` radius, `--shadow-md`, `8px 12px` padding, `280-320px` wide, `40px` art, `12px` 600 title, `10px` 400 Stone Gray artist, Stone Gray transport + Ink Black play); Hero Mockup Container (no card chrome, edge-to-edge, `--shadow-md`, `18px` radius, `1px` Forest Edge `#1a3a12` border)

## SECTIONS
- header: nav bar with Pill Nav Tabs + theme toggle
- hero: full-bleed `--color-azure-action` gradient (`#518bdb` to `#36bab8`); centered Eyebrow Pill, `72px` Playfair Display headline (white, `1.44px` tracking, lh `1.0`), `18px` subhead (white `0.9` opacity), button pair (Dark Filled "Sign up" + White Filled "Talk to sales", `32px` gap), floating product mockup overlapping horizon with `1px` Forest Edge border
- features: 3 Soft Pastel Feature Blocks rotating through mint, peach, lavender, teal-mist washes (`18px` radius, `32px` padding, `20-24px` 600 Ink Black title, `14px` 400 Stone Gray body)
- how_it_works: 3 numbered steps, left-aligned copy, floating product UI screenshot cards
- testimonials: card-based quotes with avatar, name, role
- pricing: 3 tiers (Starter, Pro, Enterprise) as Product Cards with feature lists and CTAs
- faq: accordion questions
- cta: centered headline + button on `#f5f5f5` Paper White canvas
- footer: logo, secondary links, copyright

## DO / DONT
- do: restrict blue-to-teal gradient to hero only; use Playfair Display (`30-72px`, `+0.02em` tracking) on hero/section H1s and Inter on body/UI; keep `8px` buttons/inputs/nav, `14px` product rows, `18px` feature blocks/nodes; keep `#ffffff` product cards with `1px` border + two-layer shadow; color icons categorically with named markers
- dont: no gradient sky beyond hero; no display font in body/buttons/nav/product UI; never skip `1px` border on product cards; no `4px` radius on feature cards; no chromatic accents outside named markers; never center body copy in product UI (left-align data; center hero/section H1s only); never use `#000000` text (use `#221f1c`)
