# THEME: Browserbase
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp developer-infrastructure editorial; high-contrast black ink on paper white, lavender/blue-gray technical surfaces, monospace eyebrows, coarse pixel-art data-mountain hero illustration, Signal Orange `#ff4500` restricted strictly to inline headline highlights, brand mark icon, and full-bleed footer
- brand: fictional brand name, product, and English copy required; never use "Browserbase", its logo, trademarks, or product names; no lorem-ipsum-only submissions

## TOKENS
- light: `--color-ink-black`: `#000000` (primary text, filled action buttons, card borders, dividers, underlined links); `--color-paper-white`: `#ffffff` (card surfaces, button text on dark; use `#fefefe` for near-white page canvas where appropriate); `--color-faint-slate`: `#f8fafc` (logo cards, secondary panels, alternating tint); `--color-lavender-mist`: `#e2e9f3` (feature card surfaces, section tints, nav/browser borders); `--color-blue-gray-mist`: `#c5d3e8` (hero bg tint, code-card surfaces, soft borders, browser dots, single hero illustration halo); `--color-cream-wash`: `#fffde6` (warm secondary card surfaces, badges); `--color-sky-tint`: `#c4edff` (code/terminal blocks, highlight washes, light badges); `--color-graphite`: `#686562` (muted body, secondary borders); `--color-signal-orange`: `#ff4500` (typographic headline accent, logo icon, and footer band only; never buttons); map to `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: provide `.dark` and `@media (prefers-color-scheme: dark)` overrides: invert surfaces (`#000000` canvas, `#ffffff` text), keep `#ff4500` typographic accent, darken lavender/blue-gray tints with accessible contrast
- shape: max-width 1200px; `--spacing-*` 4/8/12/16/24/32/40/48/56/60/96/224px; `--spacing-gap`: 16px; section gap 64-96px; card padding 16-24px; element gap 8-16px; `--radius-sm`: `3px` (browser mockup, inputs), `--radius-md`: `4px` (cards), `--radius-lg`: `50px` (pill buttons, never 999px), orange highlight box 0-2px; `--shadow-sm`/`--shadow-md`: `none` (surface color + 1px borders only; single soft `#c5d3e8` halo behind hero illustration only); `--z-dropdown`: 100, `--z-modal`: 1000, `--z-toast`: 1100
- motion: `--transition-fast`: `150ms ease`; `--transition-normal`: `250ms ease`; `--ease-standard`: `cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base`: `'Inter', sans-serif` (w400/500, sole UI face below 24px); `--font-display`: `'GT America', 'Inter', sans-serif` (GT Planar substitute, w400/500, `font-feature-settings: "ss05" on` on all display text); `--font-mono`: `'JetBrains Mono', monospace` (w400)
- scale: `--text-caption`: 14px; `--text-body`: 16px (lh 1.50); `--text-subheading`: 24px; `--text-heading`: 34px; `--text-heading-lg`: 45px (ls -0.68px to -0.9px); `--text-display`: 189px; display tracking -0.02em to -0.05em (tighter at larger sizes); Mono Eyebrow 14px w400 uppercase ls 0.06em `#000000` or `#686562`
- icons: Google Material Symbols only (right-aligned icon with 6px gap on ghost buttons); orange brand icon in navbar; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary Pill (`#000000` bg, `#ffffff` text, Inter 16px w500, 8px 21px padding, ~36px visual height with 44x44px touch target, 50px radius, no border); Ghost Button (transparent, 1px `#000000` border, `#000000` text, Inter 16px w500, 8px 21px padding, 50px radius, icon right 6px gap)
- card: Feature Card (`#e2e9f3` bg, 4px radius, 16-24px padding, contains Browser Window Mockup + display 16-24px w500 headline + Inter 16px `#686562` body + bottom 'Get started' pill button); Logo Card (`#f8fafc` bg, 4px radius, 24px 24-32px padding, centered grayscale logo); Code/Terminal Card (`#c5d3e8` or `#c4edff` bg, 4px radius, 16-24px padding, 14px mono label + white input fields with 3px radius and 1px `#e2e9f3` border)
- other: Orange Highlight Box (`#ff4500` bg, `#000000` text, display font at heading size w400, inline baseline, 2px 6px padding, 0-2px radius, max 1 per headline); Browser Window Mockup (`#ffffff`, 1px `#e2e9f3` border, 3px radius, top bar 3 `#c5d3e8` dots, monochrome + single-orange UI); Section Header (centered 2-line: 34-45px w500 `#000000` with 1 orange highlight box + 16-24px gap + 16px `#686562` subtitle); Mono Eyebrow Label

## SECTIONS
- header: sticky ~56px `#ffffff` bg, 1px `#e2e9f3` bottom border; left logo (orange icon + plain wordmark); center 16px `#000000` nav links (16px gap); right 'Log in', 'Sign up' text links + 'Get a demo' black pill button (21px spacing) + theme toggle
- hero: full-bleed `#c5d3e8` bg with dot texture; centered display 45px w500 `#000000` headline (ls -0.9px) with `#ff4500` highlight box; Inter 16px w400 `#686562` subtitle (lh 1.50); black pill primary CTA + ghost secondary CTA; large coarse pixel-art data-mountain illustration (green/yellow/orange/black pixels, jagged ridges, light blue dot-textured sky) with soft `#c5d3e8` halo
- features: 3-column (or 4-column) grid of `#e2e9f3` Feature Cards with browser mockups and 'Get started' pill CTAs
- how_it_works: centered Section Header; 3 top-aligned steps (`align-items: flex-start`) in a row: mono eyebrow number, display heading, plain body
- testimonials: centered Section Header; 2-3 cards on `#f8fafc` or `#fffde6` with plain 16px quote + 14px uppercase mono attribution
- pricing: centered Section Header; 3 tiers: side tiers on `#ffffff` with ghost buttons, middle tier highlighted with `#e2e9f3` surface and black pill CTA; mono eyebrow tier name, display 45px price, plain 16px feature list
- faq: centered Section Header; accordion with mono eyebrow questions and plain body answers
- cta: centered on `#c5d3e8` or `#ffffff`; large display headline with orange highlight, subtitle, black pill CTA
- footer: full-bleed `#ff4500` bg, `#000000` text; centered plain text links, secondary links, mono 14px metadata, copyright
- extra: Logo Strip (white band, 6-8 grayscale Logo Cards in horizontal row, 8px gaps); Two-Column API Block (top-aligned, 24-32px gap: ~55% left Code/Terminal Card with mono label + white inputs; right 18-24px headline + 16px `#686562` body + underlined `#000000` link)

## DO / DONT
- do: BEM naming strictly; `font-feature-settings: "ss05" on` on all display text; display tracking -0.02em to -0.05em; underlined `#000000` for text links; top-align two-column rows (`align-items: flex-start`)
- dont: never use `#ff4500` as button bg, border, or hover state; never use box-shadow for card elevation; never use display font below 24px; never use 999px radius on buttons (use 50px); never use chromatic text colors for body (`#000000` or `#686562` only); never place multiple `#ff4500` highlight boxes in one headline; never use `#0000ee` browser default link blue
