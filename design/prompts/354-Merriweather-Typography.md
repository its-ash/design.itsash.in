# THEME: Merriweather Typography
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Typography-driven, editorial, classic-serif aesthetic optimized for screens
- brand: English editorial copy matching classic-serif identity; real copy for every section, zero lorem ipsum

## TOKENS
- light: `--primary:#FFE3C3`; `--secondary:#5B3A30`; `--bg-primary` `#FFE3C3`-tinted background (never pure `#ffffff`; use `#fefefe` where near-white needed); `--bg-secondary`; `--text-primary:#5B3A30`; `--text-secondary`; `--text-success`; `--text-error`; `--border-default`; `--border-error`; `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`: deep `#5B3A30`-derived backgrounds paired with `#FFE3C3` light text
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind CSS (CDN) or clean custom CSS (`@layer`/`@apply`) mapped to CSS vars + generic `.btn`, `.card`, `.input-group`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; respect `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Merriweather',serif` via Google Fonts (identity font for entire page)
- scale: headings, hero display, and section titles MUST carry `font-family:'Merriweather',serif; letter-spacing:-0.03em; line-height:0.9`; body copy relaxes to `line-height:1.6`; all text left-aligned (centered only for short hero/CTA lines if explicitly justified)
- icons: Google Material Symbols only

## COMPONENT OVERRIDES
- btn: standard flex min 44x44px; `.btn-danger` distinct in both themes
- card: `--bg-secondary`, subtle `--border-default` + `--shadow-sm`; hover `translateY(-2px)` + shadow shift; CSS shimmer skeleton
- other: `<details>`/`<summary>` or ARIA accordion; newsletter form in Footer/CTA

## SECTIONS
- header: editorial nav + visible theme toggle (`aria-pressed`, `aria-label`, `localStorage` + `prefers-color-scheme`)
- hero: left-aligned display headline (`-0.03em` tracking, `0.9` leading), editorial copy, CTA
- features: 3 feature cards
- how_it_works: 3 steps
- testimonials: 3 quote cards
- pricing: 3 tiers, middle tier highlighted
- faq: 6+ FAQ accordion items
- cta: final editorial CTA (+ newsletter option)
- footer: secondary links (About, Privacy, Terms, Contact) + newsletter form

## DO / DONT
- do: apply `letter-spacing:-0.03em; line-height:0.9` to all headings, hero display, and section titles; verify `#FFE3C3` <-> `#5B3A30` contrast in both themes; keep text left-aligned
- dont: never use pure white `#ffffff` in light mode; never use raw inline SVGs or local icon files
