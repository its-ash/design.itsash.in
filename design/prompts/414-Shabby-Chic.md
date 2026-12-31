# THEME: Shabby Chic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: pastel, faded, vintage, romantic; 1980s-90s English Cottage Revival; cozy, gently distressed, never harsh or saturated; Light Mode is canonical, dark mode is a muted warm "candlelit cottage"
- brand: one coherent fictional hand-restored vintage homeware or cottage-lifestyle brand (e.g. "The Faded Rose"); English warm nostalgic copy; picsum image seeds allowed

## TOKENS
- light: `--primary:#E8C4C4` (Faded Rose); `--secondary:#C5D5C5` (Soft Sage); `--accent-blue:#A4B8C4` (Dusty Blue); `--accent-lavender:#D8D0E0`; `--accent-blush:#F5D5D5`; `--wood:#B8A898`; `--bg-primary:#FAF0E6` (Antique White); `--bg-secondary:#F0E6D6` (Warm Linen); `--bg-card:#FEFDFB` (use `#fefefe` only if neutral white unavoidable); `--text-primary:#6A5A5A`; `--text-secondary:#7A6A62`; `--text-on-primary:#4E3B3B`; `--text-success:#526F52`; `--text-error:#9C4F4F`; `--border-default:rgba(200,180,180,0.4)` (frames); `--border-strong:rgba(184,168,152,0.7)` (controls); `--border-error:rgba(156,79,79,0.6)`; `--border-success:rgba(82,111,82,0.6)`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`; `--bg-primary:#2B2422`; `--bg-secondary:#352D29`; `--bg-card:#3B322D`; `--text-primary:#F0E6D6`; `--text-secondary:#C6B7A6`; `--primary:#D9ACAC`; `--secondary:#A3BFA3`; `--accent-blue:#93AAB8`; `--text-on-primary:#2E211E`; `--text-success:#A8C4A8`; `--text-error:#E0A8A8`; `--border-default:rgba(232,196,196,0.22)`; `--border-strong:rgba(232,196,196,0.45)`; deeper shadows
- shape: `--radius-sm:4px`; `--radius-md:6px`; `--radius-lg:12px`; `--shadow-sm:0 2px 10px rgba(0,0,0,0.05)`; `--shadow-md:0 6px 18px rgba(0,0,0,0.08)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; thin `1px` borders, `6px` corners, inset vignette `inset 0 0 80px rgba(106,90,90,0.15)`, double-line frames (`border` + offset `outline`)
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; optional IntersectionObserver scroll reveals (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Lora` (`--font-base`, weights 300, 400, 500 + italics); optional `Cormorant Garamond` (`--font-display`, weights 300, 400) for hero and section headings
- scale: heading weights 300-400 with generous letter-spacing; fluid sizing across ~640/768/1024px
- icons: Google Material Symbols (Outlined, weight 300) only (`dark_mode`, `light_mode`, `menu`, `format_quote`); no inline SVGs, emoji icons, or local icon files

## COMPONENT OVERRIDES
- btn: Lora 400, `--radius-md`, `1px` border; `.btn--primary` (`--primary` fill, `--text-on-primary` text); `.btn--secondary` (Warm Linen fill, rose border); `.btn--ghost`; `.btn--danger` (muted dusty red, distinct in both themes); hover `brightness(1.05)` + `--shadow-sm`; focus `2px` `--accent-blue`/rose ring with `2px` offset
- card: `--bg-card`, `1px` `--border-default`, `--radius-md`, `--shadow-sm`; `:focus-within` shifts border to Faded Rose; wrapping rows use `flex: 1 1 260px`
- other: clean custom CSS (optional `@layer`) with BEM only (no utility frameworks); faded washes (`opacity: 0.7` overlays, `0.9` decorative elements, `saturate(0.8)` imagery); CSS distressed texture (`repeating-linear-gradient` + low-alpha `radial-gradient` speckles); floral `radial-gradient` overlays (`position: absolute; pointer-events: none; aria-hidden="true"`); bg photos `filter: blur(3px) saturate(0.8); transform: scale(1.05)` inside `overflow: hidden` + `0.7` pastel wash

## SECTIONS
- header: slim sticky bar; serif wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, small CTA; mobile `menu` drawer (`--z-dropdown`); skip link
- hero: 2-col desktop / stacked mobile; display-serif 300 headline, subcopy, primary + secondary CTA, small trust hint; floral CSS overlay, vignette, double-line frame, optional blurred image
- features: 3 `.card`s in wrapping flex row; pastel circular Material Symbol badge, title, copy
- how_it_works: 3 steps with serif numerals (`01`/`02`/`03`) in pastel badges connected by thin dashed CSS line (horizontal desktop, vertical mobile)
- testimonials: 3 cards; `format_quote` Material Symbol, italic Lora quote, CSS pastel initial-avatar or `saturate(0.8)` picsum portrait, Material Symbol stars
- pricing: 3 tiers; middle tier highlighted ("Most Loved" rose badge, `--border-strong` rose frame, double-line frame, vignette, slight elevation); serif price, check icon feature list, CTA
- faq: 5-6 in-theme Q&As; `<h3><button aria-expanded aria-controls>` + CSS-animated (`grid-template-rows: 0fr -> 1fr`) panel
- cta: full-bleed band with floral overlay, vignette, double-line frame; headline, short copy, inline email input + button + privacy microcopy, loading -> success + toast
- footer: brand blurb, secondary link columns (Shop / Company / Support), Material Symbol social icons, copyright; decorative layers `aria-hidden`

## DO / DONT
- do: darken text tokens (never lighten backgrounds) if any WCAG AA contrast pair fails in light/dark; keep BEM naming only
- dont: use `#000`, `#ffffff`, high saturation, external texture files, inline SVGs, emoji icons, or utility-framework classes
