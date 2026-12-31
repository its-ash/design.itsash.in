# THEME: Adaptive ML
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Light editorial monochrome AI platform; warm paper surfaces, crisp serif display, tabular mono chrome, zero chromatic UI tokens.
- brand: Fictional brand, product, and copy; never use "Adaptive ML", its logo, trademarks, or product names.

## TOKENS
- light: `--primary:#272421` (Ink); `--secondary:#edebe8` (Paper Warm); `--bg-primary:#ffffff` (canvas only; near-white surfaces use `#fefefe`); `--bg-secondary:#edebe8`; `--bg-tertiary:#e3e3e2`; `--text-primary:#272421`; `--text-secondary:#7d7c7a` (Stone); `--text-success:#7d7c7a` & `--text-error:#7d7c7a` (neutral Stone + icon); `--border-default:#edebe8`; `--border-error:#7d7c7a`; `--border-success:#7d7c7a`; `--color-charcoal:#333333`; `--color-mist:#eeeeed`. Zero chromatic UI tokens (CSS gradients on use-case cards are content artwork only).
- dark: Invert under `.dark` & `@media (prefers-color-scheme: dark)`; `--bg-primary:#272421`; `--text-primary:#ffffff`; `--border-default:#3a3734`; maintain contrast pairings.
- shape: `--radius-sm:9px`; `--radius-md:9px`; `--radius-lg:9px`; stadium pills/tags `9999px`; `--shadow-sm:none`; `--shadow-md:0px 4px 12px rgba(39,36,33,0.1)`; `--spacing-gap:8px`; `--spacing-section:96px`; 4px base scale; max-width 1200px centered, 24px gutters, 24px card pad.
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown`, `--z-modal`, `--z-toast`.

## TYPOGRAPHY & ICONS
- fonts: `--font-serif`: Source Serif Pro (Egyptienne F substitute; display/hero/section headings only); `--font-sans`: Inter (Diatype substitute; body/UI); `--font-mono`: JetBrains Mono (Diatype Mono substitute; labels/nav/buttons).
- scale: caption 11px (mono uppercase, 0.090em tracking); body 15px; subheading 18px; heading-sm 24px; heading 32px; heading-lg 48px; display 77px; display-xl 94px (hero 77-94px serif w400, -0.030em tracking, 0.9-1.0 leading, max 3 lines).
- icons: Google Material Symbols only (trailing arrow on CTA, 160x160 geometric Ink icons in feature cards, check/x/dot status glyphs, accordion chevrons).

## COMPONENT OVERRIDES
- btn: Filled Dark: `#272421` bg, `#ffffff` text, 13px mono uppercase, 0.090em tracking, w500, 9px radius, 10px 24px pad, no border, optional trailing arrow; Outlined Ghost: transparent bg, 1px `#edebe8` border, Ink text, same typo/pad/radius. Success/error/destructive states use neutral Stone + icon (no red).
- card: Use Case Card: 9px radius, full-bleed CSS gradient placeholder, white label overlay bottom-left 16-24px inset, 15px sans w500, no border/shadow. Platform Feature Card: `#edebe8` bg, 9px radius, `--shadow-md`, 24-32px pad, 2-col internal (left: 160x160 geometric Ink icon; right: 11px mono uppercase Stone step label e.g. "001 ADAPT", 24-32px serif heading, 15px body).
- other: Workflow Tab Pill: 9999px radius, 13px mono uppercase 0.090em tracking, 10px 20px pad, 4-8px gap (active: Ink bg + `#ffffff` text; inactive: transparent + Ink text + 1px Ink border). Step Number Label: 11px mono uppercase 0.090em tracking Stone ("001 ADAPT"). Case Study Tag: `#edebe8` bg, Ink text, 9999px radius, 11px mono uppercase 0.090em tracking, 6px 12px pad. Customer Logo Strip: single row, grayscale Stone, generous whitespace, optional Case Study pill below, no borders/bgs.

## SECTIONS
- header: Minimal nav with mono uppercase links and dark mode toggle.
- hero: `#ffffff` canvas centered in 1200px, 80-120px top pad; 77-94px serif w400 headline (-0.030em tracking, 0.9-1.0 leading, max 3 lines, Ink), 15-18px sans w400 Stone sub-paragraph, Filled Dark button with arrow beside/below.
- features: 3 use-case cards in 3-col grid (12-16px gap) with CSS gradient artwork placeholders + bottom-left white labels.
- how_it_works: 3 platform feature cards in 2-col (or 3-col responsive) grid with 160x160 geometric Ink icons, mono step labels, serif headings, 15px body.
- testimonials: Grayscale Stone customer logo strip + quote cards (Stone text, serif attribution).
- pricing: 3 tiers on `--bg-secondary` card surfaces; Filled Dark CTA on recommended tier, Outlined Ghost on others.
- faq: Keyboard-operable accordion with Material Symbols and `aria-expanded`.
- cta: Centered serif headline + Filled Dark button.
- footer: Three-dot cluster icon + wordmark in sans w500 Ink with raised 11px mono 0.090em tracking superscript, mono uppercase secondary links, Material Symbol social icons, copyright.

## DO / DONT
- do: Enforce strict warm-neutral monochrome (`#272421`, `#edebe8`, `#7d7c7a`); use serif strictly for display/hero/section headings and mono for labels/nav/buttons; signal status/destructive states via Stone + icon.
- dont: Never use "Adaptive ML" brand/marks; never introduce chromatic UI tokens or red error states; never use `#ffffff` for non-canvas surfaces (use `#fefefe`).
