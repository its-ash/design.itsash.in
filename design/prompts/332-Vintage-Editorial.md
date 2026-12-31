# THEME: Vintage Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial (2024-2026 Editorial Revival); witty, confident, personality-driven luxury magazine that cracks a joke without being clownish.
- brand: Original English editorial copy only, no lorem ipsum; invent fitting brand name (e.g., "Kerning & Co."); tone samples (write original copy, do not reuse verbatim): eyebrow "The Editorial Revival, est. 2024", H1 "Typography this good should be illegal.", microcopy "No credit card. No nonsense."

## TOKENS
- light: Default theme; `--bg-primary: #f5f3ee` (cream, never pure white; `#fefefe` only if unavoidable); `--bg-secondary: #faf8f4`; `--bg-accent: #e8d4c0` (warm accent); `--primary: #1a1a1a` (ink); `--secondary: #c4a882` (soft brown); `--text-primary: #1a1a1a`; `--text-secondary: #555555`; `--border-default: #1a1a1a`; `--text-success`/`--border-success` & `--text-error`/`--border-error`: muted era-appropriate deep green / brick red passing WCAG AA; `::selection` styled with warm accent.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; warm ink palette e.g. `--bg-primary: #17130f`; `--bg-secondary: #201b15`; `--text-primary: #f5f3ee`; `--text-secondary: #b3aca0`; `--border-default: #f5f3ee`; `#c4a882` & `#e8d4c0` repurposed as readable accents; verify AA contrast.
- shape: `--radius-sm: 0`, `--radius-md: 2px`, `--radius-lg: 6px` (sharp editorial corners; only geometric dots/circles are round); bold 2-3px ink borders (`--border-default`); `--shadow-sm`/`--shadow-md` soft warm-tinted (`rgba(26,26,26,0.08)`); `--shadow-hard: 6px 6px 0 var(--primary)`; `--spacing-gap: 1.5rem`; section padding `clamp(4rem, 10vw, 7rem)`; max content width ~1200px; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; optional slow float on hero geometric composition (disabled with shimmer/spinner/smooth-scroll under `prefers-reduced-motion: reduce`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Fraunces', serif` (700, 900, italic 700) for all display/headings; `--font-base: 'Work Sans', sans-serif` (400, 500) for body/UI.
- scale: Hero H1 Fraunces 900 `clamp(2.75rem, 6vw, 4.75rem)`; section H2 `clamp(2rem, 4vw, 3rem)`; tight display line-height `1.05-1.15`; body `1rem-1.125rem`, line-height `1.6`.
- icons: Google Material Symbols (Outlined) via Google Fonts CDN for functional icons only (chevrons, checks, arrows, menu, social, `dark_mode`/`light_mode`); no inline SVGs, illustrations, photos, or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn`, `.cta-bordered` (`border: 3px solid var(--border-default); padding: 16px 32px; font-weight: 700;`, sharp corners); hover `translate(-2px, -2px)` + `var(--shadow-hard)` or fill swap (300ms); active `scale(0.97)`; `.btn-primary` (ink fill, cream text), `.btn-secondary` (outlined), `.btn-ghost`.
- card: `.card` with `--bg-secondary` surface, 2px `--border-default` border, `--radius-md`, `--shadow-sm`, generous padding; hover `translateY(-2px)` and/or shadow shift.
- other: Hand-authored custom CSS in `style.css` (no CSS framework); CSS-only abstract geometric classes bound to tokens: `.geo-circle` (`120px x 120px; border: 2px solid var(--border-default); border-radius: 50%`), `.geo-line` (`80px x 2px; background: var(--primary)`), `.geo-dot` (`8px x 8px; background: var(--primary); border-radius: 50%`).

## SECTIONS
- header: Sticky flex row with 2px ink bottom border; Fraunces 900 wordmark, anchor links (Features, How It Works, Pricing, FAQ), theme toggle, compact `.cta-bordered`; mobile Material hamburger toggles dropdown at `--z-dropdown`.
- hero: 2-part flex layout (copy + geometric composition, stacks on mobile); eyebrow flanked by `.geo-line` + `.geo-dot`, Fraunces 900 H1, witty subcopy, primary `.cta-bordered` + secondary ghost/underline link with Material arrow; geometric art: layered `.geo-circle` (1 large + 1 offset small), `.geo-line`, `.geo-dot` cluster (`aria-hidden="true"`, `pointer-events: none`, optional slow float).
- features: Eyebrow + H2 + witty intro line; 3 `.card`s in flex row (column on mobile), each with Material Symbol inside `.geo-circle`, Fraunces H3, body copy.
- how_it_works: 3 steps numbered `01`/`02`/`03` in Fraunces 900, `.geo-dot` markers, `.geo-line` connectors (horizontal desktop, hidden or vertical mobile), H3 + copy per step.
- testimonials: 3 cards with Fraunces italic quote, CSS monogram circle (2px border, initials, no photos), name + role in Work Sans 500.
- pricing: 3 `.pricing-card` tiers; middle tier featured (3px border or `--bg-accent` surface + bordered "Most Popular" tag, filled `.cta-bordered`); tier name, Fraunces 900 price, Material check feature list, `.cta-bordered` CTA; witty footnote line.
- faq: 5-6 `.faq-item` accordions, Fraunces 700 questions, 2px ink divider rules, rotating Material chevron (300ms).
- cta: Full-width 3px bordered box with geometric accents (peeking `.geo-circle` outline, `.geo-dot`s), Fraunces 900 H2, email capture `.input-group`.
- footer: 2px ink top border; brand + witty tagline + Material social icons in bordered circular buttons; link groups (Product / Company / Legal); bottom bar with copyright + witty sign-off.

## DO / DONT
- do: Use one flat hyphenated class convention (`.geo-circle`, `.cta-bordered`, `.card`, `.pricing-card`, `.faq-item`, `.input-group`); apply `scroll-margin-top` to anchored sections; bind all colors/shapes to `:root` and `.dark` tokens.
- dont: Never use pure white in light mode; never add illustrations, photos, inline SVGs, or SVG art; never round component corners beyond `--radius-lg` (only geometric dots/circles and monogram/social circles are round); never mix naming conventions.
