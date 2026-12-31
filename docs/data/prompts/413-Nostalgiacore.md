# THEME: Nostalgiacore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: faded childhood photographs, 00s ephemera, warm degraded color, digital-camera timestamp stamps, wistful comfort; dark mode evokes a dim attic photo album
- brand: English copy only; wistful, comforting, memory-evoking tone (e.g. "Remember it like it was yesterday"); no lorem ipsum

## TOKENS
- light: `--bg-primary:#e8dcc8`; `--bg-secondary:#f2e9d8`; `--text-primary:#4a3d2c`; `--text-secondary:#7a6a52`; `--primary:#c17a4e`; `--accent:#8a9a6b`; `--border-default:#b8a37e`; on-primary `#fff8ec`; near-white `#fefefe` (never pure `#ffffff`); semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; warm sepia browns: `--bg-primary:#2b241a`; `--bg-secondary:#3a3125`; `--text-primary:#e8dcc8`; `--text-secondary:#b8a37e`
- shape: extend `:root` radii/shadows/spacing; `--shadow-md`; `--grain-overlay` (sepia grain on `body`); `--photo-vignette` (on raised surfaces); `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`; `prefers-reduced-motion` disables transforms and grain shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cabin` (`--font-sans`, replaces Century Gothic) and `Courier Prime` (`--font-mono` / `--timestamp-font`, replaces Courier New, for timestamps and display accents)
- scale: extend `:root` text scale tokens
- icons: Google Material Symbols only; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--primary` bg with `#fff8ec` text; focus ring uses `--primary`; `.btn-danger` distinct in both themes
- card: `--bg-secondary`, `--photo-vignette` bg, `--border-default`, `--shadow-md`; mandatory `data-stamp` attribute rendering orange Courier timestamp (e.g. `'00 SUMMER`, `AUG 2003`) via `.card::after`
- other: Tailwind CSS (`@layer`/`@apply`) or clean custom CSS with consistent BEM (`.btn--primary`, `.card`, `.input-group`); modal/popup supported for FAQ answers or newsletter confirmation

## SECTIONS
- header: nav bar with theme toggle (`aria-pressed`, `aria-label`)
- hero: worn photo album cover feel; orange Courier timestamp accent
- features: 3 `.card`s with `data-stamp` timestamps
- how_it_works: 3 steps
- testimonials: cards styled like faded photo captions
- pricing: 3 tiers
- faq: modal/popup or disclosure for FAQ answers
- cta: Final CTA with newsletter confirmation
- footer: secondary links

## DO / DONT
- do: apply `--grain-overlay` to `body`, `--photo-vignette` to raised surfaces, and orange Courier `data-stamp` labels on cards and section headers; validate light and dark contrast
- dont: use pure `#ffffff` (use `#fefefe`), cold dark UI in dark mode, inline SVGs, or unhosted `Century Gothic`/`Courier New` as primary web fonts
