# THEME: Aker
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalist architectural monograph; crisp paper-and-mist surfaces, ultra-light Montserrat display scale, full-bleed muted landscape photography, floating corner nav pill
- brand: Invent fictional brand name, product, and English copy; never use "Aker" or any real trademark/logo

## TOKENS
- light: `--color-ink: #000000` (`--text-primary`); `--color-paper: #ffffff` (`--bg-primary`); `--color-char: #1c1c1c` (`--secondary`); `--color-midnight: #070707`; `--color-iron: #262626`; `--color-slate: #38464a`; `--color-mist: #e5e4e4` (`--bg-secondary`, `--border-default`); `--color-smoke: #8d8d8d`; `--color-pewter: #666666` (`--text-secondary`); `--color-ember: #b75928` (`--primary`); `--color-pine: #193f32`; `--color-tide: #002934`; `--color-driftwood: #537179`; `--color-cedar: #776157`; `--color-coral: #df6a6b` (`--border-error`, `.btn-danger`); `--color-primary-action-fill: #494949`; `--text-success: #2e7d32`; `--text-error: #c62828`; `--border-success: #2e7d32`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` on `<html>`; flip `--bg-primary` to `--color-char`/`--color-midnight`, `--text-primary` to `--color-paper`, `--border-default` to `--color-iron`, preserving contrast pairing
- shape: `--radius-sm: 3.2px`; `--radius-md: 8px`; `--radius-lg: 80px`; `--radius-pill: 1584px`; `--shadow-sm: none`; `--shadow-md: none` (zero drop shadows; depth via surface color + photography only); `--spacing-gap: 16px`; max-width 1200px centered, full-bleed sections 100vw, section gap 80px, card padding 16px (24px on feature/pricing cards), element gap 16px; breakpoints 640px, 768px, 1024px; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Proxima Nova', 'Montserrat', sans-serif` (Google Fonts Montserrat 300, 400, 500, 600); `--font-serif: 'Lora', serif` (Google Fonts Lora 400, brand statements/optional quotes only)
- scale: `--text-body` 15px (lh 1.50, ls 0.0100em, w 400); `--text-subheading` 18px (lh 1.50, ls 0.0100em, w 400); `--text-heading-sm` 22px (lh 1.25, ls -0.0200em, w 400); `--text-heading` 36px (lh 1.20, ls -0.0200em, w 300/400; -0.72px); `--text-heading-lg` 62px (lh 1.10, ls -0.0250em, w 300); `--text-display` 168px (lh 0.80, ls -0.0250em, w 300; -4.2px); overline 12px w 400 ls 0.12px `--color-smoke`
- icons: Google Material Symbols Outlined (`menu` 16px, right-arrow 14px, check, rotating chevron); no inline SVGs or local icons

## COMPONENT OVERRIDES
- btn: Text-Arrow Ghost no fill/border, 13-15px Montserrat 400 + trailing `→` 16px (`#ffffff` on dark/photo, `#000000` on light); Pill variant 80px radius, 19px 16px padding, outlined; Filled Dark `#1c1c1c` fill, 80px radius, `#ffffff` 13px w 500, 19px 16px padding (used sparingly); `.btn-danger` uses `#df6a6b`
- card: Feature Card Left `#e5e4e4` bg, 8px radius, 24px padding, 12px `#8d8d8d` overline, 36px w 300 `#000000` heading, bottom-left ghost text-arrow button, bottom-right decorative `#000000` brand mark; Feature Card Right full-bleed photo, 8px radius, `#ffffff` overline/heading/bottom-left ghost button
- other: Pill Badge/Tag 1584px radius, 6-8px 14px padding, 12px w 500 (`#e5e4e4`/`#000000` or transparent/`#ffffff`); Section Label+Heading+Body max-width 600px left-aligned (6-8px overline gap, 24px element gap)

## SECTIONS
- header: fixed top-right Navigation Pill (24px margin, 32px height, 13px x-padding, 1584px radius, `#1c1c1c` bg, 12px w 500 ls 0.12px `#ffffff` brand + 16px `menu` icon); opens `--z-dropdown` 2-col grid of Nav Cards (`#1c1c1c` bg, 8px radius, 4:3 image left, 15px w 400 `#ffffff` title + 12px w 400 `#e5e4e4` desc + 14px right-arrow); closes on outside click and `Esc`
- hero: 100vw x 100vh full-bleed muted landscape/cityscape photo (placeholder URL), 0px radius; top-left intro paragraph (15px w 400 lh 1.50 `#ffffff`, max-width 400px); bottom-left brand wordmark (168px Montserrat w 300 lh 0.80 ls -4.2px `#ffffff`, 40px padding)
- features: 3-col desktop / 1-col mobile grid, 16px gap, mixing `#e5e4e4` cards and full-bleed photo cards (8px radius, 24px padding)
- how_it_works: 3 numbered list items (01, 02, 03 in 12px w 400 `#8d8d8d`; label 18px w 400 `#000000`), 1px `#e5e4e4` top hairline divider, 6px row gap, 24px v-padding
- testimonials: `#e5e4e4` cards, 8px radius, 16px padding, 15px quote (Montserrat or Lora), 13px w 500 author; surface-shift hover (no shadow), focus-within border highlight
- pricing: 3-tier responsive grid; `#e5e4e4` bg, 8px radius, 24px padding, 12px `#8d8d8d` overline, 48px w 300 price, Material check list, text-arrow or filled dark CTA; highlighted tier uses `#1c1c1c` bg and `#ffffff` text
- faq: 1px `#e5e4e4` dividers; 18px w 500 `#000000` question, 15px w 400 `#666666` answer, rotating Material chevron, smooth CSS/JS toggle + `aria-expanded`
- cta: full-width `#1c1c1c` section, 62px w 300 `#ffffff` heading, 15px `#e5e4e4` subtext, inverted filled button (`#ffffff` bg, `#1c1c1c` text) or `#ffffff` text-arrow button
- footer: `#ffffff` bg, 1px `#e5e4e4` top border, multi-column brand + grouped links (13px w 400 `#666666`, hover `#b75928`), bottom 12px `#8d8d8d` copyright

## DO / DONT
- do: create depth via surface color shifts and muted photography only; left-aligned editorial blocks (max-width 600px); use placeholder image URLs (`picsum.photos`) with matching aspect ratios; include smooth anchor scrolling
- dont: no drop shadows (`none`); no gradients; no center-aligned body paragraphs; no form validation JS unless forms are explicitly requested; no inline SVGs or real Aker trademarks
