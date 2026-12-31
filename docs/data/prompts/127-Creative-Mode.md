# THEME: Creative Mode
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Design-studio, multi-accent, expressive, confident; 2020s Modern; category Playful & Youth; energetic, punchy second-person English copy (never childish).
- brand: Wordmark "CREATIVE MODE"; realistic English copy, fictional testimonial names/quotes; zero external images (avatars are CSS initials circles).

## TOKENS
- light: "Cream Paper" (default); `--bg-primary: #EFE9D9` (cream paper, never pure white; `#fefefe` only for elevated near-white surfaces); `--bg-secondary: #E4DCC4`; `--text-primary: #0F0F0F` (ink); `--text-secondary: #4E4A3D` (muted warm ink, AA); `--primary` / `--green: #1F8A4C` (accents, icons, large display text only); `--primary-action: #166B3A` (button bg + cream text, AA >= 4.5:1); `--secondary` / `--pink: #F06CA8`; `--orange: #E85A1F` (shapes, badges, borders, large display text only); `--yellow: #F5C518` (highlighter bg, badges, stars, always ink text); raw refs `--ink: #0F0F0F`, `--cream: #EFE9D9`, `--cream-2: #E4DCC4`; `--text-success` / `--border-success: #166B3A`; `--text-error` / `--border-error: #B23B0B` (distinct from `--orange`); `--border-default: #0F0F0F` (2px ink outlines); `--border-soft: #CFC5A9`.
- dark: "Ink Paper" (mandatory, overrides source "Dark Mode: None"; `prefers-color-scheme: dark` + `.dark` on `<html>`, `localStorage` key `'theme'`); `--bg-primary: #0F0F0F`; `--bg-secondary: #1C1B16`; `--text-primary: #EFE9D9`; `--text-secondary: #BFB69C`; `--green: #3FAE6C`; `--pink: #F78FC0`; `--orange: #FF7A3D`; `--yellow: #FFD24D`; `--primary-action: #3FAE6C` (ink text); `--text-error: #FF8A70`; `--border-default: #EFE9D9`; `--border-soft: #3A382F`.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--radius-pill: 999px`; 2px `--border-default` outlines; `--shadow-sm`, `--shadow-md` (subtle lift intensifying on hover, or consistent studio signature `5px 5px 0 var(--ink)` without mixing soft/hard shadows on the same element); `--spacing-gap: 1.5rem`; `--z-header: 900`, `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`.
- motion: `--transition-fast: 200ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional gentle float on hero CSS shapes (reduced-motion safe).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-display: 'Archivo Black'` (hero H1, section H2s, card/pricing titles, big CTA statements; ultra-heavy, tight leading); `--font-base: 'Space Grotesk'` (400/500/700; body, nav, buttons); `--font-mono: 'JetBrains Mono'` (400/700; prices, step numerals, eyebrow badges, stats, footer meta).
- scale: fluid `clamp()` sizing; hero H1 `clamp(2.5rem, 8vw, 5.5rem)` in Archivo Black.
- icons: Google Material Symbols (Rounded) only; glyphs: sun/moon toggle, `menu`, yellow `star`, green check icons, rotating FAQ chevron, social icons.

## COMPONENT OVERRIDES
- btn: Space Grotesk 500, `--radius-pill`, 2px ink border; `.btn--primary` (`--primary-action` bg + cream text), `.btn--ghost` (transparent, ink border/text, hover fills ink + cream text), `.btn--pink`, `.btn--orange`, `.btn--yellow` (always ink text), `.btn--danger`, `.btn--loading`, `.btn--success`, `.btn--error`.
- card: `--bg-secondary` (or `#fefefe` elevated), 2px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` or hard offset; `.card--skeleton`, `.card--empty`; accent modifiers `.card--green`, `.card--pink`, `.card--orange`, `.card--yellow`.
- other: Custom `style.css` + BEM (`.hero__title`, `.card--pink`, `.btn--primary`, `.nav__link`); Tailwind CDN allowed for layout utilities only (no hex values). No modal required. Footer newsletter uses `.input-group` ("You're on the list!" on success).

## SECTIONS
- header: Sticky (`--z-header`), cream bg, 2px ink bottom border; Archivo Black "CREATIVE MODE" wordmark + yellow accent dot/splash; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); sun/moon toggle; small `.btn--primary` "Start free"; mobile `menu` button (`--z-dropdown` panel).
- hero: JetBrains Mono eyebrow badge + accent dot; Archivo Black H1 (`clamp(2.5rem, 8vw, 5.5rem)`) with 2-3 highlighter-accented words (one accent each, yellow carries ink text); Space Grotesk subheadline; primary CTA + `.btn--ghost` to `#how-it-works`; multi-accent CSS shapes (rotated squares, star glyphs, blobs) + optional float; optional JetBrains Mono stats strip.
- features: Mono eyebrow + Archivo Black H2 + short sub; 3 `.card` items rotating green/pink/orange accents, each with accent-tinted Material icon badge, Archivo Black title, Space Grotesk copy, "Learn more" link.
- how_it_works: 3 steps with giant JetBrains Mono numerals `01` / `02` / `03` in accent colors; Archivo Black titles; Space Grotesk copy; CSS-only dashed ink connector (horizontal desktop, vertical mobile); optional small Material icon per step.
- testimonials: 3 quote cards with yellow `star` row, Space Grotesk quote, initials-circle avatar (accent bg + paired text), Space Grotesk 700 name + JetBrains Mono role; hover lift.
- pricing: 3 tiers with playful names (e.g. "Spark" / "Remix" / "Studio"), JetBrains Mono prices, green check lists, per-tier CTAs; middle featured tier has pink accent border, yellow "MOST POPULAR" Archivo Black badge (ink text), elevated shadow, `.btn--primary` (others `.btn--ghost`); mono footnote (e.g. "Cancel anytime. No weird contracts.").
- faq: 5-6 playful Q&As; `button[aria-expanded]` + labelled region or native `details`/`summary`; rotating chevron; smooth CSS height animation; one accent color per item marker.
- cta: Full-width ink block (ink bg + cream text) with multi-accent CSS splashes; Archivo Black statement; 1-line Space Grotesk sub; large `.btn--yellow` (ink text) or `.btn--primary`.
- footer: Ink bg in both themes (verify dark-mode contrast/borders); brand blurb; Product, Company, Resources link groups (real labels, section anchors, `href="#"` only for Privacy/Terms); newsletter `.input-group`; Material Symbols social links; copyright year + mono tagline + back-to-top link.

## DO / DONT
- do: Enforce theme contrast pairing (light bg + ink text, dark bg + cream text); rotate green/pink/orange/yellow across accents; set `scroll-margin-top` for sticky header.
- dont: Never use `#ffffff` for `--bg-primary`; never use yellow or pink as small-text color on cream; never mix soft and hard offset shadows on the same element; no inline SVGs, local icons, external images, carousels, chatbots, or modals.
