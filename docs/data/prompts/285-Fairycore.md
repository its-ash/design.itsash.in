# THEME: Fairycore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Ethereal pastels, wings, flowers, glow, enchanted-forest whimsy, sparkle and soft light, dreamy, magical, delicate (2020-present niche aesthetic; Fantasy & Sci-Fi category); two signature moves: scattered sparkle-dot field (`--sparkle-field`) and soft golden glow halo (`--shadow-glow`) repeated across nav, cards, and buttons so surfaces read as "lit from within".
- brand: Original whimsical Fairycore English copy (e.g., fairy-garden subscription kit); build atmosphere purely with CSS gradients, sparkle fields, and glow halos.

## TOKENS
- light: `--primary: #c9679a` (luminous rose); `--secondary: #8fb98a` (soft moss); `--accent: #8fb98a`; `--bg-primary: #fdf3f8` (pastel blush, never `#ffffff`); `--bg-secondary: #fffdfb` (near-white warm surface; `#fefefe` only if extra near-white needed); `--color-surface-strong: #fbeaf3`; `--color-bg-gradient-a: #f6e3f5`; `--color-bg-gradient-b: #e3f0e6`; `--color-glow: #fff3c4`; `--text-primary: #4a2b45` (deep plum); `--text-secondary: #7a5573` (muted mauve); `--on-primary: #fff7fb`; `--text-success: #2f6134`; `--text-error: #b23a48`; `--border-default: #e7bfd9`; `--border-error: #e3a2ae`; `--border-success: #a8c9a0`; `--shadow-sm: 0 2px 8px rgba(201,103,154,0.16)`; `--shadow-md: 0 8px 24px rgba(201,103,154,0.20)`; `--shadow-lg: 0 16px 40px rgba(201,103,154,0.24)`; `--shadow-glow: 0 0 24px rgba(255,243,196,0.55)`; `--bg-image: radial-gradient(60% 50% at 15% 0%, var(--color-bg-gradient-b) 0%, transparent 60%), radial-gradient(70% 60% at 100% 20%, var(--color-bg-gradient-a) 0%, transparent 65%), var(--bg-primary)`; `--sparkle-field: radial-gradient(circle, rgba(255,255,255,0.9) 0 1px, transparent 1.5px) 0 0/26px 26px, radial-gradient(circle, rgba(255,243,196,0.8) 0 1px, transparent 1.5px) 13px 13px/26px 26px`.
- dark: Mandatory via `:root:not(.light)` + `@media (prefers-color-scheme: dark)` and `.dark` (`color-scheme` per theme): `--bg-primary: #211726` (deep enchanted plum); `--bg-secondary: #2b1f31`; `--color-surface-strong: #3a2a44`; `--text-primary: #f6e9f3` (moonlit lace); `--text-secondary: #c9aec6`; `--primary: #e79bc6`; `--on-primary: #331229`; `--secondary: #a4c9a0`; `--accent: #a4c9a0`; `--border-default: #4d3756`; `--border-error: #8a4a56`; `--border-success: #4a6b48`; `--text-success: #a8d8a4`; `--text-error: #f0a3ae`; `--color-bg-gradient-a: #3a2440`; `--color-bg-gradient-b: #22352a`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.35)`; `--shadow-md: 0 8px 24px rgba(0,0,0,0.45)`; `--shadow-lg: 0 16px 40px rgba(0,0,0,0.55)`; `--shadow-glow: 0 0 24px rgba(255,243,196,0.30)`; `--sparkle-field: radial-gradient(circle, rgba(255,255,255,0.35) 0 1px, transparent 1.5px) 0 0/26px 26px, radial-gradient(circle, rgba(255,243,196,0.45) 0 1px, transparent 1.5px) 13px 13px/26px 26px`.
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--radius-pill: 999px`; `--spacing-gap: 16px` (plus `--space-1`..`--space-24`); `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `--ease-entrance: cubic-bezier(0, 0, 0, 1)`; optional drifting sparkle/petal keyframes (`aria-hidden`, paused under `prefers-reduced-motion: reduce`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `--font-base: 'Quicksand', 'Nunito', system-ui, sans-serif` (400-700); `--font-display: 'Cormorant Garamond', 'Parisienne', Georgia, serif` (500-700 + italic); optional `Parisienne` for one decorative flourish (single accented word in hero) only.
- scale: Retain `--text-xs`..`--text-5xl` scale; fluid `clamp()` encouraged.
- icons: Google Material Symbols Rounded (`material-symbols-rounded`): `auto_awesome`, `local_florist`, `flutter_dash`, `dark_mode`/`light_mode`, `star`, `check`, `close`.

## COMPONENT OVERRIDES
- btn: `font: 600 var(--text-base)/1 var(--font-base)`, `padding: var(--space-3) var(--space-6)`, `--radius-pill`, `1px solid var(--border-default)`, `--shadow-sm`, min-height 44px; hover `translateY(-1px)` + `--shadow-md, --shadow-glow`; focus-visible `outline: 2px solid var(--primary); outline-offset: 2px`; active `scale(0.97)`; `.btn--primary` (`--primary` bg, `--on-primary` text), `.btn--ghost`, `.btn--danger`, `.btn--success`, `.btn--error`.
- card: `--bg-secondary` + `background-image: var(--sparkle-field)`, `1px solid var(--border-default)`, `--radius-lg`, `box-shadow: var(--shadow-md), var(--shadow-glow)`, `padding: var(--space-6)`; hover `translateY(-2px)` + `--shadow-lg` + glow; `:focus-within` highlights `--primary` border.
- other: Tailwind CSS with `@layer`/`@apply` custom component classes (`.nav`, `.btn`, `.card`, `.input`, `.badge`, `.input-group`); BEM naming (`block__element--modifier`); `.input` on `--color-surface-strong`, `--radius-md`, focus `border-color: var(--primary)` + `box-shadow: 0 0 0 3px rgba(201,103,154,0.22), var(--shadow-glow)`; define both `--color-*` aliases and canonical names (`--color-bg`=`--bg-primary`, etc.).

## SECTIONS
- header: Sticky `.nav` pill bar: display wordmark, anchor links, `dark_mode`/`light_mode` toggle (`aria-pressed`, `aria-label`), primary CTA; mobile hamburger (`aria-expanded`, `aria-controls`) or graceful wrap.
- hero: Eyebrow `.badge`, Cormorant Garamond headline (optional single `Parisienne` flourish word), subcopy, `.btn--primary` + `.btn`, decorative glow/sparkle backdrop, Material icons (`auto_awesome`, `local_florist`, `flutter_dash`).
- features: 3 `.card`s in flex row (column mobile), Material icon inside glow-halo circle, title, 1-2 sentences.
- how_it_works: 3 numbered steps (flex row -> column mobile) connected by decorative dotted/sparkle line, step numbers in pill badges.
- testimonials: 3 `.card`s with quote, `star` icons + accessible text ("Rated 5 out of 5"), styled initial-circle avatars (no external images), name, role.
- pricing: 3 tier cards; middle tier featured (elevated scale + glow + "Most Enchanted" badge + `.btn--primary`), `check` icon feature lists.
- faq: 5-6 items using disclosure buttons (`aria-expanded`/`aria-controls`), rotating chevron, smooth CSS height transition (`grid-template-rows: 0fr -> 1fr`).
- cta: Full-width panel with `--shadow-glow` + `--sparkle-field`, headline, email `.input-group` implementing full submit -> loading -> success/error flow.
- footer: Columns (Product, Company, Support), Material icon social links, copyright, mini wordmark.

## DO / DONT
- do: Repeat `--sparkle-field` and `--shadow-glow` across nav, cards, and buttons; enforce >= 4.5:1 contrast in both light and dark modes; pair `star` icons with accessible rating text.
- dont: Never depend on external imagery, use pure `#ffffff`, mix naming conventions outside BEM, or animate decorative sparkle/petal drift under `prefers-reduced-motion: reduce`.
