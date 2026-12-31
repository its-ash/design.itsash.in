# THEME: Rococo Romantic Narrative
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial; 18th-century ornate luxury, rococo, romantic, pastel, gold, floral, cherub-like curls, dreamy, whimsical, soft ethereal glow.
- brand: Invent one coherent fictional luxury brand (e.g. romantic fragrance atelier or couture maison) with polished English editorial copy; no lorem ipsum, no image placeholders.

## TOKENS
- light: "Sunlit Salon" (default): `--primary: #EBC97A` (gilded gold; fills, borders, ornaments, large display only); `--gold-deep: #8A6830` (mandatory for small gold text/links on light bg); `--secondary: #FADADD` (pale pink); `--bg-primary: #FDF6F0` (warm cream; never `#ffffff`, `#fefefe` max if near-white needed); `--bg-secondary: #FBEEE6` (blush card surface); `--text-primary: #6B4C40` (warm cocoa); `--text-secondary: #8F6F5F`; `--text-success: #4C7A5A`; `--text-error: #B0524A`; `--border-default: #E9D5C3`; `--border-success: #4C7A5A`; `--border-error: #B0524A`; pastel washes `--pastel-pink: #FADADD`, `--pastel-blue: #C6E2FF`, `--pastel-mint: #D0F0C0`.
- dark: "Midnight Salon" (mandatory override of source dark-mode "No" flag): `--bg-primary: #241A14`; `--bg-secondary: #2E211A`; `--text-primary: #F7ECE1` (ivory candlelight); `--text-secondary: #CBB49F`; `--primary: #EBC97A`; `--gold-deep: #EBC97A`; `--secondary: #E9B7C3`; dimmed pastels `#E9B7C3` / `#9FC4E8` / `#A8D8B8`; `--text-success: #9FD4AE`; `--text-error: #E5A19A`; `--border-default: #4A382C` (success/error borders adjusted to match); pastel surfaces keep `#6B4C40` text in both themes.
- shape: `--radius-sm: 6px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` (soft gold-tinted ambient shadows); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.25, 0.8, 0.25, 1)`; gentle ethereal glow pulses and gold shimmer sweeps (disabled under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Great Vibes', cursive` (display headings only: hero title, section titles, brand wordmark); `--font-base: 'Cormorant Garamond', serif` (all body copy, buttons, forms, FAQ answers).
- scale: hero display `clamp(3rem, 8vw, 6rem)`; section titles `clamp(2.25rem, 5vw, 3.5rem)`; body `>= 18px` with `line-height >= 1.7`; editorial luxury treatment with generous whitespace, hairline rules, and at least one drop cap or pull-quote moment.
- icons: Google Material Symbols (Rounded); signature glyphs: sun/moon toggle, scroll cue, medallion icons, star rating row, feature checks, rotating FAQ chevron, CTA success check.

## COMPONENT OVERRIDES
- btn: `.btn--primary` gold gradient fill with `#6B4C40` cocoa text; `.btn--secondary` blush fill or gold outline; `.btn--danger` dusty rose-red distinct in both themes; hover brightness/lift + gold shimmer sweep; focus ring via `--primary`/`--gold-deep`.
- card: `--bg-secondary` surface, `--border-default` hairline with subtle gilt edge, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + gold border glow; focus-within gold border highlight.
- other: `body` radial wash `radial-gradient(circle, #FDF6F0 0%, #FADADD 100%)` in light mode and deep umber to dusk rose radial in dark mode; pure-CSS Rococo ornamentation via pseudo-elements, double/triple gilt borders, `conic-gradient`/`linear-gradient` ribbons, `background-clip: text` gilded headings, cherub-like curls, rose motifs, corner flourishes; CSS gold-ringed initial medallions for avatars.

## SECTIONS
- header: sticky translucent cream bar; Great Vibes wordmark; anchor links with gold ribbon-underline hover; Material Symbol sun/moon theme toggle; collapsible mobile column menu.
- hero: near-full-viewport; Great Vibes headline; editorial subcopy; dual CTAs (`.btn--primary` + `.btn--secondary`); watercolor wash, layered radial ethereal glow, CSS gilt frame with corner flourishes; Material Symbol scroll cue.
- features: 3 cards; gold medallion Material Symbol, title, copy; rotated pastel accents (pink/blue/mint) on tinted medallions or top ribbons; hover lift and focus-within highlight.
- how_it_works: 3 steps; ornate gold Roman numerals (`I`, `II`, `III`) inside medallions; connected by flowing CSS gold-ribbon line (horizontal desktop, vertical mobile); icon + title + copy per step.
- testimonials: 3-to-1 column grid of quote cards; italic serif quote, CSS gold-ringed initial medallion, name + role; Material Symbol gold star row.
- pricing: 3 tiers; middle tier featured with gilt double border, "Most Cherished" ribbon badge, slight desktop scale-up; name, price, hairline divider, check-icon feature list, CTA; one pastel accent per tier.
- faq: 5-6 accordion items with rotating Material Symbol chevron and smooth CSS height transition.
- cta: full-bleed watercolor wash; Great Vibes headline; email capture form with gold check icon and `aria-live` confirmation copy; privacy microcopy.
- footer: brand blurb; secondary link columns (Maison, Craft, Care, Legal); Material Symbol social icons; copyright line; visible gold focus ring on links.

## DO / DONT
- do: Pair light backgrounds with cocoa-family text and dark backgrounds with ivory text; keep `#6B4C40` text on pastel surfaces in both themes; use `--gold-deep` (`#8A6830`) for small gold text/links on cream; craft all curls, roses, ribbons, frames, and initial medallions purely in CSS.
- dont: Never use `#ffffff` (use `#fefefe` max if near-white needed); never set small light-mode text in raw `#EBC97A`; never set long-form copy in Great Vibes; no external images, inline SVGs, local icon files, emoji, or neon glows.
