# THEME: Composer (Bauhaus Editorial Concrete & Confetti)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: light Bauhaus-inspired editorial system on ash-gray Concrete (`#e5e7eb`) canvas scattered with sharp `0px`-radius vivid confetti color blocks, `244px` display headline, pill buttons, Cotton Candy marker-pen highlights, and hairline gray borders
- brand: fictional SaaS product; invent brand name, product name, and all English copy; never use "Composer" or any real brand/trademark

## TOKENS
- light: `--color-signal-blue:#1871da` (`--primary`); `--color-pulse-green:#1ec072` (`--secondary`, `--text-success`, `--border-success`); `--color-hot-pink:#f6609f`; `--color-cotton-candy:#ffb4ed`; `--color-solar-yellow:#ffbb38`; `--color-ember-orange:#ff5500`; `--color-forest-moss:#31805a`; `--color-tangerine:#ffa724`; `--color-ultraviolet:#9664d7`; `--color-deep-iris:#0c4cbe`; `--color-azure:#1f86ff`; `--color-alert-red:#c60808` (`--text-error`, `--border-error`); `--color-deep-moss:#1c372a`; `--color-concrete:#e5e7eb` (`--bg-primary`, `--border-default`); `--color-obsidian:#000000` (`--text-primary`, `21:1` contrast floor); `--color-paper:#ffffff` (`--bg-secondary`); `--color-carbon:#101516`; `--color-mist:#f7f7f7` (`--bg-tertiary`); `--color-pebble:#bec6cc`; `--color-ash:#cccccc`; `--color-smoke:#d7d7d7`; `--color-stone:#999999`; `--color-graphite:#262d2f`; `--color-iron:#666666` (`--text-secondary`); `--color-slate:#808080`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` persisted); `--bg-primary:#101516` (Carbon); `--bg-secondary:#262d2f` (Graphite); `--text-primary:#ffffff` (Paper); `--text-secondary:#cccccc` (Ash); `--border-default:#262d2f` (Graphite)
- shape: base `4px`, compact density; spacing `4,8,12,16,24,32,36,40,48,56,60,64,80,96,160px`; `--spacing-gap:8px`; max-width `1200px` below the fold (hero full-bleed); section gap `64px`; card padding `24px`; `--radius-sm:2px` (icon containers); `--radius-md:6px` (cards/containers max); `--radius-lg:9999px` (buttons/tags/nav pills); confetti `0px`; `--shadow-subtle:rgba(24,113,218,0.25) 0px 1px 2px 0px` (focus rings/brand elevation); `--shadow-xl:rgba(0,0,0,0.01) 45px 68px 33px 0px, rgba(0,0,0,0.02) 25px 38px 27px 0px, rgba(0,0,0,0.03) 11px 17px 20px 0px, rgba(0,0,0,0.04) 3px 4px 11px 0px`; `--shadow-xl-2:rgba(31,33,35,0.03) 54px 82px 39px 0px, rgba(31,33,35,0.09) 31px 46px 33px 0px, rgba(31,33,35,0.15) 14px 20px 24px 0px, rgba(31,33,35,0.18) 3px 5px 13px 0px`; `--z-dropdown:100; --z-modal:200; --z-toast:300`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; respect `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base` and `--font-display` bound to `Inter, sans-serif` (`400,500,600,700`, substituting Neue Haas Grotesk Display)
- scale: caption `12px/1.5/0.3px`; body-sm `14px/1.43/0.35px`; body `16px/1.5/0.4px`; subheading `20px/1.33/0.5px`; heading-sm `24px/1.25/0.6px`; heading `32px/1.2/0.8px`; heading-lg `56px/1.07/1.4px`; display `64px/1.07/1.28px`; display-xl `244px/1.0/2.44px` (desktop hero, responsive scale down); all tracking strictly positive (`>=0.01em`)
- icons: Google Material Symbols only, inside `2px`-radius containers (`16-20px` padding) with solid chromatic or Concrete fill and `16-20px` Paper/Obsidian icons

## COMPONENT OVERRIDES
- btn: Filled Black CTA (`#000000` Obsidian bg, `#ffffff` Paper text, `9999px` radius, `12px 24px` padding, Inter `500` `16px`, right arrow glyph, blue-tinted focus ring `--shadow-subtle`); Ghost Text Link (Inter `500` `16px` Obsidian, underline on hover only)
- card: Elevated Card (`#ffffff` Paper bg, `6px` radius, `1px #e5e7eb` Concrete border, `24px` padding, flat or `--shadow-xl` on floating elements, hover `translateY(-2px)` + shadow shift)
- other: Confetti Color Blocks (`0px` radius solid rectangles `40-200px` in Signal Blue, Pulse Green, Hot Pink, Solar Yellow, Cotton Candy); Highlighted Body Text (`#ffb4ed` Cotton Candy fill, `2-4px` padding, `0px` radius marker-pen effect); Gradient Underline Accent (`20px` tall `::after` linear-gradient from Hot Pink/Pulse Green/Solar Yellow to transparent, `4px` below headline word); Section Divider Bands (full-width `8-16px` tall horizontal bands in Pulse Green, Hot Pink, Solar Yellow, or Mist between sections)

## SECTIONS
- header: sticky `#ffffff` Paper bg, `1px #e5e7eb` bottom border, `16px` vertical padding; left wordmark; center pill nav links (`14px` `500` Obsidian, `8px 12px` padding, `16px` gaps); right Ghost `Login`, Obsidian `9999px` `Sign Up`, theme toggle
- hero: full-bleed `#e5e7eb` Concrete canvas, split composition: left `~40%` text block with `244px` display headline (key word accented with `20px` Gradient Underline), `24-32px` subtitle, Filled Black CTA with arrow; right `~60%` absolutely positioned Confetti Color Blocks (`40-200px`, `0px` radius)
- features: 3-column grid of `6px`-radius Paper cards (`2px`-radius chromatic Icon Container + `20px` `600` Obsidian heading + `16px` `400` Obsidian body)
- how_it_works: 3 steps (display-size Obsidian step number, title, description) in responsive flex flow
- testimonials: `6px`-radius Paper cards (`1px` Concrete border, `16px` `400` quote, `14px` `600` author, `14px` `400` Iron role)
- pricing: 3 tiers (tier name, display-size price, feature list, CTA; middle tier emphasized via Concrete border or shadow + Cotton Candy `recommended` highlight)
- faq: accordion (`16px` `600` question, `16px` `400` answer, `aria-expanded`)
- cta: full-width band with large display headline, subtitle, single Filled Black CTA, optional background confetti blocks
- footer: edge-to-edge `#101516` Carbon bg, `#ffffff` Paper text, `#1c372a` Deep Moss secondary surface, `64px` vertical padding, `14px` `400` links (Privacy, Terms, etc.), small wordmark
- extra: full-width `8-16px` Section Divider Bands (Pulse Green, Hot Pink, Solar Yellow, Mist) separating sections

## DO / DONT
- do: use `9999px` radius on buttons/tags/nav pills; let desktop hero headline reach `244px`; use `0px`-radius solid Confetti Color Blocks; use blue-tinted `--shadow-subtle` for focus rings/brand elevation; maintain `21:1` Obsidian-on-Paper/Concrete contrast floor; apply Cotton Candy `#ffb4ed` highlights in body copy; keep tracking strictly positive (`>=0.01em`)
- dont: never create chromatic filled CTAs (Obsidian only); never use shadows on flat sections (`1px` Concrete borders only); never set body text `<14px` or `>16px`; never use card/container radius `>6px`; never use >3 chromatic accents in a single composition; never replace blue-tinted focus/elevation shadow with neutral shadow; never set display headline `<56px` or use negative letter-spacing
