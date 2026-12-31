# THEME: Generative AI ("fal-inspired" style)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful developer generative-canvas; crisp `#fefefe` surfaces with 1px `#e5e7eb` hairlines, full-bleed flat sectional color bands (`#99ecff`, `#ffddfa`, `#4a17b0`), sharp 4px buttons, flat 12px cards, scattered 8-bit pixel-art decorations.
- brand: Fictional generative AI product, brand name, copy, and logo mark; never reuse real brand name "fal", its logo, trademarks, or product names.

## TOKENS
- light: Default mood; `--color-paper-white:#fefefe` (`--bg-primary`, never `#ffffff`); `--color-fog-surface:#f4f4f5` (`--bg-secondary`); `--color-hairline-gray:#e5e7eb` (`--border-default`); `--color-ink-black:#000000`; `--color-graphite:#1b1b1d` (`--text-primary`); `--color-carbon:#252527` (`--primary`); `--color-obsidian:#121216`; `--color-slate-body:#383a42` (`--text-secondary`); `--color-ash:#787882`; `--color-electric-violet:#6120ee` (`--secondary`); `--color-deep-ultraviolet:#4a17b0`; `--color-sky-cyan:#99ecff`; `--color-lilac-wash:#d0b7f9`; `--color-bubblegum-pink:#ffddfa`; `--color-pixel-lime:#f1ffd2`; `--color-lavender-pixel:#ab77ff`; `--color-forest-pixel:#004012`; `--color-cobalt-pixel:#0a4dce`; pixel yellow `#facc15`; `--text-success:#16a34a`; `--text-error:#dc2626`; `--border-success:#16a34a`; `--border-error:#dc2626`.
- dark: Invert surfaces under `.dark` & `@media (prefers-color-scheme: dark)` (`--bg-primary:#121216` Obsidian, cards `#1b1b1d` Graphite, text `#fefefe` Paper White, hairline borders kept or darkened); flat accent bands keep fills with adjusted text contrast.
- shape: `--radius-sm:4px` (buttons, inputs, tags, testimonial avatars); `--radius-md:8px`; `--radius-lg:12px` (content/model/pricing cards); `--shadow-sm:none`; `--shadow-md:none` (shadows explicitly forbidden); `--spacing-gap:16px` (8px base), max-width 1200px, section gap 64-80px, card padding 24-32px, element gap 8-16px.
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter Tight',sans-serif` (Google Fonts 400/500/600/700); `--font-ui:'Public Sans','Inter Tight',sans-serif` (buttons/tags/nav CTAs with `font-feature-settings:"ss01" on`); `--font-mono:'JetBrains Mono',monospace`.
- scale: `--text-caption:12px`; `--text-body-sm:14px` (tracking `0`); `--text-body:16px` (`-0.01em`); `--text-subheading:18px`; `--text-heading-sm:24px`; `--text-heading:30px` (`-0.02em`); `--text-heading-lg:48px` (`-0.02em`); `--text-display:60px` (`-0.025em`); `--text-display-lg:80px` (`-0.025em`).
- icons: Google Material Symbols Outlined exclusively (e.g. `expand_more`, check icons); zero raw inline SVGs or local icon files. Decorative 8-bit pixel-art clusters: 8-16px square blocks in single fills (`#f1ffd2`, `#ab77ff`, `#ffddfa`, `#facc15`) with `#004012` or `#0a4dce` outline details, rotated slightly, overlapping edges.

## COMPONENT OVERRIDES
- btn: Primary (`#252527` bg, `#fefefe` text, `4px` radius, `12px 20px` padding, `--font-ui` 600 14-16px, `-0.01em` tracking, no border/shadow/lift; hover lightens to `#383a42` or inverts); Secondary (`#fefefe` bg, `#1b1b1d` text, 1px `#1b1b1d` border, `4px` radius; hover inverts); Ghost (no border/bg, `#1b1b1d` 14px/600; hover `#f4f4f5`).
- card: Flat `#fefefe` (`--bg-secondary` in dark), 1px `#e5e7eb`, `12px` radius, `24-32px` padding, hover `translateY(-2px)` without shadows.
- other: Inputs use `4px` radius and 1px `--border-default`.

## SECTIONS
- header: Preceded by Announcement Bar (`#d0b7f9` full-bleed, ~36px, single promo line 14px/500 `#1b1b1d`, 1px `#e5e7eb` bottom border); Top Nav (`#fefefe`, ~64px, max-width 1200px, fictional logo left, links Explore/Documentation/Pricing/Enterprise/Resources 14px/500 `#1b1b1d`, Contact Sales ghost + dark Login button + theme toggle right, 1px `#e5e7eb` bottom border).
- hero: Full-bleed `#99ecff` (`--color-sky-cyan`), 96px top / 80-120px vertical padding; 80px/700 `#000000` headline (`-2.0px` tracking, lh 0.9, ~50% width), 16px/400 `#1b1b1d` subheadline (max-width 480px), primary "Get started" + white outlined "Contact Sales", scattered 12px `#f1ffd2` & `#ab77ff` pixel blocks overlapping left/right edges.
- features: 3-col grid (1-col mobile), `#fefefe` cards with 1px `#e5e7eb`, `12px` radius, `24-32px` padding, Material Symbol top, 24px/600 `#000000` heading, 16px/400 `#383a42` body.
- how_it_works: 3 steps horizontal row (stacks mobile) linked by 1px `#e5e7eb` line; `4px` radius `#252527` numbered badge, 24px/600 heading, 16px/400 `#383a42` body.
- testimonials: `#ffddfa` (`--color-bubblegum-pink`) accent wash + scattered lime/lavender pixel blocks; 2x2 staggered grid of `#fefefe` cards (1px `#e5e7eb`, `12px` radius): 24px tall `#1b1b1d` logo top, 4-6 line 14-16px `#383a42` quote, bottom row (12px gap) with 32px `4px`-radius avatar + 14px/600 `#1b1b1d` name + 12px/400 `#787882` title.
- pricing: 3 tiers row (stacks mobile), `#fefefe` 1px `#e5e7eb` `12px` cards (recommended tier `#99ecff` bg or `#f4f4f5` + accent border): 24px/600 tier name, 48px/700 price, Material Symbol check list, primary/secondary CTA.
- faq: Accordion with 1px `#e5e7eb` bottom borders, 18px/600 `#1b1b1d` question, 16px/400 `#383a42` answer, Material Symbol `expand_more`.
- cta: Full-bleed `#4a17b0` (`--color-deep-ultraviolet`), 96px vertical padding, centered 36-48px/700 `#fefefe` headline, dark filled white-text "Start building" button, scattered `#ffddfa` pixel blocks at right edge.
- footer: `#fefefe` bg, 1px `#e5e7eb` top border, logo + tagline, 4 link cols (Product, Resources, Company, Legal), Material Symbols social icons, bottom 12px `#787882` copyright + secondary links.
- extra: Trust Logo Bar after hero (`#fefefe`, 48-64px vertical padding, 7 fictional 24px `#1b1b1d` logos via `justify-between`, 14px/400 `#383a42` count caption left + "Enterprise Scale ->" link right); Model Gallery (4-col 3:4 portrait grid, `12px` borderless shadowless cards, placeholder photo bg with bottom 30% dark-to-transparent gradient overlay, 24-30px/600 `#fefefe` model name bottom-left `20px` padding).

## DO / DONT
- do: Use flat sectional color bands separated by `#fefefe` gutters and 1px `#e5e7eb` hairlines; keep sharp `4px` button/tag/input radii and `12px` card radii; tighten tracking proportionally (`-0.025em` @60-80px); apply `"ss01" on` for UI controls; treat 8-bit pixel blocks strictly as rotated edge decorations.
- dont: Zero box-shadows; zero rounded-pill controls; zero gradients on UI elements or section bands (only bottom 30% overlay on Model Gallery cards); never use pixel-art colors for functional UI states; never use `#ffffff` bg; never use real brand name "fal" or its trademarks; no raw inline SVGs.
