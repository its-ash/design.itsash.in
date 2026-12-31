# THEME: Biennale Yellow
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2010s Dutch-editorial art biennale poster aesthetic; warm parchment, solar yellow, deep indigo ink, serif display, sun-glow gradients, thick ink rules, zero decorative clutter
- brand: Cohesive fictional art biennale identity (invented name, edition number, dates, city) in cultural-institution English; hand-authored CSS in `style.css` (tokens, base, layout, components, sections, utilities); zero raster images

## TOKENS
- light: `--bg-primary:#E9E5DB` (Paper); `--bg-secondary:#F4F1E7` (lifted parchment); `--text-primary:#1B2566` (Ink); `--text-secondary:rgba(27,37,102,0.72)`; `--primary:#F1EE2E` (Sun, sole decorative accent); `--secondary:#F0DA7C` (Haze, sun-glow gradients ONLY); `--accent` alias `--primary`; `--text-success:#2E6B52`; `--border-success:#2E6B52`; `--text-error:#B24527` (darkened Ember); `--border-error:#E26B4A` (Ember, error/danger ONLY); `--border-default:rgba(27,37,102,0.28)`; `--rule-ink:#1B2566`; `--color-on-accent:#1B2566` (constant on Sun); `--bg-invert:#1B2566`; `--text-invert:#E9E5DB`; pairing: Paper/parchment + Ink, Sun + Ink (never white or Paper on Sun)
- dark: overrides light-only source spec by inverting Paper/Ink under `@media (prefers-color-scheme: dark)` and `.dark`: `--bg-primary:#1B2566`; `--bg-secondary:#232E78` (lifted indigo); `--text-primary:#E9E5DB`; `--text-secondary:rgba(233,229,219,0.72)`; `--primary:#F1EE2E` (unchanged); `--secondary:#F0DA7C` (unchanged); `--text-success:#7FC9A6`; `--border-success:#7FC9A6`; `--text-error:#F09A7E`; `--border-error:#E8805F`; `--border-default:rgba(233,229,219,0.28)`; `--rule-ink:#E9E5DB`; `--color-on-accent:#1B2566`; `--bg-invert:#E9E5DB`; `--text-invert:#1B2566`; deepened black-alpha `--shadow-md`
- shape: `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:4px`; signature `3px solid var(--rule-ink)` ink rules; `--shadow-sm:0 1px 2px rgba(27,37,102,0.08)`; `--shadow-md:0 8px 24px rgba(27,37,102,0.14)`; `--spacing-gap:1.5rem`; `--space-section:clamp(4rem,8vw,7rem)`; max-width `72rem`, `padding-inline:clamp(1rem,4vw,2rem)`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:200ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.2,0,0.15,1)`; nav/footer Sun underline sweep (`::after`, `scaleX 0->1`, 3px); `prefers-reduced-motion: reduce` disables transforms/animations, keeps color/opacity

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Instrument Serif'` (400 + italic only; hierarchy via size, tracking, roman/italic mixing, never faux weights); `--font-base:'Archivo'` (400/500/600/700; 600 uppercase tracked `0.08em-0.14em` for buttons, eyebrows, nav, attributions)
- scale: hero `clamp(2.75rem,7vw,6rem)` lh ~1.0; section titles `clamp(2rem,4vw,3.25rem)`; eyebrows `0.75rem` uppercase; body `1rem-1.125rem` lh `1.6`
- icons: Google Material Symbols Outlined only (zero inline SVGs or local files); glyphs: `dark_mode`/`light_mode`, `menu`/`close`, `calendar_month`, `location_on`, `format_quote`, `check`, `expand_more`, `progress_activity`, `check_circle`, `error`

## COMPONENT OVERRIDES
- btn: Archivo 600 uppercase (`0.08em`); `.btn--primary` Sun bg + `--color-on-accent` (hover `brightness(0.95)`, `translateY(-1px)`, `--shadow-sm`); `.btn--secondary` transparent + 2px `--rule-ink` border + `--text-primary` (hover inverts via `--bg-invert`/`--text-invert`); `.btn--danger` `#B24527` bg + Paper text; focus `outline:3px solid var(--rule-ink); outline-offset:2px`; active `scale(0.97)`; `.is-loading` rotating `progress_activity` (800ms linear infinite)
- card: `--bg-secondary`, 1px `--border-default`, signature `border-top:3px solid var(--rule-ink)`, padding `clamp(1.5rem,3vw,2rem)`; hover `translateY(-2px)` + `--shadow-md`; focus-within highlights border (Sun rule/ring); `.card--skeleton` 1.4s sweeping gradient shimmer; `.card--empty` Material icon + guidance text
- other: `.input-group` defined in CSS for design-system reuse (no form rendered on page) with reserved `.input-error` min-height and `check_circle`/`error` icons; no modals rendered (`--z-modal`/`--z-toast` reserved); CSS-only `::before`/`::after` Sun-glow radial gradients (`radial-gradient(circle at 0% 0%, var(--secondary), transparent 60%)` + ~14-20% glow yellow layer, `pointer-events:none`); solar-yellow marker highlights (`box-decoration-break:clone`)

## SECTIONS
- header: sticky Paper bg, `border-bottom:3px solid var(--rule-ink)`; typographic wordmark (Instrument Serif italic + Sun square); uppercase Archivo nav links with Sun underline sweep; `dark_mode`/`light_mode` toggle; primary CTA; mobile `menu`/`close` drawer
- hero: top-corner sun-glow gradients (`::before`/`::after`); uppercase Archivo eyebrow (dates, city, edition with `calendar_month`, `location_on`); oversized Instrument Serif roman+italic `h1` with Sun marker highlight on one key word; `--text-secondary` copy; `.btn--primary` "Get Tickets" + `.btn--secondary` "View Programme"; optional CSS-only radial-gradient sun disc
- features: 3 `.card` row->col; Material icon inside small Sun square tile (`--color-on-accent`), Instrument Serif title, Archivo body
- how_it_works: 3 flex columns separated by ink rules; giant Instrument Serif `01 / 02 / 03` numerals (one Sun marker highlight); uppercase Archivo titles + descriptions
- testimonials: 3 `.card` pull-quotes in Instrument Serif italic + `format_quote`; uppercase Archivo `--text-secondary` attributions; typographic monogram tiles (Instrument Serif initial on Sun square, no photos)
- pricing: 3 equal-height `.card` tiers; uppercase name, large Instrument Serif price, `check` list, `.btn`; middle `.card--featured` full Sun surface + `--color-on-accent` text + "Featured" badge (Ink bg, Sun text)
- faq: custom ARIA accordion (`<button aria-expanded aria-controls>` + `role="region"`), Archivo 600 question + `expand_more` (180deg rotation), CSS `grid-template-rows:0fr->1fr` transition, `--border-default` hairline dividers
- cta: full-width Sun band (`--primary` bg, `--color-on-accent` text) + corner sun-glow gradients; huge Instrument Serif headline with italic word; Archivo subcopy; inverted primary button (Ink bg, Sun text) + `.btn--secondary` with `--rule-ink`-on-Sun border
- footer: `border-top:3px solid var(--rule-ink)` + corner sun-glow; multi-column `<nav>` groups with uppercase Archivo headings and Sun underline sweep; `--text-secondary` fine print/credits; optional Material icon social buttons

## DO / DONT
- do: reserve Sun `#F1EE2E` as sole decorative accent, Haze `#F0DA7C` strictly for sun-glow gradients, Ember `#E26B4A` strictly for error/danger; build sun-glows via `::before`/`::after`; pair Sun strictly with Ink text
- dont: add raster images, inline SVGs, or extra decorative colors; apply faux weights to Instrument Serif; pair Sun with white or Paper text; render forms or modals on this page
