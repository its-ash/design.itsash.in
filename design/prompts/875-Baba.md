# THEME: Baba
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm, approachable care-platform editorial aesthetic pairing radiant red signature bands and cream paper canvas with hyperlegible typography and soft translucent overlays
- brand: fictional brand name, product, and English copy; never use "Baba", its logo, trademarks, or product names

## TOKENS
- light: `--color-baba-red: radial-gradient(140% 120% at 15% 0%, #d0302a 0%, #bc2823 60%)` (`--secondary`); `--color-signal-red: #ea1111` (`--primary`); `--color-red-light: #cc5c56`; `--color-cream-paper: #faf9f1` (`--bg-primary`, main page canvas); `--color-white: #ffffff` (`--bg-secondary`); `--color-ink: #2a1d18` (`--text-primary`); `--color-soft-ink: #3e312c` (`--text-secondary`); `--color-warm-gray: #645953` (`--text-muted`); `--color-paper-divider: #ede7e2` (`--border-default`); `--color-blush: #f8e2db`; light bg pairs with dark text, dark bg (red, ink) pairs with light text (white, cream)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class (`localStorage` persisted); invert cream paper to warm dark surface (e.g. `#1a1410`), ink to light cream text, blush to muted dark blush, deepen red bands slightly while preserving contrast pairing
- shape: spacing `4,8,12,16,20,24,32,36,40,48,56,64,72,80,88,128`, `--spacing-gap: 8px`; radius `--radius-sm: 6px`, `--radius-md: 12px`, `--radius-lg: 16px`, `--radius-xl: 32px`, `--radius-pill: 9999px`; shadows `--shadow-sm: 0 1px 3px rgba(0,0,0,0.1), 0 1px 2px -1px rgba(0,0,0,0.1)`, `--shadow-md: 0 12px 30px rgba(42,29,24,0.16)`, `--shadow-lg: 0 22px 70px rgba(0,0,0,0.28)`, `--shadow-xl: 0 32px 64px -16px rgba(61,0,23,0.45)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Atkinson Hyperlegible Next', 'Atkinson Hyperlegible', Arial, sans-serif` (Google Fonts: `Atkinson Hyperlegible`); `--font-display: 'Söhne', 'Arial', 'Helvetica Neue', sans-serif` (Google Fonts sub: `Inter`)
- scale: `--text-eyebrow`: 500 13px/1.25 Base +0.325px; `--text-nav`: 400 15px/1.63 Base (navbar 16px/24px 400); `--text-card-heading`: 400 16px/1.5 Display; `--text-body`: 400 16px/1.5 Base (or -0.48px compacted); `--text-heading`: 600 36px/1.15 Display -0.72px; `--text-statistic`: 400 54px/1 Display; `--text-section-heading`: 600 56px/1.05 Display -1.68px; `--text-display`: 600 68px/1 Display -2.04px (also -0.36px track at 24px)
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Light Conversion (on red): `#ffffff` fill, `#bc2823` text, Atkinson 15px/22.5px 500, 12px radius, 0 20px pad, 44px height; Signal Conversion (on cream/white): `#ea1111` fill, `#ffffff` text, 12px radius, 12px 20px pad, Atkinson 15px/22.5px 500; Dark Utility: `#2a1d18` fill, `#faf9f1` text, 12px radius, 12px 20px pad, Atkinson 15px/22.5px 500; Outlined Eligibility (hero secondary): transparent fill, 1px `#faf9f1` border, `#ffffff` text, 12px radius, 0 20px pad
- card: White Content Card (`#ffffff` fill, 16px radius, 36px pad, `--shadow-sm`); Floating Care Plan Card (translucent red surface, 16px radius, 36px pad, `--shadow-md`, 24px/30px 500 white heading, white service rows at 92% opacity)
- other: Step Numeral Marker (20px rounded-square, `#ffffff` fill, `#bc2823` 14px/20px Atkinson 600 active numeral, inactive at reduced opacity); Avatar Conversation Pair (circular portrait crops with thin light ring, compact 11px display labels, separated by white audio-wave icon)

## SECTIONS
- header: 73px height, 1px bottom border on cream; Atkinson 16px/24px 400 nav text (92% white on red, Ink on cream); compact white 12px-radius conversion button separate from text links
- hero: Baba Red gradient band; Left: 68px/68px weight 600 white headline (-2.04px track) + Outlined Eligibility button; Right: 32px-radius candid lifestyle photo with floating 92%-opacity white 16px/24px status pills (9999px radius, 12px 16px pad, `rgba(255,255,255,0.12)` fill)
- features: 3 White Content Cards (`#ffffff`, 16px radius, 36px pad, `--shadow-sm`)
- how_it_works: Red panel (32px radius, no border, Baba Red gradient, 32px horizontal pad); 56px/58.8px weight 600 white title; 3 numbered care steps with 20px rounded-square numeral markers and 24px/30px weight 500 white step text divided by 1px `rgba(255,255,255,0.2)` rules; Floating Care Plan Card + floating Avatar Conversation Pair on red field
- testimonials: White Content Cards on Cream Paper canvas with quote, circular avatar, name, role
- pricing: 3 cards on Blush (`#f8e2db`) or White surfaces; middle tier highlighted with Signal Red (`#ea1111`) CTA; feature lists with Google Material check icons
- faq: Cream Paper bg; Left: 36px/41.4px weight 600 Ink intro; Right: transparent ruled rows, Ink questions, 1px `#ede7e2` bottom border, 24px vertical pad, Soft Ink open answers, small right-aligned unboxed chevron
- cta: Blush statement panel or Baba Red band with large display copy + Signal Red conversion button
- footer: full-width Baba Red; dense multi-column navigation; white text at 92% opacity and Cream Paper text on red

## DO / DONT
- do: use Cream Paper `#faf9f1` as main page canvas; load `Inter` (Söhne sub) and `Atkinson Hyperlegible` from Google Fonts; use translucent floating status pills and care-plan overlays on red surfaces
- dont: use pure `#ffffff` as main page canvas; box FAQ chevrons; use inline SVGs or local icon files; use "Baba", its logo, trademarks, or product names
