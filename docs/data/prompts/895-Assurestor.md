# THEME: Assurestor
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Electric terminal in a deep forest vault; deep forest-green canvas with a single electric lime as the only signal of action; dark-mode-first, green-monochrome + white + lime only.
- brand: Fictional brand, product, and English copy; never use "Assurestor", its logo, trademarks, or product names.

## TOKENS
- light: Light theme defined for toggle parity; light bg must not be pure white (`#fefefe` where near-white needed); light bg -> dark text.
- dark: `--color-vault-floor:#1b2d00` (deepest surface/card); `--color-forest-canopy:#203400` (forest canvas/card/input); `--color-canopy-mid:#335400` (elevated accent card); `--color-lime-phosphor:#bdff00` (only filled action color, featured panel, 8px eyebrow dot, lime line-art); `--color-moss-border:#586740` (1px hairline dividers); `--color-fern:#73a303`; `--color-white:#ffffff` (text, ghost borders); semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--border-default`, `--text-success`, `--text-error`, `--border-error`, `--border-success`. Layering: `#1b2d00` -> `#203400` -> `#335400`.
- shape: Base 8px comfortable density; spacing 8/16/24/32/40/72/80/120/240px; max-width 1280px; section gap 80px; card pad 40px; element gap 24px; radii: tags `12px`, buttons `16px` (alt `20px`), body-blocks `24px`, cards `32px`, pills `9999px`; `--shadow-sm`, `--shadow-md` unused (no drop shadows; color tier shifts only); z-index `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Space Grotesk (Denim Ink substitute, Inter Tight fallback) weights 400/600/700; JetBrains Mono or IBM Plex Mono (Courier New substitute) for 8px micro-labels.
- scale: micro-label (mono) 8px -0.14em; body-sm 16px/1.5 -0.32px (-0.02em, weight 400); body 20px/1.5 -0.4px (weight 400); subheading 32px/1.2 -0.7px; heading-sm 40px/1.1 -0.88px; heading 64px/1.0 -1.35px (-0.022em, weight 600-700); display 94px/1.0 -4.23px (-0.045em, sizes 64/86/94px, weight 600-700).
- icons: Google Material Symbols; line-based thin-stroke icons in monochromatic `#ffffff` or `#bdff00`; flat `#bdff00` geometric pixelated/dot-matrix illustrations (hourglass, concentric circles) contained in 32px-radius panels only (no lifestyle/people photography, never full-bleed).

## COMPONENT OVERRIDES
- btn: Lime Primary (`#bdff00` bg, `#1b2d00`/`#203400` text, 16px radius, 18px 32px pad, 16-18px 400-600; only fully filled button); Ghost Outline (transparent bg, 1px `#ffffff` border, `#ffffff` text, 16px radius, 18px 32px pad, 400); Pill Nav Link (9999px radius, ~10px horizontal pad, 400 `#ffffff`, transparent bg; Login adds 1px `#ffffff` border).
- card: Dark Content Card (`#1b2d00` or `#203400` bg, 32px radius, 40px pad, no border/shadow, `#ffffff` text); Elevated Accent Card (`#335400` bg, 32px radius, 40px pad); Featured Lime Panel (`#bdff00` bg, 32px radius, 40px pad, decorative dot-matrix illustration); CTA/Feature Card with Image (`#1b2d00`, 32px radius, 60% text / 40% image or stacked, 40px pad, no shadow).
- other: Ghost Input Field (transparent or `#203400` bg, 1px `#ffffff` border, 12-16px radius, 16px `#ffffff` text, ~10px vertical pad, muted white placeholder); Active Dot Indicator + Section Eyebrow Label (8px solid `#bdff00` dot above or inline before 8-16px `#ffffff` caption, tight tracking); Hairline Divider (1px `#586740` or low-opacity `#ffffff`).

## SECTIONS
- header: Slim top nav: logo left, pill nav links center, pill login + lime CTA right.
- hero: Two-column split: left 60% text block (eyebrow dot + 64-94px headline + body + 2-3 buttons); right 40% Featured Lime Panel (`#bdff00`, 32px radius) with geometric dot-matrix illustration.
- features: 3 Dark Content Cards with 8px lime eyebrow dot, title, body, optional thin-stroke icon.
- how_it_works: 3 numbered steps with `#586740` hairline dividers.
- testimonials: Quote cards.
- pricing: 3 tiers (Dark Content Cards + `#335400` Elevated Accent Card for highlighted tier).
- faq: Keyboard-accessible accordion.
- cta: Centered headline + lime button + `#bdff00` panel accent.
- footer: Secondary links, `#586740` hairline divider.

## DO / DONT
- do: Ration `#bdff00` as only filled action color; layer `#1b2d00` -> `#203400` -> `#335400`; place 8px `#bdff00` dot before every eyebrow; use 32px cards, 16px buttons, 9999px nav/tag pills; keep 80px vertical section gaps; one accent green per surface; in edit mode stop and ask before adding markup or unrequested JS beyond theme toggle.
- dont: No gray neutrals (`#808080`, `#999`, etc.); no drop shadows for elevation; no gradients; no body text below 16px except 8px mono micro-labels; no weight 700 below 32px; no lifestyle/people photography; no full-bleed illustrations; no "Assurestor".
