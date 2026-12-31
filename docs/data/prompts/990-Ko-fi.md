# THEME: Ko-fi Indie Cafe Sticker Book
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: warm indie cafe chalkboard on cream paper; chunky rounded pill shapes, sticker-book `2-3px` solid black outlines instead of drop shadows, soft periwinkle blue as sole chromatic accent
- brand: fictional brand, product, and copy; NEVER use "Ko-fi", its logo, trademarks, or product names

## TOKENS
- light: `--color-oat-cream: #e9dfd2` (`--secondary`, feature cards, warm fills, tags); `--color-morning-fog: #e5e7eb` (`--bg-primary` canvas, dividers); `--color-ink-black: #202020` (`--text-primary`, dark buttons, icons); `--color-sticker-black: #000000` (`--border-default`, heavy card/image/logo borders); `--color-paper-white: #fefefe` (elevated cards, inputs, text on dark buttons); `--color-kofi-blue: #aac9f7` (primary CTA fill, highlight wash, decorative bands, input focus border); `--color-cobalt-pop: #72a4f2` (`--primary`, primary CTA hover/pressed); `--text-secondary: #5a5a5a`; `--text-success: #2e7d32`; `--text-error: #c62828`; `--bg-secondary: var(--color-oat-cream)`; `--border-error: var(--color-text-error)`; `--border-success: var(--color-text-success)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; warm dark gray canvas `#1a1a1a`, card surfaces `#2a2a2a`, text `#f5f5f5`, borders `#f5f5f5`, retain `#aac9f7` accent with adjusted contrast
- shape: base `4px`; `--spacing-4/8/12/16/20/24/28/32/40/80/96/128`; max-width `1200px`; section gap `64px`; card padding `28px`; element gap `20px`; radii: `--radius-sm: 16px`, `--radius-md: 24px` (oat card), `--radius-lg: 40px` (sticker card/photo), `--radius-pill: 9999px`; zero card/button/image shadows (`--shadow-sm/md` for focus rings only); `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms ease`, `--transition-normal: 250ms ease`, `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; card hover `translateY(-2px)`; btn active `scale(0.97)`

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Google Fonts `Bowlby One` (substituting `bogue-black`, weight `400`); `--font-base`: Google Fonts `DM Sans` (weights `400`, `600`)
- scale: `--text-caption` (`14px`/`1.43`), `--text-body` (`16px`/`1.5`), `--text-subheading` (`20px`/`1.4`), `--text-heading-sm` (`24px`/`1.33`), `--text-heading` (`30px`/`1.2`), `--text-display` (`60px`/`1.0`), `--text-display-lg` (`72px`/`1.0`)
- icons: Google Material Symbols (`<link>`) default; Font Awesome 6 Free CDN allowed ONLY if a specific glyph (e.g., coffee-cup/brands) is required; zero inline SVGs or local files

## COMPONENT OVERRIDES
- btn: `9999px` pill; Primary Blue (`#aac9f7` fill, `#202020` text, `DM Sans` `16px` weight 600, `20px 20-28px` padding, hover/pressed `#72a4f2`); Dark Pill (`#202020` fill, `#ffffff` text, `20px` padding, `14-16px` weight 600, nav CTA); Outline Learn More (`#202020` text on white card, `20px` padding, no border)
- card: Sticker Card (white `#fefefe`, `40px` radius, `2-3px` solid `#000000` border, no shadow, full-bleed `40px`-radius photo above info); Oat Feature Card (`#e9dfd2`, `24px` radius, `40-80px` padding, `Bowlby One` heading, `DM Sans` body, outline pill btn, nested inside white card frame)
- other: Pill Input (white, `9999px` radius, `28px` horizontal padding, `2px` `#000000` border, `DM Sans` `16px` placeholder, focus border `#aac9f7`); Category Tag Pill (white, `9999px` radius, `20px` horizontal padding, `20px` leading icon, `16px` `#202020`, active `2px` `#202020` border); Section Headline Block (centered `Bowlby One` `60px` `1.0` leading + `DM Sans` `20px` subheading, `40-64px` bottom margin)

## SECTIONS
- header: transparent over canvas (`16-20px` vertical padding, no bg bar); left `Bowlby One` fictional wordmark + coffee-cup icon; `DM Sans` `16px` weight 400 nav links; right `#202020` dark pill CTA
- hero: centered `Bowlby One` display headline (`60-72px`), `DM Sans` subtitle, single `#aac9f7` blue pill CTA, hand-drawn mascot-style illustration below with `#aac9f7` accents
- features: 3 Sticker Cards in 3-column grid (collapse to 1-col `<768px`)
- how_it_works: 3 steps with icons and text
- testimonials: 3-up creator showcase grid of sticker-bordered (`2-3px` `#000000`, `40px` radius) photo cards
- pricing: 3 tiers
- faq: accordion-style questions
- cta: centered headline + `#aac9f7` blue pill button
- footer: secondary links, logo, social icons

## DO / DONT
- do: replace drop shadows with `2-3px` solid `#000000` sticker borders; use `9999px` pill radius on buttons/inputs/tags; keep `#aac9f7`/`#72a4f2` periwinkle blue as sole chromatic accent; pair `Bowlby One` display (`1.0` leading) with `DM Sans` UI; collapse multi-column grids to 1-col `<768px`
- dont: never add drop shadows to cards, buttons, or images (`--shadow-sm/md` for focus rings only); never add a background bar to top nav; never use real "Ko-fi" branding or inline SVGs
