# THEME: Atlassian Design System (ADS)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2017-present flat-platform SaaS (Jira, Confluence, Trello marketing); friendly-professional productivity, generous whitespace, crisp 1px borders, compact radii, restrained `sm/md/lg` elevation, pill lozenges, 3px blue-to-green `--accent-bar` capping raised surfaces.
- brand: single consistent fictional B2B work-management SaaS product name; English copy, sentence-case headings, real copy (no real Atlassian trademarks); Tailwind CSS for layout/spacing/responsive utilities only (zero raw color utilities) + BEM components (`.nav`, `.btn`, `.card`, `.input`, `.input-group`, `.badge`, `.footer__link`) in `style.css`.

## TOKENS
- light: `--color-bg: #f7f8f9; --color-surface: #fefefe; --color-surface-strong: #f1f2f4; --color-surface-hover: #e9ebef; --color-surface-active: #dcdfe4; --color-border: #dcdfe4; --color-text: #172b4d; --color-text-muted: #44546f; --color-primary: #0052cc; --color-primary-hover: #0747a6; --color-on-primary: #ffffff; --color-accent: #36b37e; --color-danger: #de350b; --color-on-danger: #ffffff`; aliases `--primary: var(--color-primary); --secondary: var(--color-accent); --bg-primary: var(--color-bg); --bg-secondary: var(--color-surface); --text-primary: var(--color-text); --text-secondary: var(--color-text-muted); --border-default: var(--color-border); --text-success: #006644; --text-error: #ae2e24; --border-success: #36b37e; --border-error: #ae2e24; --badge-bg: #e3fcef; --badge-text: #006644; --focus-ring: 0 0 0 2px rgba(0,82,204,0.4); --accent-bar: linear-gradient(90deg, var(--color-primary), var(--color-accent))`. Never use `--color-accent` (`#36b37e`) as light-bg text; use `--text-success`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` on `:root:not(.light)`; `--color-bg: #091e42; --color-surface: #172b4d; --color-surface-strong: #253858; --color-surface-hover: #2c4166; --color-surface-active: #344563; --color-border: #44546f; --color-text: #f7f8f9; --color-text-muted: #b3bac5; --color-primary: #4c9aff; --color-primary-hover: #85b8ff; --color-on-primary: #091e42; --color-accent: #57d9a3; --color-danger: #ff7452; --color-on-danger: #091e42; --text-success: #79f2c0; --text-error: #ffbdad; --border-success: #57d9a3; --border-error: #ff8f73; --badge-bg: rgba(87,217,163,0.16); --badge-text: #79f2c0; --focus-ring: 0 0 0 2px rgba(76,154,255,0.6); --shadow-sm: 0 1px 2px rgba(0,0,0,0.45); --shadow-md: 0 4px 8px rgba(0,0,0,0.5), 0 0 1px rgba(0,0,0,0.6); --shadow-lg: 0 8px 16px rgba(0,0,0,0.55), 0 0 1px rgba(0,0,0,0.65)`.
- shape: `--radius-sm: 3px; --radius-md: 6px; --radius-lg: 10px; --radius-pill: 999px; --shadow-sm: 0 1px 2px rgba(9,30,66,0.13); --shadow-md: 0 4px 8px rgba(9,30,66,0.14), 0 0 1px rgba(9,30,66,0.28); --shadow-lg: 0 8px 16px rgba(9,30,66,0.16), 0 0 1px rgba(9,30,66,0.31); --space-1: 4px; --space-2: 8px; --space-3: 12px; --space-4: 16px; --space-6: 24px; --space-8: 32px; --space-12: 48px; --space-16: 64px; --space-24: 96px; --spacing-gap: var(--space-6); --z-dropdown: 1000; --z-modal: 2000; --z-toast: 3000`; max-width container ~1200px.
- motion: `--ease-standard: cubic-bezier(0.2, 0, 0, 1); --transition-fast: 120ms var(--ease-standard); --transition-normal: 240ms var(--ease-standard)`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`--font-sans: 'Inter', 'Segoe UI', system-ui, -apple-system, sans-serif`; `--font-display`/`--font-base` = `--font-sans`, replacing proprietary Charlie Sans); `--font-mono: 'Roboto Mono', 'SFMono-Regular', ui-monospace, monospace` (load if mono used).
- scale: `--text-xs: 0.75rem; --text-sm: 0.875rem; --text-base: 1rem; --text-lg: 1.125rem; --text-xl: 1.375rem; --text-2xl: 1.75rem; --text-3xl: 2.25rem; --text-4xl: 3rem; --text-5xl: 4rem`; `btn` `600 var(--text-sm)/1`.
- icons: Google Material Symbols (`material-symbols-outlined`, replacing native ADS icons): `dark_mode`, `light_mode`, `play_circle`, `star`, `check`, `check_circle`, `progress_activity`; no inline SVGs or local files.

## COMPONENT OVERRIDES
- btn: `.btn` (`--color-surface-strong`, `--radius-md`), `.btn--primary`, `.btn--danger`, `.btn--ghost`, `.btn--loading` (`progress_activity`), `.btn--success`, `.btn--error`; focus `box-shadow: var(--focus-ring)`; active `scale(0.97)`.
- card: `.card` (`--bg-secondary`, `--radius-lg`, `1px solid var(--border-default)`, `--shadow-md`, `position: relative; overflow: hidden`) capped with `::before` 3px `--accent-bar`; hover `translateY(-2px)` + `--shadow-md` -> `--shadow-lg`; `:focus-within` border `--color-primary`.
- other: `.nav` sticky with `::before` 3px `--accent-bar` (`--shadow-sm`); `.badge` pill lozenge (`--radius-pill`, `--badge-bg`/`--badge-text`); `.input` (`2px solid var(--border-default)`, focus `--color-primary` + `--focus-ring`); optional "Watch demo" modal (focus trap, `Esc`/overlay close, restore focus; FAQ must not use modal); `localStorage` key `ads-theme`.

## SECTIONS
- header: skip link before nav; sticky `.nav` with 3px `--accent-bar`, Material icon + wordmark, links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`"Switch to dark theme"`/`"Switch to light theme"`), `"Get started"` `.btn--primary`; `<768px` animated hamburger panel.
- hero: 2-col (copy + visual); `h1`, subcopy, `.btn--primary` `"Start free trial"` + `.btn` `"Watch demo"` (`play_circle`), trust line with initials avatar stack; right visual = pure-CSS kanban board mockup built from `.card`, `.badge`, avatar circles, progress bar using tokens only.
- features: `h2` + intro, 1->3 col `.card--feature` grid; Material Symbol in tinted square, `h3`, desc, optional "Learn more"; 1 card carries `.badge` ("New").
- how_it_works: 3 numbered steps (primary-colored pill numeral, `h3`, text) connected by line on desktop (hidden on mobile).
- testimonials: 3 `.card--testimonial` (initials avatar circle, blockquote, name, role, company, optional 5 `star` Material Symbols with `"Rated 5 out of 5"`).
- pricing: Monthly/Annual segmented toggle (`aria-pressed`, `"Save 20%"` `.badge`, `aria-live` price announcement); 3 `.card--pricing` tiers (middle has `"Most popular"` `.badge`, stronger border/elevation, `.btn--primary`; others `.btn`); per-seat caption + `check` icons.
- faq: 4-6 `<details>`/`<summary>` (or ARIA button + region), rotating chevron, animated open/close.
- cta: full-bleed `--color-surface-strong` band, headline + email `.input-group` + `.btn--primary` (loading -> `check_circle` in `aria-live`).
- footer: brand block (logo, tagline, social icon buttons), 3-4 columns (Product, Company, Resources, Legal), bottom bar with copyright + Terms/Privacy links (hover/focus underline).

## DO / DONT
- do: cap every raised surface (`.nav`, `.card`, featured pricing) with 3px `--accent-bar`; preserve exact token names and canonical aliases; validate AA contrast in both light and dark; use `scroll-margin-top` on anchored sections.
- dont: use any gradients outside `--accent-bar`; use glassmorphism, neumorphism, or dramatic shadows; use `--color-accent` (`#36b37e`) as text on light surfaces; hardcode hexes in utilities or outside `:root`/`.dark`; use proprietary Charlie Sans or real Atlassian trademarks.
