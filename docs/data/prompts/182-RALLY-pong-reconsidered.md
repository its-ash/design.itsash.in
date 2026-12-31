# THEME: RALLY - pong, reconsidered
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary interactive/game aesthetic; playful, precise modern Pong reimagining; bold monochrome type, generous whitespace, soft neumorphic surfaces.
- brand: fictional brand "RALLY"; English copy only, real on-theme text (no lorem ipsum); Tailwind CSS (CDN/CLI) or `@layer`/`@apply` CSS mapping to variables; strict BEM (`.feature-card__title`, `.feature-card--featured`).

## TOKENS
- light: `--primary: #f4f1ea; --secondary: #a39d8f; --bg-primary: #fdfcf8; --bg-secondary: #f4f1ea; --text-primary: #191713; --text-secondary: #a39d8f`; define `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; pair light bg with `--text-primary` and dark surfaces with light text.
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; bg derived from `#191713`, light text `#fdfcf8`, muted `#a39d8f`; invert neumorphic shadow tones.
- shape: dual neumorphic box-shadows on `--bg-primary`/`--bg-secondary` (light top-left `#ffffff`-tinted, dark bottom-right `#191713`-tinted low opacity); `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; `aspect-ratio` for hero panel and 1:1 circular avatars; dashed `--secondary` Pong-court section dividers.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card lift `translateY(-2px)` + shadow shift; nav link underline-slide; btn active `scale(0.97)`; btn loading rotating Material `progress` icon without layout shift.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (`--font-display`, display/headings) + `Inter` (`--font-base`, body).
- scale: bold monochrome display hierarchy over generous whitespace; `aspect-ratio` media framing.
- icons: Google Material Symbols only (`progress` spinner, FAQ chevron, social icons); no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`; neumorphic raised surface; hover brightness/shadow shift; active `scale(0.97)`; loading swaps in rotating `progress` Material Symbol.
- card: neumorphic raised surface on `--bg-secondary`; hover `translateY(-2px)` + shadow elevation; `:focus-within` border highlight; `.skeleton` shimmer keyframe in CSS.
- other: `.input-group` newsletter signup (in footer or final CTA); native `<details>`/`<summary>` FAQ with rotating Material chevron on `[open]`; theme toggle `aria-label="Toggle dark mode"`.

## SECTIONS
- header: wordmark "RALLY", links (Features, How It Works, Pricing, FAQ) with underline-slide hover, theme toggle, CTA button.
- hero: H1 "Pong, reconsidered.", subcopy, dual CTAs ("Play Now" primary, "Watch Rally" secondary), pure-CSS neumorphic "paddle & ball" `aspect-ratio` decorative panel (divs with `border-radius` and shadows, no images).
- features: 3 neumorphic cards ("Instant Matchmaking", "Adaptive Difficulty", "Global Leaderboards") with Material icon, title, description.
- how_it_works: 3 numbered steps in flex row (stack on mobile); step number styled as neumorphic badge.
- testimonials: 3 quote cards with 1:1 circular `aspect-ratio` avatar placeholders, quote, name/handle.
- pricing: 3 tiers (Casual / Rally Pro / Champion); middle tier emphasized with `--secondary` ring + "Most Popular" badge; price, feature list, CTA.
- faq: native `<details>`/`<summary>` (CSS-only, no JS) with rotating Material chevron on `[open]`.
- cta: full-width dark band (`--text-primary` bg, light text) with headline + CTA button (+ optional newsletter `.input-group`).
- footer: logo, columns (Product, Company, Support), Material Symbols social links, copyright (+ optional newsletter `.input-group`).

## DO / DONT
- do: separate sections with dashed `--secondary` Pong-court divider lines; build hero paddle & ball purely in CSS; invert neumorphic shadow tones in dark mode.
- dont: use inline SVGs, local icon files, or external images for hero artwork; drop the `--secondary` highlight ring on the featured pricing tier.
