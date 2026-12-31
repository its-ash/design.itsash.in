# THEME: Figma Vibrant Monochrome
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 design-tool editor aesthetic; strict black-and-white interface chrome with vibrant multi-color gradients reserved exclusively inside product-content visuals, negative-tracked variable typography, pill/circular geometry, dashed 2px selection focus rings.
- brand: Fictional collaborative design tool (e.g., "Kern"); specific English copy; zero lorem ipsum; strict BEM naming (`.btn`, `.btn--primary`, `.card__title`, `.input-group__error`, `.faq__trigger`, `.faq__panel`, `.nav__link`).

## TOKENS
- light: pure monochrome chrome ONLY (`#000000`, `#ffffff`, and alpha variants; `#fefefe` rule explicitly waived): `--primary:#000000`; `--secondary:#ffffff`; `--on-primary:#ffffff`; `--bg-primary:#ffffff`; `--bg-secondary:rgba(0,0,0,0.03)`; `--text-primary:#000000`; `--text-secondary:rgba(0,0,0,0.62)`; `--glass-dark:rgba(0,0,0,0.08)`; `--glass-light:rgba(255,255,255,0.16)`; `--border-default:rgba(0,0,0,0.08)`; validation-only feedback (always paired with icon): `--text-success:#0ACF83`, `--text-error:#E5484D`, `--border-success:#0ACF83`, `--border-error:#E5484D`; content-only accents: `--accent-green:#0ACF83`, `--accent-yellow:#FFD60A`, `--accent-purple:#A259FF`, `--accent-pink:#FF2E88`, `--hero-gradient` (~115deg green -> yellow -> purple -> pink).
- dark: source marks dark mode "not recommended", yet ships as strict monochrome inversion under `@media (prefers-color-scheme: dark)` + `.dark` (light mode remains default): `--primary:#ffffff`; `--on-primary:#000000`; `--bg-primary:#000000`; `--bg-secondary:rgba(255,255,255,0.04)`; `--text-primary:#ffffff`; `--text-secondary:rgba(255,255,255,0.64)`; `--border-default:rgba(255,255,255,0.16)` (Light Glass hairline); deepened monochrome shadows; `--hero-gradient` and content accents unchanged.
- shape: `--radius-pill:50px` (standard buttons/inputs); `--radius-circle:50%` (icon buttons/avatars); `--radius-sm:8px`, `--radius-md:16px`, `--radius-lg:24px` (cards/panels); `--shadow-sm` soft monochrome, `--shadow-md` elevated monochrome; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; `:focus-visible` indicator = `2px dashed` outline, `offset 4px`.
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.25, 0, 0.4, 1)`; optional slow hero gradient hue-shift; scroll reveals gated behind `.js` class added by script; `prefers-reduced-motion` disables gradient shift, scroll reveals, and accordion transition.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"Inter"` (Google Fonts variable weight axis 100-900); `--font-mono:"JetBrains Mono"` (Google Fonts); global `font-feature-settings:'kern'`.
- scale: mapped weight stops: `320` lead/hero paragraph, `330` body, `340` card body, `400` display headline (`86px`, `clamp()` >=40px mobile, line-height `1.0`), `450` buttons/nav/subheads, `480` card/pricing titles, `540` wordmark/prices/emphasis; negative sans tracking: `-1.72px` display, `-1.1px` h2, `-0.5px` h3, `-0.1px` body; mono labels uppercase with `+0.08em` tracking (eyebrows, `01`/`02`/`03`, column labels, chips).
- icons: Google Material Symbols Outlined; social links use `alternate_email`, `rss_feed`, `code`, `public` (no brand icons); zero inline SVGs, zero external images (CSS geometry for canvas/mock/avatars).

## COMPONENT OVERRIDES
- btn: `--radius-pill` (~48px tall), weight 450, tracking `-0.1px`; `.btn--primary` (`--primary`/`--on-primary`), `.btn--secondary` (`--secondary` + 1px `--border-default`), `.btn--icon` (`--radius-circle`, 44-48px), `.btn--danger` if needed; `:focus-visible` dashed 2px outline offset 4px.
- card: `--bg-secondary` or white surface, 1px `--border-default`, `--radius-lg`, `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md`, focus-within border `--text-primary`; `.card--feature`, `.card--testimonial`, `.card--pricing`, `.card--pricing--featured` (inverted monochrome: `--primary` bg, `--bg-primary` text).
- other: custom CSS in `@layer tokens, base, components, utilities`; `.input-group` (mono uppercase label + pill input); FAQ `<button>` + `grid-template-rows: 0fr -> 1fr`; zero modals or popups anywhere in this build.

## SECTIONS
- header: sticky, hairline `--border-default` bottom; wordmark (540, negative tracking), anchor links, circular theme toggle, black pill "Get started" CTA; <768px collapses to circular menu button + dropdown (`--z-dropdown`).
- hero: mono uppercase eyebrow, 86px (400 weight) display headline, weight-320 alpha-black subcopy, primary + secondary pill CTAs; product mock = monochrome editor chrome (toolbar, floating layer-list panel, dashed 2px selection frame, `--glass-light` panels) over vibrant `--hero-gradient` canvas + optional multiplayer cursor chips with gradient dots.
- features: 3 `.card--feature` cards; circular Material icon chip, mono label, title (480), body (340).
- how_it_works: 3 steps with mono numerals `01`/`02`/`03` connected by dashed hairline; flex row -> column on mobile.
- testimonials: 3 `.card--testimonial` quotes (340-450), monochrome circular initials avatar, name, mono role label.
- pricing: segmented Monthly/Annual pill toggle (`aria-pressed`, animated price swap, "Save 20%" chip); 3 tiers (Free/Pro/Team); middle `.card--pricing--featured` inverted monochrome + mono "Most popular" chip.
- faq: 5-6 real questions in CSS `grid-template-rows` accordion (no modals).
- cta: inverted monochrome section (`#000000` bg / `#ffffff` display text in light mode; inverted in dark); pill email `.input-group` + pill submit (~900ms loading -> check icon + toast `--z-toast`).
- footer: 4 link columns (Product, Resources, Company, Legal) with mono uppercase labels; circular Material social icons (`alternate_email`, `rss_feed`, `code`, `public`); bottom wordmark + copyright.

## DO / DONT
- do: enforce strict `#000000`/`#ffffff`/alpha monochrome chrome discipline; keep pure `#ffffff` light bg; build mock UI and avatars via CSS geometry.
- dont: apply gradients or accent colors to headlines, buttons, borders, or chrome; use independent gray hues (alpha black/white only); add modals/popups or inline SVGs.
