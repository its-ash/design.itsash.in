# THEME: Sunlit Eucalyptus Grove on Warm Parchment
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: sunlit botanical editorial on warm parchment cream; crisp ink typography, oversized 400-weight serif display, electric lemon micro-accents
- brand: invent fictional brand name, product, and English copy; never use "Airtree", "airtree", or real trademarks, logos, or product names

## TOKENS
- light: `--color-parchment-cream: #f7f6e3` (`--bg-primary`, `--bg-secondary`; `#fefefe` only where near-white needed, never pure white); `--color-ink-black: #262d29` (`--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`); `--color-electric-lemon: #ffff48` (sole saturated accent, filled CTA bg only)
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; invert canvas to `#262d29` with `#f7f6e3` text; `--color-electric-lemon` stays `#ffff48`; destructive states use ink + border treatment (never a second saturated hue)
- shape: `--radius-sm: 8px` (arrow buttons); `--radius-md: 18px`; `--radius-lg: 37px` (cards); `--radius-pill: 9999px` (CTAs); `--shadow-sm: none; --shadow-md: none`; spacing base 4px (`--spacing-8: 8px`, `--spacing-12: 12px`, `--spacing-20: 20px`, `--spacing-28: 28px`, `--spacing-112: 112px`), `--spacing-gap: 20px`, `--section-gap: 112px` (75-112px); max-width 1280px; card padding 37px; element gap 9-20px
- motion: `--transition-fast: 150ms ease; --transition-normal: 250ms ease; --ease-standard: ease`; `--z-dropdown: 10; --z-modal: 50; --z-toast: 100`

## TYPOGRAPHY & ICONS
- fonts: `--font-prody: 'Playfair Display', serif` (400 only, Prody substitute); `--font-suisseintl: 'Inter', sans-serif` / `--font-suisseintl-book` (`--font-base`, Inter 400/500/600, SuisseIntl/Book substitute); line-height 1.15 across scale
- scale: `--text-caption: 13px; --text-body: 16px; --text-subheading: 19px; --text-heading-sm: 21px; --text-heading: 33px; --text-heading-lg: 42px; --text-display: 131px` (never <80px for Prody display)
- icons: Google Material Symbols/Icons only (1.5px stroke arrows, 12px heart, check icons); no inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Pill CTA filled (`#ffff48` bg, `#262d29` text, 9999px radius, 8px 18px padding, Inter 400 14px, max 1/section); Pill CTA ghost (transparent, 1px low-opacity parchment/ink border, 9999px radius, 8px 18px padding, Inter 400 13px, ink text); Carousel arrow button (40x40px, 8px radius, 1px ink border, transparent, hover fills ink + inverts arrow to parchment)
- card: Portfolio card (37px radius, no visible border, cream bg or edge-to-edge 37px image clip, bottom-left 14px Inter 400 label in parchment with subtle shadow over photo or ink over solid; horizontal scroll row, 28px gap, arrow controls); Portfolio program card (cream bg, 37px radius, 37px padding, Inter 600 21-33px ink headline + yellow pill CTA, text only)
- other: BEM naming; nav links use subtle opacity hover (no bg change)

## SECTIONS
- header: fixed top bar, cream bg, no border/shadow; left wordmark SuisseIntl 400 ~21px ink; center/right 3 link groups 13px SuisseIntl Book 400, 9px gap, each preceded by 4px circle outline dot; far right pill CTA (ghost or filled)
- hero: full-bleed atmospheric band with sky-to-cream wash overlay + scattered asymmetric organic decorative dots (4-12px, warm accent hue, hero/transitional sections only); centered Prody/Playfair 131px weight 400 lh 1.15 ink headline; optional 19px Inter 400 subtext; max-width 960px, 112px vertical padding
- features: 3 cream cards, 37px radius, 37px padding, flex column 20px gap; Material Symbol icon, Inter 600 21px heading, Inter 400 16px body
- how_it_works: 3 numbered steps 1-3; Prody/Playfair 42px numeral, Inter 600 21px title, Inter 400 16px description; row desktop -> column mobile
- testimonials: centered max-width 720px; Inter 400 13px ink attribution; Inter 400 28px ink quote with curly typographic quotes; company name + 12px heart icon below at 14px; two 40x40px ghost arrow buttons (8px radius, 1px ink border) centered 37px below
- pricing: 3 cream cards, 37px radius, 37px padding; Inter 600 21px tier, Prody 42px price, check-icon feature list; filled CTA for recommended tier (ink border or subtle accent), ghost for others
- faq: accordion; Inter 500 19px question + expand/collapse icon; Inter 400 16px answer
- cta: centered on cream canvas, 112px vertical padding; Prody 42px headline, Inter 400 19px subtext, filled pill CTA
- footer: cream bg, 37px padding; single row 13px Inter 400 ink text links separated by spacing; no dividers, no social icons beyond simple wordmark repetition
- extra: Logo strip (single horizontal row of grayscale monochrome company wordmarks in ink, ~40px cap height, ~75px horizontal spacing); horizontal Portfolio scroll row + Program cards

## DO / DONT
- do: `#f7f6e3` canvas (never pure white; `#fefefe` only where near-white needed); `#ffff48` only for filled primary CTAs (max 1/section); Playfair Display 400 >=80px for display; monochrome logos only; elevation via radius + background contrast
- dont: bold Prody at 131px; Prody <80px; box-shadows on cards/buttons; gradients on buttons/cards/page backgrounds (except hero wash); second saturated color; `#ffff48` on body text, icons, or decorative fills
