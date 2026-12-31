# THEME: Modal (Phosphor-Terminal)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: CRT phosphor-terminal dev-infra tool; high-end oscilloscope aesthetic (void black canvas, warm pale-green phosphor type, single vivid lime status LED); professional infrastructure tool, never hacker-movie/neon/scanline
- brand: fictional developer-infrastructure product; invent brand, product, feature, testimonial, and pricing copy; forbid "Modal", its logo, trademarks, or product names; English copy, ASCII identifiers

## TOKENS
- light: light section canvas `--color-mint-frost: #def0dd` (not white; `#fefefe` only where near-white needed); dark-on-light contrast pairing enforced
- dark: primary/default theme; `--color-void-black: #000000` (canvas); `--color-ground-iron: #181818` (primary btn fill, cards); `--color-carbon-veil: #212525` (elevated surfaces, nav); `--color-circuit-border: #485346` (outlined/ghost border, hairlines); `--color-phosphor-blue-black: #1f2a33` (secondary hairlines, workload card bg); `--color-charcoal-rust: #231c1c` (code-window inner panels); `--color-lime-pulse: #7fee64` (brand accent, rationed 1 per viewport); `--color-phosphor-white: #ddffdc` (headings, primary text, icon strokes, filled btn text); `--color-mint-frost: #def0dd` (light section canvas, secondary dark-mode text); `--color-sage-60: #8cab87` (default body); `--color-sage-40: #677d64` (muted helper, code comments); `--color-moss-70: #9cbf93` (eyebrows); `--color-moss-80: #aed2a4` (lead text); `--color-fern-link: #859984` (inline links); `--color-deep-fern: #697368` (small uppercase labels, footer); `--color-pine-15: #3e4a3c` (secondary outlined border); hero cube glow `rgba(195,198,64,0.85)` to transparent; map to semantic `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- shape: `--radius-sm: 8px` (cards); `--radius-md: 12px` (buttons); `--radius-lg: 16px`; `9999px` pill (CTAs, tags, link chips only); `--spacing-gap: 20px`; primary card padding `32px`; `--shadow-sm`; `--shadow-md: rgba(0,0,0,0.1) 0px 10px 15px -3px, rgba(0,0,0,0.1) 0px 4px 6px -4px` (nav bar only; zero shadows elsewhere); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal: 300ms`; `--ease-standard: ease-out` (transition color, background, border, fill, stroke, text-decoration-color together); `--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1)` (3D cube & key illustrations only); 80s ambient hero cube rotation; no bouncy UI chrome

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter'` (substitute for Inter Variable) with global `font-feature-settings: "cv11"`; `--font-display: 'Space Grotesk'` (substitute for Goga) with global `font-feature-settings: "ss01"`; `'Fira Mono'` for code windows
- scale: H1 `64px` display 500, lh `1.0`, tracking `-0.448px`; `42px` display tracking `-0.336px`; workload title `24px` display 400; lead `20px` Inter 400 (`#aed2a4`); body `16px` Inter (`#8cab87`); btn `16px` Inter 500 tracking `-0.352px`; nav/chip `14px` Inter 500; eyebrow/code-title `12px` Inter 500 (eyebrow uppercase, `+0.6px` tracking)
- icons: Google Material Symbols/Icons only; strokes `#ddffdc`; 3D isometric workload icons `120px` square in `#7fee64`

## COMPONENT OVERRIDES
- btn: Primary Filled (`#181818` bg, `#ddffdc` text + 1px border, `12px` radius, `32px` padding); Ghost Outline (transparent bg, 1px `#ddffdc` border, `#ddffdc` text, `12px` radius, `32px` padding); Accent Pill (`9999px` radius, `#7fee64` bg, `#181818`/`#000000` text, `12-16px` v / `20-24px` h padding, max 1 per viewport); Outlined Ghost Link (transparent, 1px `#485346` low-opacity border, `9999px` radius, `8px` padding, `#859984` 14px/500)
- card: Code Window (`12-16px` radius, `#181818`/`#212525` bg, `#231c1c` inner panels, 1px `#485346` hairline, 3 traffic-light dots top bar, optional right-aligned `#9cbf93` 12px/500 title, Fira Mono syntax: keywords `#7fee64`, strings `#ddffdc`, comments `#677d64`, no shadow); Workload Card (`8px` radius, `#1f2a33` bg, `32px` padding, no border/shadow, top 120px `#7fee64` 3D icon, `24px` `#ddffdc` display title 16px top margin, `16px` `#8cab87` body 8px top margin)
- other: depth via value shifts (`#000000` -> `#181818` -> `#212525`) and 1px `#485346` hairlines; Tailwind `@layer`/`@apply` mapped to vars

## SECTIONS
- header: fixed top full-width, ~64px h, `24px` h-pad, `#212525` bg, `10px` backdrop-blur, 1px `#1f2a33` bottom border, `--shadow-md`; left lime 3D mark + `20px` display wordmark (`#ddffdc`); center links (`14px` `#ddffdc`, `32px` gap); right 'Login' (`#859984`) + 'Sign Up' Accent Pill
- hero: full-bleed `#000000`, centered stack; `64px` display H1 (first 2 words `#7fee64`, rest `#ddffdc`); `#aed2a4` `20px` subhead max-w ~640px; 2 CTAs (`12px` gap: Accent Pill + Ghost Outline); below: centered 3D lime cube (80s loop, spring ease) + `rgba(195,198,64,0.85)` radial halo
- features: eyebrow (`#9cbf93`) -> display heading (`#ddffdc`) -> muted body (`#8cab87`) -> 3-col grid (`20px` gap) of Workload Cards (Inference/Training/Sandboxes-style)
- how_it_works: 3 numbered steps, flex row desktop / col mobile; display-face titles, `#8cab87` body, Material Symbols icons
- testimonials: responsive flex cards; quote `#8cab87`, author `#ddffdc`, role `#677d64`
- pricing: 3 tiers; middle tier highlighted with `#7fee64` border/pill; display tier name & large price, Material check list, CTA
- faq: `<details>`/`<summary>` or accessible accordion (`aria-expanded`), 300ms transitions
- cta: centered display headline, muted subhead, Accent Pill button
- footer: compact dark, link columns in `#859984`/`#677d64`, secondary links, fictional brand, copyright

## DO / DONT
- do: ration `#7fee64` fill to max 1 element per viewport; keep `"cv11"` on Inter & `"ss01"` on Space Grotesk globally; default body to `#8cab87` on `#000000`; negative display tracking; 12px btn / 8px card radii; nav-only shadow; 32px primary card padding
- dont: `#7fee64` on body copy; shadows on cards/buttons/blocks; blue/purple/non-green accents; `#ddffdc` on body paragraphs; Inter on H1-H4 or card titles; `9999px` radius on cards/panels; `#ffffff` or `#00ff00`; glow text filters or scanline textures
