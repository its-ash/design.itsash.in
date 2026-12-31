# THEME: Passport Travel UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Travel; Adventurous, Official, Textured; official travel document aesthetic with matte paper grain, dashed stamp-ink borders, rotated rubber stamps, visa-sticker cards, barcode strips, worn edges, CSS passport booklet mockup; Tailwind CSS for structural layout only (mapped to CSS vars) + `style.css` tokens/components; light-first with mandatory Dark Mode (`localStorage` + `prefers-color-scheme`).
- brand: invented travel brand (e.g., "WANDERPASS"); realistic machine-stamped English copy.

## TOKENS
- light: default; `--primary: #FF7F50` (coral accent, large accents/borders/button fills paired with `#2D2D2D` text only, never body text on light); `--secondary: #1A237E` (official dark blue); `--bg-primary: #F5F2E9` (aged paper); `--bg-secondary: #fefefe` (paper white, never `#ffffff`); `--text-primary: #2D2D2D`; `--text-secondary: #5C5C54` (muted ink); `--text-success: #2E7D32`; `--text-error: #B71C1C` (stamp ink); `--border-default: #D9D3C3`; `--border-error: #B71C1C`; `--border-success: #2E7D32`; `--stamp-ink: #B71C1C`; `--stitch: rgba(183, 28, 28, 0.55)`.
- dark: `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-primary: #10132E`; `--bg-secondary: #1A1F4B`; `--text-primary: #F5F2E9`; `--text-secondary: #CFC9B8`; `--secondary: #9FA8DA`; `--stamp-ink: #E57373`; `--text-error: #E57373`; `--border-error: #E57373`; `--text-success: #81C784`; `--border-success: #81C784`; `--border-default: rgba(245,242,233,0.28)`; `--primary: #FF7F50` + `#2D2D2D` button text retained; re-tune paper grain and stamps for dark backgrounds.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (irregular worn edges + inset shadows); `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-header`, `--z-dropdown`, `--z-modal`, `--z-toast`; `.stamp-frame` dashed border via `--stamp-ink` (`1px dashed #B71C1C` light).
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard`; stamped "APPLICATION RECEIVED" animation on CTA submit; `prefers-reduced-motion` disables shimmer, stamp animations, and non-essential motion.

## TYPOGRAPHY & ICONS
- fonts: `'Courier Prime'` (Google Fonts `<link>`, weights 400, 700) bound to `--font-base`, monospace fallback.
- scale: machine-stamped official labels in uppercase with generous letter-spacing.
- icons: Google Material Symbols (`flight_takeoff`, `luggage`, `map`, `approval`, `verified`, `task_alt`, `check`, `close`, `expand_more`, `star`, `light_mode`, `dark_mode`, `progress_activity`); zero inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: primary `#FF7F50` fill + `#2D2D2D` text; secondary dashed stamp-border ghost; loading uses CSS spinner or rotating `progress_activity`; `.btn-danger` distinct in both themes.
- card: `--bg-secondary`, worn edges/dashed frames; visa-sticker & boarding-pass cards feature corner tabs, dashed frames, perforation dividers (dashed borders), and `repeating-linear-gradient` barcode strips.
- other: pure-CSS ink stamps (`double`/`dashed` borders, rotated `-6deg` to `8deg`, porous ink bleed via layered `radial-gradient` blotches + soft `box-shadow` blur, `--stamp-ink` token, text like "APPROVED"); matte paper grain via layered CSS gradients only; `.input-group` in Final CTA; optional `.modal` if implemented.

## SECTIONS
- header: sticky, aged paper bg, dashed bottom border, `--z-header`; wordmark (e.g., "WANDERPASS"), anchor links with `scroll-margin-top`, theme toggle (`light_mode`/`dark_mode`), compact CTA.
- hero: 2-col flex; Left: official eyebrow (e.g., "OFFICIAL TRAVEL DOCUMENT · Nº 0042"), H1, subcopy, primary CTA + dashed-border ghost CTA, trust strip; Right: pure-CSS passport booklet mockup (layered cover, offset stacked page edges, stitched spine with dashed borders, Material Symbol emblem, 1-2 rotated ink stamps, barcode strip).
- features: 3 visa-sticker cards with Material Symbol inside stamp circle, title, copy, small rotated corner stamp mark.
- how_it_works: 3 steps ("APPLICATION -> APPROVAL -> DEPARTURE") connected by dashed flight-path line (horizontal desktop, vertical with dashed connector mobile), step numbers inside stamp circles.
- testimonials: 3 passport-page quote cards (`figure`/`blockquote`/`cite`) with rotated "VERIFIED TRAVELER" stamp overlay, traveler name + route (e.g., "LIS -> TOK"), Material Symbol star rating + visible rating text.
- pricing: 3 boarding-pass-style tier cards with perforation divider and `repeating-linear-gradient` barcode; middle tier featured (elevated, distinct border, rotated "MOST POPULAR" stamp badge); check-icon feature lists; full button states.
- faq: `button` + `aria-expanded` + region accordion, CSS-animated expand, rotating chevron Material Symbol, dashed separators.
- cta: full-width `--secondary` (dark blue) banner with cream text, headline, email `.input-group`, submit switching to success state + stamped "APPLICATION RECEIVED" animation + `aria-live`.
- footer: secondary links (About, Destinations, Travel Guides, Privacy Policy, Terms, Contact), wordmark, copyright, decorative `aria-hidden="true"` MRZ strip (`<<<` fills).

## DO / DONT
- do: build passport booklet, stamps, barcodes, perforations, paper grain, and MRZ strip in pure CSS; pair color with text on stamps ("APPROVED", "VERIFIED TRAVELER") and visible text alongside star ratings; use Tailwind strictly for structural layout mapped to CSS vars.
- dont: use `#FF7F50` coral as small/body text on cream/light backgrounds, `#ffffff` pure white background, or inline SVGs/images.
