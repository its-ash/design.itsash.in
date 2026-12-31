# THEME: Tropicalismo Gastronômico Vibrante
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: vibrant, flavorful, authentic Brazilian food festival; colorful fresh food imagery, organic expressive type, fruit/vegetable UI shapes, "flavor" hover micro-interactions, ingredient-"layering" transitions
- brand: Tropicalismo Gastronômico Vibrante; all copy in English (authentic Brazilian dishes, chef testimonials, pass tiers, FAQs; zero lorem ipsum)

## TOKENS
- light: --primary:#CC5500 (burnt orange); --secondary:#32CD32 (lime green); --accent-yellow:#FFD700; --accent-red:#FF6347; --accent-teal:#40E0D0; --accent-purple:#8A2BE2; --accent-brown:#8B4513; --bg-primary:#fefefe or subtle warm cream (never pure #FFFFFF); --bg-secondary:#FFFFFF surface allowed; --text-primary, --text-secondary, --text-success, --text-error, --border-default, --border-error, --border-success
- dark: mandatory (@media prefers-color-scheme:dark + .dark class); #1c1208-family deep warm brown/near-black grounds; brighter orange --primary for contrast
- shape: --radius-sm:6px; --radius-md:10px; --radius-lg:24px (organic fruit-like rounding); --shadow-sm; --shadow-md:0 4px 10px rgba(0,0,0,0.1); --spacing-gap; --z-dropdown, --z-modal, --z-toast
- motion: --transition-fast:0.3s ease; --transition-normal:0.6s ease-in-out; --ease-standard; wrap decorative motion in prefers-reduced-motion:no-preference

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; --font-display:Pacifico (hero & section titles); --font-base:Poppins or Inter (body)
- scale: expressive Pacifico display headings + Poppins/Inter body; BEM naming (.hero__title, .card--featured, .pricing__tier) + utility classes (.btn, .card, .input-group, .section)
- icons: Google Material Symbols only (dark_mode, light_mode); no inline SVGs, local icon files, or emoji icons

## COMPONENT OVERRIDES
- btn: --primary white-text CTA; .btn-secondary (--secondary lime green); .btn-danger (--accent-red tomato red, distinct in both modes); "flavor" hover = brightness shift + --accent-yellow --shadow-md glow; active = scale(0.97)
- card: --bg-secondary surface, --radius-lg (24px) fruit corners, subtle border + --shadow-sm; CSS-only .fruit-shape-element pseudo-elements (--accent-yellow/--accent-teal); "flavor" hover = translateY(-2px) + elevation shift
- other: ingredient-"layering" staggered fade/slide-up section entrances via IntersectionObserver toggling .visible (CSS-only); FAQ search & newsletter .input-group fields; optional FAQ/chef modal with --transition-normal

## SECTIONS
- header: nav links + visible Material Symbols theme toggle (dark_mode/light_mode)
- hero: full-viewport; --primary to --accent-teal gradient or .food-image-hero photography (placeholder URLs + descriptive alt), Pacifico headline, dual CTAs
- features: 3 dish/festival highlight cards with .fruit-shape-element accents
- how_it_works: 3 step cards
- testimonials: authentic Brazilian chef/attendee quote cards
- pricing: 3 tiers; middle tier featured (elevated, --accent-yellow badge)
- faq: accessible accordion (<details>/<summary> or ARIA) + optional search/answer modal
- cta: final CTA section with newsletter signup
- footer: columns (About, Event Info, Contact, Social), <address>, copyright, newsletter signup, theme toggle

## DO / DONT
- do: warm cream/#fefefe light page ground; generous --radius-lg (24px); consistent BEM naming; authentic English Brazilian festival copy
- dont: pure #FFFFFF page background; inline SVGs, local icon files, or emoji as icons; lorem ipsum or heavy JS animation libraries
