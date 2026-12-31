# THEME: Sublime
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: calm editorial minimalism; paper canvas with one saturated moss-green CTA per view, pastel note surfaces, single-weight typography, shadowless flat elevation, and offset/rotated collage cards
- brand: invent fictional brand/product/copy in English; never use "Sublime", its logo, trademarks, or product names; use `https://placehold.co/` for placeholder imagery

## TOKENS
- light: `--color-moss-green: #38744d`; `--color-signal-cyan: #00aaff`; `--color-ice-wash: #e0f5ff`; `--color-mint-whisper: #cbffa6`; `--color-pure-black: #000000`; `--color-graphite: #181816`; `--color-paper: #ffffff`; `--color-bone: #efefef`; `--color-stone: #908f8e`; `--color-fog: #a29e9c`; `--color-slate: #6a6967`; semantic `--primary: var(--color-moss-green)`, `--secondary: var(--color-graphite)`, `--bg-primary: var(--color-paper)`, `--bg-secondary: var(--color-bone)`, `--text-primary: var(--color-pure-black)`, `--text-secondary: var(--color-fog)`, `--text-success: var(--color-moss-green)`, `--text-error: #d32f2f`, `--border-default: var(--color-fog)`, `--border-error: #d32f2f`, `--border-success: var(--color-moss-green)`; use `#fefefe` for elevated near-white surfaces, `#ffffff` for page canvas
- dark: invert surfaces and text to near-black canvas with light text under `@media (prefers-color-scheme: dark)` and `.dark`; preserve `--color-moss-green` and `--color-signal-cyan` accents with contrast-adjusted pairing
- shape: `--radius-sm/md/lg: 5px`; pills `999px`; footer top-edge `40px`; `--shadow-sm: none`; `--shadow-md: none`; spacing `--spacing-8: 8px`, `--spacing-gap: 15px`, `--spacing-20: 20px`, `--spacing-60: 60px`, `--spacing-100: 100px`, `--spacing-160: 160px`, `--spacing-200: 200px`; max-width `1200px`; section gap `80px-120px`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 300ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Control Upright', 'Inter', sans-serif` (Google Fonts Inter, weight `400` only, `font-feature-settings: "ss12" on, "ss09" on`); `--font-serif: 'Times New Roman', 'Source Serif Pro', serif` (Google Fonts Source Serif Pro, weight `400` only, `"ss12" on`); single-weight system (no bold weights; hierarchy via size and color only); serif only for body paragraphs and quotes
- scale: sans `--text-caption: 12px` (`+0.096px`, lh `1.39`), `--text-body-sm: 14px` (`-0.21px`, lh `1.39`), `--text-body: 16px` (`-0.32px`, lh `1.39`), `--text-body-lg: 18px` (`-0.36px`, lh `1.39`), `--text-subheading: 24px` (`-0.48px`, lh `1.13-1.16`), `--text-heading-sm: 28px` (`-0.56px`, lh `1.13-1.16`), `--text-heading: 64px` (`-1.28px`, lh `0.90-1.00`), `--text-display: 142px` (`-2.84px`, lh `0.90-1.00`); serif `14px` (`-0.03em`), `16px-18px` (`-0.02em`), lh `1.20-1.39`; display headlines (`64px+`) always centered
- icons: Google Material Symbols (small organic bird/leaf logo icon, centered Pure Black circular play icon on media cards)

## COMPONENT OVERRIDES
- btn: Green Filled Action (`--color-moss-green` fill, white text, 14px, `-0.21px` tracking, `5px` radius, `8px 18px` padding; sole saturated element per view; brightness hover + focus ring); Outlined Nav ("login": transparent, `1px` Stone border, Pure Black text, `5px` radius, `8px 18px` padding)
- card: Text Note Card (`--color-ice-wash` or `--color-mint-whisper` bg, Pure Black text, 14-16px, `18-25px` padding, `5px` radius, no border/shadow, optional Pill Tag at bottom); Image Collage Card (Paper surface, `1px` Fog border, `5px` radius, `18px` padding around image fill, slight offset/rotation); Media Card with Play Overlay (image fill, `1px` Fog border, `5px` radius, centered circular Pure Black play button)
- other: Pill Tag (`--color-signal-cyan` fill, white text, `999px` radius, 12px, `4px 12px` padding); Quote Block (centered Stone text, 28px, lh `1.13`, `200px+` vertical padding, whitespace as container); Green Inline Text Block (Moss Green 14px text on Paper inside `5px`-radius fill-less container)

## SECTIONS
- header: non-sticky (scrolls with page), transparent bg, `50px` top padding, `15px` logo-to-actions gap; left: organic bird/leaf icon + 16px Pure Black wordmark; right: theme toggle + outlined "login" + green "try now" (`10px` gap)
- hero: centered `142px` display headline + full-width 3D-rendered sculptural placeholder image below
- features: centered `64px` heading + 3 cards (Text Note Card or overlapping/rotated Image Collage Card style)
- how_it_works: 3 numbered steps, centered, generous spacing
- testimonials: centered Quote Blocks in Stone 28px with `200px+` vertical padding
- pricing: 3 tiers using flat surface-color cards (no shadows); one tier highlighted with `--color-mint-whisper`
- faq: accordion items with `1px` Fog borders and `5px` radius
- cta: centered headline + green action button
- footer: Bone or Paper bg, `40px` top-edge radius, `25px` padding, 14px Fog text, secondary links

## DO / DONT
- do: keep Inter/Source Serif Pro at weight 400 only; center 64px+ headlines at lh `0.90-1.00`; limit Moss Green to 1 element per view; keep Paper `#ffffff` canvas and tint content cards with Ice Wash/Mint Whisper; use `999px` pills vs `5px` functional buttons; offset/rotate collage cards; reserve `142px` for hero only (section headings max `64px`)
- dont: no extra font weights; no serif on UI controls/nav/buttons; no card drop shadows; never pair Moss Green and Signal Cyan on the same element; no radius between `5px` and `999px` on standard components; never left/right-align display headlines; never fill large areas with Signal Cyan
