# THEME: Morphic-Style Dark Cinema
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark cinema canvas; pure black background, tightly stepped 4-level neutral surface stack, single vivid blue accent (`#0075ff`), whisper-tight display tracking
- brand: fictional AI storytelling product; invent brand/product name, tagline, and English copy; never use "Morphic", its logos, trademarks, or product names

## TOKENS
- light: functional toggle variant using same semantic token structure (`--bg-primary`: near-white `#fefefe`, never pure `#ffffff`; dark text on light bg); `--text-success: #22c55e`; `--text-error: #ef4444`; `--border-error: var(--text-error)`; `--border-success: var(--text-success)`
- dark: default theme; `--color-pure-black: #000000` (`--bg-primary`, canvas); `--color-surface-one: #212121` (`--bg-secondary`, card); `--color-surface-two: #292929` (`--secondary`, raised); `--color-surface-three: #333333` (floating); `--color-paper-white: #ffffff` (`--text-primary`); `--color-mid-gray: #999999` (`--text-secondary`); `--color-fog: #e5e7eb` (`--border-default` at 10-20% opacity); `--color-mist: #f5f5f5`; `--color-steel: #737373`; `--color-graphite: #666666`; `--color-slate: #525252`; `--color-charcoal: #404040`; `--color-electric-blue: #0075ff` (`--primary`)
- shape: `--radius-sm: 7px` (buttons/badges); `--radius-md: 10px` (cards); `--radius-lg: 16px` (workflow top image / mockup panel); `--radius-xl: 24px`; scale also includes `32px` and `--radius-pill: 100px`; `--shadow-image: rgba(0,0,0,0.1) 0px 20px 25px -5px, rgba(0,0,0,0.1) 0px 8px 10px -6px`; `--spacing-gap: 8px`; `max-width: 1280px` centered; section gap `96px`; card padding `12px`; borders `1px` `#e5e7eb` at 10-20% opacity
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 250ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', system-ui, sans-serif` (Google Fonts weights 400, 500, 600, 700); OpenType `"cv11", "ss01"`
- scale: hero two-tone headline `52px` w700 lh `1.15` tracking `-3.2px` (`-0.0620em`, 0 margin between lines); section two-tone headline `40px` w700 tracking `-0.0480em`; nav brand `20px`; buttons `14px` w500; nav links `14px` w500 `#ffffff`; card title `14px` w600 `#ffffff`; card desc / announcement / testimonial text `12px` w400 `#999999`
- icons: Google Material Symbols/Icons only; no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Primary CTA `#0075ff` fill, `#ffffff` text, `14px` w500, `7px` radius, `8px 16px` padding, no border/shadow; Secondary `#292929` fill, `#ffffff` text, same sizing; Outline transparent fill, `1px` `#e5e7eb` low-opacity border, `#ffffff` text, same sizing
- card: Image Showcase Card: borderless image fill on `#000000` canvas, `10px` radius, `0` padding, optional `--shadow-image`; Workflow Card: `#212121` bg, `10px` radius, `1px` `#e5e7eb` low-opacity border, `12px` padding, top image with `16px` top corners, `14px` w600 `#ffffff` title, `12px` w400 `#999999` desc
- other: `'New'` badge `#0075ff` fill, `#ffffff` `12px` w500, `7px` radius, `4px 8px` padding; Two-Tone Headline on hero and every section header (line 1 `#ffffff` statement, line 2 `#999999` descriptor/elaboration, never repeating line 1); Exception Clause: if any rule conflicts with mandatory rules, keep mandatory rule and add a 1-line exception comment in code

## SECTIONS
- header: transparent fixed/sticky ~`64px` bar on `#000000`, no bg/border; left mark + `20px` wordmark; center `14px` w500 `#ffffff` nav links; right `'Log in'` link + outline `'Start creating'` button + theme toggle
- hero: 2-column layout; left: `'New'` badge inline with `12px` `#999999` announcement text + `52px` two-tone headline (`#ffffff` / `#999999`, `0` margin between lines); right: body copy + dual CTAs (primary blue + secondary dark)
- features: 3 cards using Workflow Card or Image Showcase Card style with title and description
- how_it_works: 3 numbered steps with indicators, titles, and descriptions
- testimonials: overlapping `20px` circular avatar stack with `2px` `#000000` border + `12px` w400 `#999999` text
- pricing: 3 tiers with feature lists and CTA buttons
- faq: accordion questions and answers
- cta: centered two-tone headline + primary `#0075ff` button
- footer: logo, secondary links, copyright
- extra: Showcase Grid: 2 rows x 7 cols of borderless `10px`-radius AI-render placeholder cards (`picsum.photos` or similar) spanning full content width; Workflow Carousel: horizontal scroll row of 6+ Workflow Cards with left/right arrows and `'See more'` button; Product UI Mockup: centered single column ~80% width, `#212121` bg, `16px` radius, `1px` `#e5e7eb` low-opacity border, `12px` padding

## DO / DONT
- do: reserve `#0075ff` strictly for primary actions and `'New'` badge; use exact 4-level surface stack (`#000000` -> `#212121` -> `#292929` -> `#333333`); apply two-tone headline on every section; keep all borders `1px` `#e5e7eb` at 10-20% opacity; use `-0.0620em` (`-3.2px`) tracking at `52px` and `-0.0480em` at `40px`
- dont: add a second chromatic color; apply drop shadows to UI components (image showcase grid only); use `#ffffff` for body copy (use `#999999` or lower); center-align body paragraphs (only headlines, CTAs, hero text block center); use radii outside `7, 10, 16, 24, 32, 100px`; use colored text-block backgrounds, gradients, or intermediate surface grays
