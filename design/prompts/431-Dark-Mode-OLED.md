# THEME: Dark Mode (OLED)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern; dark, high-contrast, eye-friendly, power-efficient; true-black `#000000` OLED background with one assigned accent per section type (cohesive, never rainbow noise)
- brand: dark-mode/OLED-optimized product ("built for the night"); English marketing copy

## TOKENS
- light: none (dark-only exception: do NOT build a light theme, `.dark` class, theme toggle, or `localStorage` persistence; set `color-scheme:dark` on `:root` while keeping all colors tokenized)
- dark: `--bg-primary:#000000` (true black OLED main bg); `--bg-secondary:#121212` (elevated surfaces); `#0A0E27` (midnight blue alternating section depth); `--text-primary:#FFFFFF`; `--text-secondary:#E0E0E0`; `--primary`, `--secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; single-accent-per-section mapping: Neon Green `#39FF14` (success/CTA; primary CTA pairs green with black text), Electric Blue `#0080FF` (links), Gold `#FFD700` (pricing highlight), Plasma Purple `#BF00FF` (testimonials)
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `text-shadow:0 0 10px <accent>` used sparingly ONLY on hero headline accent word, primary CTA hover, and pricing badge; disable transforms and glow under `prefers-reduced-motion:reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (headings and body) via `<link>` bound to `--font-base`
- scale: fluid sizing with breakpoints at ~480px, ~768px, ~1024px; `h1`-`h3` hierarchy; body text stays glow-free
- icons: Google Material Symbols only via official `<link>`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-danger` (distinct red border/text on dark); primary CTA uses Neon Green `#39FF14` with black text; hover adds subtle brightness + `text-shadow:0 0 10px` accent; focus uses 2px accent outline with offset
- card: `.card` with `--bg-secondary:#121212`, subtle `--border-default`, `--radius-lg`, `--shadow-sm`; `.card--featured` middle pricing tier gets Gold `#FFD700` border, "Most Popular" badge, elevated shadow
- other: clean custom CSS in `style.css` (sections: tokens, base, layout, components, sections, responsive); BEM naming (`.card`, `.card__title`, `.card--featured`, `.pricing__tier`, `.faq__item`); minimal progressive-enhancement JS only (FAQ accordion, smooth scroll, current-year copyright; no frameworks or build tools)

## SECTIONS
- header: nav bar with brand and section links (no theme toggle)
- hero: headline with one glow-accented word (`text-shadow:0 0 10px`), subheadline, primary CTA + secondary CTA
- features: 3 `.card`s in 1-col->3-col `flex-wrap` grid, Material icon, title, description
- how_it_works: 3 numbered steps with connecting visual flow
- testimonials: 3 quotes with names/roles (Plasma Purple `#BF00FF` accent)
- pricing: 3 `.pricing__tier`s (Free, Pro/featured, Team); middle tier uses `.card--featured` with Gold `#FFD700` border, "Most Popular" badge, elevated shadow; feature lists + CTA buttons
- faq: 5-6 `.faq__item` accordion items (`<details>`/`<summary>` or ARIA custom) with rotating chevron icon
- cta: full-width dark section with strong headline and primary button
- footer: brand, secondary link columns, social links (Material icons), JS-updated copyright year

## DO / DONT
- do: use `#000000` for main bg, `#121212` for elevated cards, `#0A0E27` for alternating section depth; assign one accent color per section type; keep body text glow-free
- dont: do NOT build a light theme, `.dark` class, theme toggle, or `localStorage` persistence; avoid large low-contrast grey-on-grey areas; no Tailwind unless mapped to CSS vars; no frameworks/build tools; no inline SVGs, local icon files, or lorem ipsum
