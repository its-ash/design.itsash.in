# THEME: Primer
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: GitHub design language; developer-tool clarity, dense yet calm, content-first, code-friendly, flat-platform, robust light/dark theming; signature 1px hairline border + 6px radius repeated across nav, cards, buttons, inputs
- brand: fictional developer-tool product (e.g., code review / CI platform) in English; no emoji in UI copy; self-contained (CSS initials-circle avatars, styled code windows, zero external images)

## TOKENS
- light: default `:root`; `--primary`/`--color-primary: #1f883d`; `--secondary`/`--color-accent: #0969da`; `--bg-primary`/`--color-bg`/`--color-surface-strong: #f6f8fa`; `--bg-secondary`/`--color-surface: #ffffff` (explicit card/surface exception); `--text-primary`/`--color-text: #1f2328`; `--text-secondary`/`--color-text-muted: #59636e`; `--text-success: #1a7f37`; `--text-error`/`--border-error`/`--color-danger: #cf222e`; `--border-default`/`--color-border: #d0d7de`; `--border-success: #1f883d`; `--code-diff-add: #d1f4dc`; `--focus-ring: 0 0 0 3px rgba(9,105,218,0.3)`; `--shadow-sm: 0 1px 0 rgba(31,35,40,0.04)`; `--shadow-md: 0 3px 6px rgba(140,149,159,0.15)`; `--shadow-lg: 0 8px 24px rgba(140,149,159,0.2)`
- dark: `.dark` (wins on toggle) & `@media (prefers-color-scheme: dark)`; `--color-bg`/`--bg-primary: #0d1117`; `--color-surface`/`--bg-secondary: #161b22`; `--color-surface-strong: #21262d`; `--color-border`/`--border-default: #30363d`; `--color-text`/`--text-primary: #e6edf3`; `--color-text-muted`/`--text-secondary: #7d8590`; `--color-primary`/`--primary: #238636`; `--color-accent`/`--secondary: #388bfd`; `--color-danger`/`--text-error`/`--border-error: #f85149`; `--text-success: #3fb950`; `--border-success: #2ea043`; `--code-diff-add: rgba(46,160,67,0.15)`; `--focus-ring: 0 0 0 3px rgba(56,139,253,0.4)`; `--btn-bg: #21262d`; `--btn-hover-bg: #30363d`; `--btn-active-bg: #3d444d`; `--btn-primary-hover-bg: #2ea043`; black-based shadows `rgba(1,4,9,...)`; badge text `#3fb950`
- shape: `--radius-sm: 6px`; `--radius-md: 6px`; `--radius-lg: 12px`; `--radius-pill: 999px`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 20px`, `--space-8: 28px`, `--space-12: 40px`, `--space-16: 56px`, `--space-24: 80px`; `--spacing-gap`; `--header-height`; `--z-header: 900`, `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--transition-fast: 120ms`; `--transition-normal: 200ms`; `scroll-margin-top: var(--header-height)` on sections

## TYPOGRAPHY & ICONS
- fonts: overrides Google Fonts rule; `--font-sans: -apple-system, 'Segoe UI', 'Noto Sans', 'Helvetica Neue', sans-serif` (optional Mona Sans CDN); `--font-display: -apple-system, 'Segoe UI', sans-serif`; `--font-base: var(--font-sans)`; `--font-mono: ui-monospace, 'SFMono-Regular', 'Consolas', monospace`
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.8125rem`, `--text-base: 0.875rem`, `--text-lg: 1rem`, `--text-xl: 1.25rem`, `--text-2xl: 1.5rem`, `--text-3xl: 2rem`, `--text-4xl: 2.5rem`, `--text-5xl: 3.25rem`
- icons: overrides Material Symbols rule; Octicons as inline `<svg>` (`fill="currentColor"`, `aria-hidden="true"`, `focusable="false"`, default 16px): `mark-github`, sun/moon, three-bars, sync, check, error, chevron-down

## COMPONENT OVERRIDES
- btn: weight 500 at `--text-base`, padding `--space-2 --space-4`, `--radius-md`, 1px hairline border, `--shadow-sm`; tokenized `--btn-bg`, `--btn-hover-bg`, `--btn-active-bg`, `--btn-hover-border`, `--btn-primary-hover-bg`; `.btn--primary` green (`#1f883d`/`#238636`) white text; `.btn--danger` defined; `.is-loading` (`aria-busy="true"`) CSS border spinner or rotating sync-octicon; `.is-success`/`.is-error`
- card: `.card` `--color-surface`, 1px hairline border, `--radius-lg`, `--shadow-sm`, `--space-6` padding; `:focus-within` shifts border to `--color-accent`; `.card--skeleton` & `.card--empty` defined; card grid exception uses `align-items: stretch`
- other: pure hand-written CSS in `style.css` (no Tailwind/Bootstrap/preprocessors); BEM sections `.hero`, `.features`, `.steps`, `.testimonials`, `.pricing`, `.faq`, `.cta-final`, `.footer`; `.input` in `--font-mono` with `--focus-ring`; `<meta name="color-scheme" content="light dark">`; dynamic `<meta name="theme-color">`; `localStorage` key `"theme"`

## SECTIONS
- header: sticky (`--z-header`), surface bg, hairline bottom border; `mark-github` octicon + product name, anchor links (Features, How It Works, Pricing, FAQ), icon-only theme toggle, "Sign up" `.btn--primary`; mobile three-bars drawer (`--z-dropdown`)
- hero: `.badge` eyebrow, single `<h1>`, supporting copy, `.btn--primary` ("Get started") + `.btn` ("View documentation"), muted trust line beneath, and code-window card (`--font-mono`, token colors, one `--code-diff-add` highlighted diff line)
- features: 3 `.card`s; octicon in tinted square, `<h3>`, description, "Learn more" link
- how_it_works: 3 numbered steps (numbered circles + hairline connector line), `<h3>` + text; vertical on mobile
- testimonials: 3 cards with CSS initials-circle avatars, quote, name, muted role; `.card--skeleton` & `.card--empty` styles included
- pricing: 3 tier cards; middle tier elevated (primary/accent border + "Popular" `.badge`); tier name, price, check-octicon feature list, CTA; Monthly/Annual toggle updating prices + `aria-live="polite"`
- faq: 5-6 Q&As via `<details>`/`<summary>` (or button accordion) with rotating chevron-down octicon; NO modals anywhere
- cta: full-width `--color-surface-strong` band, `<h2>`, copy, email `.input-group` (mono `.input`, ~1s simulated loading, inline `aria-live` confirmation)
- footer: 4 link columns (Product, Resources, Company, Legal), social octicons with `aria-label`, copyright, muted text

## DO / DONT
- do: repeat 1px hairline border + 6px radius across nav, cards, buttons, inputs; tokenize all button/state colors; validate >= 4.5:1 contrast in both modes; update `<meta name="theme-color">` on toggle
- dont: use `#ffffff` for page-level bg (only `--color-surface`); include any modals; use emoji in UI copy; use Google Fonts, Material Symbols, non-Octicon inline SVGs, or CSS frameworks
