# THEME: Art Nouveau
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1890-1910 Art Nouveau; fluid lines, organic forms, floral motifs, nature-inspired, rounded flowing type, handmade, romantic, whiplash curves; illustration merges with typography; never corporate or geometric-minimal
- brand: coherent botanical/atelier/craft brand; romantic handcrafted English copy; real names/roles and 5-6 genuine FAQs; no lorem ipsum

## TOKENS
- light: --primary:#4A6741 (Moss Green); --secondary:#B8860B (Warm Gold); --bg-primary:#FFF8DC (Cream); --bg-secondary:#F4ECD3 (Aged Parchment); --text-primary:#4A1942 (Deep Plum); --text-secondary:#4A6741; --text-success:#3D5A34; --text-error:#A34E2A; --border-default:#D9C48E; --border-success:#3D5A34; --border-error:#A34E2A; accents --accent-gold:#B8860B, --accent-plum:#4A1942, --accent-terracotta:#C67A4B, --accent-sky:#87CEEB, --accent-rose:#C9A0A0, --accent-olive:#6B7B3A
- dark: @media (prefers-color-scheme: dark) + .dark (with explicit .light override); --primary:#D4A017 (pairs with #241020 deep plum btn text); --secondary:#C9A0A0; --bg-primary:#1F0D1C (Midnight Plum); --bg-secondary:#2C1330; --text-primary:#FFF8DC; --text-secondary:#C9A0A0; --text-success:#A3C293; --text-error:#E8A87C; --border-default:#5E3A5A; --border-success:#A3C293; --border-error:#E8A87C; brightened accents gold #D4A017, terracotta #E09A6B, sky #A8D8F0, rose #D9B3B3, olive #9DB36A, orchid-plum #B08BA8; deeper black-plum shadows
- shape: --radius-sm:10px; --radius-md:22px; --radius-lg:36px; --shadow-sm:0 4px 16px rgba(74,25,66,0.1); --shadow-md:0 10px 32px rgba(74,25,66,0.16); --spacing-gap:1rem; --spacing-section:clamp(4rem,8vw,6.5rem); --z-dropdown:10; --z-header:40; --z-modal:100; --z-toast:200; organic blobs 58% 42% 55% 45% / 52% 48% 60% 40%
- motion: --transition-fast:160ms; --transition-normal:320ms; --ease-standard:cubic-bezier(0.25,0.8,0.25,1); botanical-only parallax via data-parallax transform-only translateY <=40px, rAF-throttled + passive scroll, disabled under reduced motion

## TYPOGRAPHY & ICONS
- fonts: --font-base:'Cormorant Garamond',serif (400, 500, 600, 700 + italics) as sole typeface
- scale: body line-height:1.7; letter-spacing:0.03em; H1 clamp(2.75rem,6vw,4.5rem) weight 600; gold uppercase letter-spaced eyebrow kickers; hierarchy via weight & size only
- icons: Google Material Symbols Rounded (font-variation-settings fill); glyphs local_florist, eco, spa, format_quote, star, check, expand_more, dark_mode, light_mode, menu, close, mail, arrow_forward; inline <svg> allowed ONLY for decorative Art Nouveau ornaments (whiplash dividers, floral corners, botanical art, headline swash) with currentColor + aria-hidden="true" + focusable="false"

## COMPONENT OVERRIDES
- btn: pill (border-radius:999px), Cormorant Garamond 600; .btn-primary Moss+Cream (light) / Gold+#241020 (dark); .btn-secondary, .btn-ghost, .btn-danger (deepened terracotta); hover soft gold glow; 2px --secondary focus ring (3px offset)
- card: --bg-secondary, --radius-md, --shadow-sm, generous padding; hover translateY(-2px) + --shadow-md; :focus-within gold border highlight
- other: Tailwind Play CDN for layout/spacing + plain CSS component classes in style.css (NO @apply, NO BEM: .btn-primary, .accordion-item, .theme-toggle, .modal, .toast); whiplash-curve SVG dividers alternating mirrored orientations between sections; warm radial-gradient washes (cream->rose->gold light; plum->moss->orchid dark); localStorage key "theme" applied as first statement in script.js

## SECTIONS
- header: sticky (--z-header), hairline --border-default bottom; wordmark, anchor links (scroll-padding-top), .theme-toggle, mobile menu button opening dropdown at --z-dropdown
- hero: full-viewport; eyebrow kicker, Cormorant h1 with SVG gold swash underline on a key word, romantic copy, .btn-primary ("Begin the Journey") + .btn-ghost; radial washes + 2-3 organic blobs + data-parallax botanical SVG + floral corner ornaments on 2 corners
- features: heading + floral divider ornament; 3 .card items each with border-radius:50% gold-tinted Material Symbol medallion, title, copy
- how_it_works: 3 steps with border-radius:50% numbered medallions (moss/gold/terracotta rotation), title, copy, along flowing SVG vine/whiplash connector on desktop (hidden/reoriented mobile)
- testimonials: 3 quote cards; format_quote, italic Cormorant quote, 5 filled gold star icons, gold initial-letter medallion avatar, name + role
- pricing: 3 tiers; middle featured with gold border glow, desktop translateY elevation, organic "Most Loved" ribbon, .btn-primary (others .btn-secondary); CTAs open "Choose plan" modal (summary + email + confirm -> loading -> check -> auto-close + bottom-center .toast)
- faq: 5-6 questions in parchment-like card; <h3><button aria-expanded> one-open-at-a-time, 180deg rotating expand_more
- cta: full-width plum-to-moss gradient (light) / gold-washed plum (dark), organic blobs, floral corner ornaments, centered headline + single .btn-primary
- footer: whiplash SVG top divider; brand blurb, 2-3 link columns, newsletter .input-group (loading->success + toast), Material Symbol social links, repeated .theme-toggle, copyright

## DO / DONT
- do: use fill="currentColor"/stroke="currentColor" on all decorative SVGs for automatic dark retheming; set explicit .light or :not(.light) so user choice overrides OS
- dont: never use pure white or pure black (#FFF8DC / #1F0D1C); never use BEM or @apply; never use inline <svg> for functional icons; never add a second font family
