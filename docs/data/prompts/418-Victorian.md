# THEME: Victorian
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1837-1901 Victorian era; ornate, elegant, intricate florals, calligraphy, vintage, steampunk-adjacent decorative, rich colors, historically detailed atmosphere
- brand: fictional Victorian atelier/bespoke workshop brand; elegant Victorian English copy; no lorem ipsum

## TOKENS
- light: --primary:#800020 (Deep Burgundy); --secondary:#C9A84C (Antique Gold); --accent:#004953 (Midnight Green); --bg-primary:#FFFFF0 (Ivory); --bg-secondary:#F7F0DE; --text-primary:#2A1A0A; --text-secondary:#6E5F4E (darkened Warm Taupe for AA; raw #8B7D6B decorative only); --text-success:#4E5D2A (darkened Sage); --text-error:#9B1C1C; --border-default:#C9A84C; --border-success:#8A9A5B; --border-error:#9B1C1C; accents --plum:#8E4585, --copper:#B87333, --sage:#8A9A5B, --taupe:#8B7D6B
- dark: @media (prefers-color-scheme: dark) + .dark; --bg-primary:#1B0E13; --bg-secondary:#2A161E; --text-primary:#FFFFF0; --text-secondary:#C9B48A; --primary:#9A1F3D; --secondary:#C9A84C; --accent:#1B6B77; --text-success:#A9C07A; --text-error:#E8A0A0; borders stay gold
- shape: --radius-sm:2px; --radius-md:4px; --radius-lg:8px (sharp frames; ornaments carry character); --shadow-sm:0 2px 8px rgba(42,26,10,0.08); --shadow-md:0 4px 20px rgba(201,168,76,0.2); --shadow-glow:0 0 0 1px rgba(201,168,76,0.35), 0 8px 32px rgba(201,168,76,0.45); --spacing-gap:1.5rem; --spacing-section:clamp(4rem,10vw,7.5rem); --z-dropdown:1000; --z-modal:2000; --z-toast:3000
- motion: --transition-fast:150ms; --transition-normal:300ms; --transition-reveal:500ms; --ease-standard:cubic-bezier(0.4,0,0.2,1); 500ms scroll reveal (opacity:0; translateY(24px) -> .is-visible via IntersectionObserver); gold-glow hover transitions

## TYPOGRAPHY & ICONS
- fonts: --font-base:'Playfair Display',Georgia,serif (400, 700, 900 + italics); --font-accent:'Great Vibes',cursive (400)
- scale: letter-spacing:0.05em on headings, labels, buttons; fluid clamp() sizing; Playfair 900 hero h1; Great Vibes eyebrows & wordmark
- icons: Google Material Symbols Rounded; glyphs keyboard_arrow_down, filter_vintage, dark_mode/light_mode, check_circle, error; inline <svg> forbidden in HTML; florals/corners/damask/dividers allowed only as SVG data URIs in style.css (background-image, border-image-source, ::before/::after)

## COMPONENT OVERRIDES
- btn: Playfair Display, letter-spacing:0.05em; .btn--primary burgundy fill + ivory text + gold border; .btn--secondary transparent + gold border + burgundy text (gold text in dark); hover brightness(1.08) + --shadow-glow; 2px gold focus ring; .is-loading CSS gold-ring spinner or animated Material Symbol; .btn--danger using --text-error tones
- card: --bg-secondary, 2px solid var(--border-default), ornate SVG data-URI corner frames, --shadow-sm; hover translateY(-2px) + --shadow-glow; equal height via align-items:stretch
- other: Tailwind utilities (or @layer/@apply) for layout/spacing + BEM for custom classes (.btn--primary, .card--featured, .input-group__error, .faq-item__summary); .section-divider gold gradient hairline + central flourish (SVG data URI or gold filter_vintage); .ornate-frame; section IDs #hero, #features, #how-it-works, #testimonials, #pricing, #faq, #cta

## SECTIONS
- header: sticky; Great Vibes wordmark; anchor links with gold underline-flourish hover; dark/light toggle; mobile hamburger -> slide-down panel at --z-dropdown
- hero: full-viewport flex-centered column; layered damask bg; inset ornate gold frame + floral corner ornaments; Great Vibes eyebrow, Playfair 900 clamp() h1, supporting copy, .btn--primary + .btn--secondary, keyboard_arrow_down scroll cue
- features: Great Vibes eyebrow + Playfair h2 + ornate divider; 3 cards each with Material Symbol in gold-bordered circular medallion, Playfair h3, copy
- how_it_works: 3 numbered ornate medallions (Midnight Green --accent) linked by gold hairline on desktop (hidden mobile); title + description
- testimonials: 3 quote cards with oversized decorative quotation marks, italic Playfair quotes, name + role
- pricing: 3 equal-height tiers; middle .card--featured with "Most Favoured" gold badge, stronger border, --shadow-glow, slight desktop scale; name, price, check-bulleted features, CTA
- faq: 5-6 themed questions in gold-bordered accordion panels; CSS animated expand/collapse; rotating gold plus/minus Material Symbol
- cta: full-width burgundy band with damask overlay + gold frame; Playfair headline, subcopy, email .input-group + gold submit button
- footer: Great Vibes wordmark + tagline; 2-3 secondary link columns; circular gold-bordered social Material Symbol buttons (aria-label); copyright bar with ornate top border

## DO / DONT
- do: keep damask opacity <=0.08 light / <=0.12 dark (richer on hero/cta); use #fefefe if near-white needed; verify AA contrast in both themes
- dont: never use #ffffff; never use gold #C9A84C as body text on ivory (borders, ornaments, large display accents, dark-bg text only); never place inline <svg> in HTML; never mix BEM with other conventions
