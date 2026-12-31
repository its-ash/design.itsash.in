# THEME: Laranja Queimado Premium
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Natural Elegance; Timeless Organic Modern; warm, earthy, natural, premium, elegant, autumnal, rich, sophisticated, organic, cozy
- brand: English user-facing copy only; authentic thematic content (no lorem ipsum)

## TOKENS
- light: --primary:#994C27 (Burnt Orange); --secondary:#224229 (Deep Forest Green); --bg-primary:#F5F5DC (Cream Beige default, never pure white); #fefefe only when near-white surface required; --accent-gold:#B8860B; --accent-brown:#5C4033; --accent-yellow:#F0E68C; --bg-secondary, --text-primary, --text-secondary, --text-success, --text-error, --border-default, --border-error, --border-success (dark-text-on-light-bg pairing)
- dark: deep forest green & dark brown backgrounds (#224229, #3B2A20); cream beige light text (#F5F5DC); preserve burnt orange (#994C27) & muted gold (#B8860B) accents (light-text-on-dark-bg pairing)
- shape: --radius-sm:6px; --radius-md:8px; --radius-lg:16px; --shadow-sm; --shadow-md:0 4px 10px rgba(0,0,0,0.1) (soft, diffused); --spacing-gap; --z-dropdown, --z-modal, --z-toast
- motion: --transition-fast:0.2s; --transition-normal:0.3s; --ease-standard:ease-in-out

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; --font-heading:'Playfair Display',serif; --font-body:'Open Sans',sans-serif
- scale: fluid sizing across mobile-first breakpoints; Playfair Display headings paired with Open Sans body
- icons: Google Material Symbols only (feature icons, social links, form/UI status); raw inline SVGs & local icon files forbidden

## COMPONENT OVERRIDES
- btn: primary uses --primary (#994C27) bg + cream (#F5F5DC) text; secondary uses outline with --primary border
- card: --bg-secondary or #fefefe surface, --radius-md (8px), subtle border, --shadow-sm diffused elevation; feature cards include Material Symbol icon; pricing card highlights recommended plan with distinct border/accent
- other: Flexbox-first layout with align-items:center default on flex containers (justify exceptions in CSS comment); soft cream-to-beige layered gradients for natural texture & light/depth feel (no external image deps)

## SECTIONS
- header: navigation bar with visible light/dark theme toggle
- hero: English headline + primary/secondary CTAs over soft layered cream-to-beige natural gradient backdrop
- features: 3 feature cards with Google Material Symbols icons & English descriptions
- how_it_works: 3-step organic workflow stacking vertically on small viewports
- testimonials: 3 customer testimonials with named authors
- pricing: 3 tiers with feature lists; recommended tier highlighted with distinct border/accent
- faq: 6+ English Q&As in animated accordion; optional FAQ contact/newsletter form
- cta: Final CTA section (may host newsletter/contact form)
- footer: secondary navigation links, Material Symbols social icon links, copyright line (may host newsletter/contact form)

## DO / DONT
- do: default light background to Cream Beige #F5F5DC; create organic texture via soft layered gradients without external images; map utility/class styles to theme CSS variables
- dont: use pure white as default page background; use raw inline SVGs or local icon files; omit dark-mode #224229/#3B2A20 + #F5F5DC pairings
