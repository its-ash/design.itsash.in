# THEME: Coinbase Trust Blue
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 institutional crypto fintech; clean, type-led hierarchy, generous whitespace, binary light/dark alternating sections, singular Coinbase Blue (`#0052ff`) accent, zero gradients.
- brand: Fictional lowercase institutional crypto wordmark (e.g., `vaultline`); NEVER present as real Coinbase or copy Coinbase marketing copy; concise institutional English copy (no lorem ipsum).

## TOKENS
- light: `--primary: #0052ff` (Coinbase Blue, FILLS only: buttons, badges, CTA panel); `--secondary: #578bfa` (Hover Blue, hover fills + blue text/icons on dark surfaces); `--link-blue: #0667d0` (blue text/icons on light surfaces); `--bg-primary: #ffffff` (explicit exception for light `--bg-primary` only); `--bg-secondary: #eef0f3` (Cool Gray); `--bg-inverse: #0a0b0d` (dark sections); `--card-inverse: #282b31`; `--text-primary: #0a0b0d`; `--text-secondary: #5b616e`; `--text-inverse: #fefefe`; `--text-success: #15803d`; `--text-error: #dc2626`; `--border-default: rgba(91, 97, 110, 0.2)`; `--border-success: #15803d`; `--border-error: #dc2626`; `--focus-ring: #0a0b0d` (dark sections scope locally to `#fefefe`)
- dark: `.dark` + `@media (prefers-color-scheme: dark)`: `--link-blue: #578bfa`; `--bg-primary: #0a0b0d`; `--bg-secondary: #282b31`; `--bg-inverse: #15181e`; `--card-inverse: #282b31`; `--text-primary: #fefefe`; `--text-secondary: #9aa1ad`; `--text-inverse: #fefefe`; `--text-success: #4ade80`; `--text-error: #f87171`; `--border-success: #4ade80`; `--border-error: #f87171`; `--border-default: rgba(238, 240, 243, 0.2)`; `--focus-ring: #fefefe`; `--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.45)`; `--shadow-md: 0 8px 24px rgba(0, 0, 0, 0.55)`
- shape: `--radius-sm: 8px`; `--radius-md: 12px` (cards); `--radius-lg: 24px` (large panels); `--radius-pill: 56px` (signature buttons); `--shadow-sm: 0 1px 2px rgba(10, 11, 13, 0.08)`; `--shadow-md: 0 8px 24px rgba(10, 11, 13, 0.12)`
- motion: `--spacing-gap: 1.5rem`; `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`

## TYPOGRAPHY & ICONS
- fonts: 4-role system keeping CSS vars structurally distinct: `--font-display: 'Inter Tight', 'Inter', system-ui, sans-serif`; `--font-ui: 'Inter', system-ui, sans-serif`; `--font-base: 'Inter', system-ui, sans-serif` (Google Fonts substitutes for proprietary CoinbaseDisplay/Sans/Text; `system-ui` fallback only)
- scale: Hero h1 `clamp(2.75rem, 7vw, 5rem)` (80px cap), weight `400`, lh `1.00`; section h2 `clamp(2rem, 4vw, 2.75rem)`, lh `1.1`; UI role (`--font-ui`) weight `600`; body `18px`, weight `400`, lh `1.56`; signature `text-transform: lowercase` via CSS only on buttons, section eyebrows, badges, and wordmark (NEVER headlines or body)
- icons: Google `Material Symbols Rounded` (24px default; replaces Coinbase Icons): `shield`, `verified_user`, `bolt`, `star` (`FILL 1`), `check`, `expand_more`, `menu`, `dark_mode`, `light_mode`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `--radius-pill: 56px`, min-height 48px, `padding-inline: 1.5rem`, `--font-ui` 600, lowercase, `var(--transition-fast) var(--ease-standard)`; `.btn--primary` (`--primary` `#0052ff` bg, `#fefefe` text) -> hover bg `--secondary` (`#578bfa`) AND text `#0a0b0d` (white fails contrast on `#578bfa`) + `--shadow-md`; `.btn--secondary`/ghost transparent + 1px `--border-default`; focus `outline: 2px solid var(--focus-ring); outline-offset: 2px`; `.btn--danger` error-red fill/border
- card: `--radius-md: 12px`, `--bg-secondary` (light sections) or `--card-inverse` (`#282b31`, dark sections), 1px `--border-default`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `focus-within` border shifts to section blue accent
- other: strict BEM + `.is-*` states; light-mode alternating surface rhythm (Hero light -> Features dark -> How It Works light `--bg-secondary` -> Testimonials dark -> Pricing light -> FAQ dark -> Final CTA light with `--primary` panel -> Footer dark)

## SECTIONS
- header: sticky (`--bg-primary`, 1px `--border-default` bottom, `--z-dropdown: 100`), lowercase wordmark, nav links (`--font-ui` 600), theme toggle (`aria-pressed`), "get started" pill; mobile collapses links behind `menu` button
- hero: light (`--bg-primary`); centered column, lowercase eyebrow, Display h1, `18px/1.56` `--text-secondary` subcopy (~36rem max), `.btn--primary` "get started" + `.btn--secondary` "explore the platform", 3-item lowercase trust strip (Material Symbol + text: e.g., "regulated", "insured custody", "24/7 support")
- features: dark (`--bg-inverse`); 3 `.card`s on `--card-inverse` (cold-storage custody, regulated & licensed, real-time settlement); `--secondary` (`#578bfa`) icon (`shield`, `verified_user`, `bolt`), UI 600 title, description, `--secondary` "learn more" link
- how_it_works: light (`--bg-secondary`); 3 steps (create account -> verify identity -> fund & invest), pill `01`/`02`/`03` badges (`--primary` fill, white text), optional CSS-only connector hidden on mobile
- testimonials: dark (`--bg-inverse`); 3 `--card-inverse` cards, 5 filled `star` icons (`aria-label="Rated 5 out of 5"`), quote, CSS circle avatar (`--primary` fill, white initials) + fictional name/role
- pricing: light (`--bg-primary`); 3 cards on `--bg-secondary` (`$0` / `$29` / `custom`, optional `role="switch"` billing toggle); middle `.card--featured` (`2px` `--primary` border, `--shadow-md`, lowercase "most popular" pill, `.btn--primary`); outer `.btn--secondary` ("contact sales" for custom); `check` lists
- faq: dark (`--bg-inverse`); 6 Q&As (security/cold storage, insurance, fees, regulation, withdrawals, support); `h3 > button` + `role="region"`, `grid-template-rows: 0fr -> 1fr`, rotating `expand_more`
- cta: light outer section with full-width `--primary` (`#0052ff`) `--radius-lg` (`24px`) panel; Display h2 in `#fefefe`; `.input-group` email (`#fefefe` bg, `#0a0b0d` text) + white-filled `.btn` with `--primary` text "get started"; valid submit -> `.is-loading` -> `.is-success` "you're in" + `--text-success` live-region message
- footer: dark (`--bg-inverse`); lowercase wordmark + tagline, 3-4 link columns (product, company, support, legal in `--secondary`), bottom copyright + lowercase legal links

## DO / DONT
- do: restrict `--primary` (`#0052ff`) to FILLS only; use `--link-blue` (`#0667d0`) for blue text/icons on light and `--secondary` (`#578bfa`) on dark; flip `.btn--primary` hover text to `#0a0b0d` on `#578bfa`; keep `#ffffff` exclusively on light `--bg-primary`
- dont: never use gradients or secondary accent hues; never present as real Coinbase or reuse Coinbase copy; never lowercase headlines or body text; never keep white text on `#578bfa` hover buttons
