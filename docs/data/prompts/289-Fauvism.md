# THEME: Fauvism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Les Fauves (1904-1908: Matisse's *Woman with a Hat*, Derain's Collioure harbor, Vlaminck); wild, non-naturalistic, saturated color fields "straight from the tube", thick brushstroke borders, zero-blur hard offset shadows, arbitrary clashing hues, punchy expressive motion
- brand: Art & Illustration category; invent one coherent fictional product (e.g., illustration studio, art print shop, creative learning platform) with complete English copy; no lorem ipsum

## TOKENS
- light: `--bg-primary`: `#fff8ee` (warm cream); `--bg-secondary`/`--surface-2`: `#ffe9d1` (peach); `--surface`: `#fefefe` (exception over `#ffffff`); `--text-primary`: `#1a1a1a`; `--text-secondary`: `#5c4a3a`; `--primary`: `#ff5e1a` (hot orange); `--secondary`: `#1c3fab` (cobalt); `--viridian`: `#00a878`; `--magenta`: `#d6146b`; `--cobalt`: `#1c3fab`; `--text-success`: `#00714f` (darkened viridian); `--text-error`: `#b0105a` (darkened magenta); `--border-default`: `#1a1a1a`; `--border-success`: `#00a878`; `--border-error`: `#d6146b`; `--footer-bg`: `#1a1a1a`; `--footer-text`: `#fff8ee`; `--clash-gradient`: `linear-gradient(105deg, #ff5e1a 0%, #d6146b 45%, #1c3fab 100%)`
- dark: `.dark` + guarded `@media (prefers-color-scheme: dark)` (`localStorage` key `fauvism-theme`); `--bg-primary`: `#1b120a` (deep burnt umber); `--bg-secondary`: `#2a1a10`; `--surface`: `#241811`; `--surface-2`: `#3a2415`; `--text-primary`: `#fff8ee`; `--text-secondary`: `#d9c4ab`; `--primary`: `#ff5e1a`; `--secondary`: `#8aa3ff`; `--cobalt`: `#1c3fab`; `--viridian`: `#00a878`; `--magenta`: `#d6146b`; `--text-success`: `#2fd6a0`; `--text-error`: `#ff6fa5`; `--border-default`: `#fff8ee`; `--border-success`: `#0ac48b`; `--border-error`: `#ff4d92`; `--shadow-sm`: `3px 3px 0 #ff4d92`; `--shadow-md`: `6px 6px 0 #8aa3ff`; `--footer-bg`: `#0f0a06`; `--footer-text`: `#fff8ee`
- pairings: `#1a1a1a` text on `--primary` (`#ff5e1a`), `--bg-secondary`/`--surface-2` (`#ffe9d1`), `--viridian` (`#00a878`), light `--bg-primary` (`#fff8ee`); `#fff8ee` cream text on `--cobalt` (`#1c3fab`), `--magenta` (`#d6146b`), dark `--bg-primary` (`#1b120a`)
- shape: `--radius-sm: 4px`; `--radius-md: 12px`; `--radius-lg: 24px`; `--radius-pill: 999px`; `--shadow-sm`: `3px 3px 0 var(--magenta)` (alias `--shadow-bold-sm`); `--shadow-md`: `6px 6px 0 var(--secondary)` (alias `--shadow-bold`); `--brushstroke-border`: `3px solid var(--border-default)`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--spacing-gap: var(--space-4)`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (springy); hover rotations (-1deg to 1deg)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-base`/`--font-display`: `'Fraunces', 'Playfair Display', Georgia, serif` (Fraunces 400-900 + italics; heavy weights for display)
- scale: `--text-xs: .75rem`, `--text-sm: .875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 3rem`, `--text-5xl: 4rem` + fluid `clamp()` display sizing
- icons: Google Material Symbols (Rounded); `dark_mode`, `light_mode`, `menu`, `brush`, `palette`, `auto_awesome`, `format_quote`, `check`, `check_circle`, `error`, `expand_more`, `close`

## COMPONENT OVERRIDES
- btn: Fraunces 700, `--radius-md`, `--brushstroke-border`, `--surface-2`; hover swaps to `--viridian`+dark text (base) or `--magenta`+cream text+`--shadow-sm` (`.btn--primary`) with `translateY(-2px) rotate(-1deg)`; focus `3px solid var(--secondary)` offset 3px; `.btn--danger`/`.btn--error` magenta fill + cream text; `.btn--success` viridian fill + dark text
- card: `--surface`, `--brushstroke-border`, `--radius-lg`, `--shadow-md`, `--space-6` padding; hover `translateY(-2px) rotate(-0.5deg)` + larger hard offset shadow; `:focus-within` border -> `--secondary`
- other: BEM only (`.pricing-card--featured`, `.faq__item--open`) + `data-*` JS hooks; optional Tailwind Play CDN strictly for flex/spacing layout utilities (zero hardcoded hex); `.input-group` focus cobalt border + `--shadow-sm`, valid viridian + `check_circle`, invalid magenta + `error`, read-only dashed border; `.faq__item` `grid-template-rows: 0fr -> 1fr` + 180deg `expand_more`

## SECTIONS
- header: Sticky `--surface`, `--brushstroke-border` bottom, `--z-dropdown`; Fraunces 800 wordmark (one word `--primary`), nav links, `dark_mode`/`light_mode` toggle, compact `.btn--primary`, mobile `menu` panel
- hero: 2-col flex (`--bg-primary`); copy side has `.badge` pill, `<h1>` Fraunces 900 with one phrase highlighted in flat `--viridian` marker + `#1a1a1a` text (never gradient text), `.btn--primary` + `.btn--secondary`, trust line; visual side has CSS-only composition (`aria-hidden`) of 3-5 overlapping tilted flat shapes (rounded rect, circle, asymmetric blob) in orange/cobalt/viridian/magenta with `--brushstroke-border` + hard shadows (motion-safe float optional)
- features: Flat `--bg-secondary` band, kicker badge + `<h2>`, 3 `.card`s with 56px arbitrary flat icon tiles (orange, cobalt, viridian)
- how_it_works: Flat `--viridian` band with `#1a1a1a` text; 3 `--surface` step cards with brushstroke borders, cobalt `--shadow-md`, oversized Fraunces numeral tile, Material icon, dashed 3px connector on desktop
- testimonials: Flat `--cobalt` band with `#fff8ee` text; 3 `--surface` cards tilted alternately `rotate(-1deg)`/`rotate(1deg)` (straighten on hover), flat-color initials avatar circle, `format_quote`
- pricing: `--bg-primary`, 3 tiers; middle `.card--featured` uses 3px `--clash-gradient` frame, slight desktop scale-up, magenta `.badge` "Most popular" with cream text, `--shadow-md`, `.btn--primary` (others base `.btn`)
- faq: `--bg-secondary`, max-width ~760px centered, >=5 items
- cta: Full-bleed flat `--magenta` band, `#fff8ee` text, top/bottom `--brushstroke-border`; desktop flex row `.input` + `.btn--primary` (orange fill, `#1a1a1a` text clash)
- footer: `--footer-bg`, `--footer-text`, `--brushstroke-border` top; brand block + Material social buttons + 3 secondary link groups (3-4 links each) + "Back to top"

## DO / DONT
- do: Apply flat unmixed hues straight from the tube; enforce the color-pairing table in both modes; keep `--clash-gradient` limited to featured pricing frame and one hero shape
- dont: Use glassmorphism, blurred component shadows (blur allowed only on modal scrims), muted neutrals/pastels, thin hairline borders, gradient text, cream text on orange/viridian, dark text on cobalt/magenta, inline CSS/SVGs
