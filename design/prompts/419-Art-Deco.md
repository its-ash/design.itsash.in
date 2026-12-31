# THEME: Art Deco
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1920s-1930s Great Gatsby luxury; elegant, glamorous, symmetric, geometric, metallic; crisp lines, stepped/polygon clip-path geometry, subtle gold shimmer
- brand: invented Art Deco luxury brand; original English copy in glamorous Art Deco voice; real labels everywhere, no lorem ipsum

## TOKENS
- light: --primary:#D4AF37 (Gold Metallic); --secondary:#1B2838 (Deep Navy); --bg-primary:#FFFFF0 (Ivory); --bg-secondary:#F7E7CE (Champagne); --text-primary:#0A0A0A (Jet Black); --text-secondary:#1B2838; --border-default:#D4AF37; --text-success/--border-success:#046307 (Emerald); --text-error/--border-error:#9B111E (Ruby Red); --gold-gradient:linear-gradient(135deg,#B8860B,#D4AF37,#F7E7CE,#D4AF37,#B8860B); --gold-gradient-text for background-clip:text headlines
- dark: default on first visit if OS has no preference; @media (prefers-color-scheme: dark) + .dark; --bg-primary:#0A0A0A; --bg-secondary:#1B2838; --text-primary:#FFFFF0; --text-secondary:#C0C0C0 (Silver); --border-default:#D4AF37; brighten Emerald & Ruby Red for >=4.5:1 contrast
- shape: --radius-sm:0; --radius-md:2px; --radius-lg:4px (sharp corners; geometry via clip-path polygons); 2px solid #D4AF37 borders; --shadow-sm, --shadow-md soft black elevations; max-width ~1200px; --spacing-gap, --z-dropdown, --z-modal, --z-toast
- motion: --transition-fast:150ms; --transition-normal:400ms; --ease-standard; subtle background-position shimmer on gold gradient badges, dividers, featured border; scroll reveals via IntersectionObserver .is-visible

## TYPOGRAPHY & ICONS
- fonts: --font-display:'Poiret One',sans-serif; --font-heading:'Cinzel',serif (subheadings, eyebrows, deco numerals); --font-base:'Jost',sans-serif (body)
- scale: headings & labels text-transform:uppercase; letter-spacing:0.15em; body normal case with modest tracking
- icons: Google Material Symbols Outlined; glyphs dark_mode/light_mode, menu/close, format_quote, check, expand_more; zero inline <svg> anywhere (fan dividers, chevrons, sunbursts built via pure CSS clip-path, conic-gradient, repeating-linear-gradient)

## COMPONENT OVERRIDES
- btn: uppercase, letter-spacing:0.15em, sharp corners; .btn--primary --gold-gradient fill + Jet Black #0A0A0A text; .btn--secondary transparent + 2px gold border; .btn--danger Ruby Red distinct in both modes; gold focus ring
- card: --bg-secondary, 2px solid var(--border-default) or stepped clip-path deco frame, sharp corners, hover translateY(-2px) + elevation shift
- other: hand-authored layered CSS in style.css (@layer optional), no CSS framework; BEM everywhere (.btn--primary, .accordion, .modal, .is-open, .is-visible, .is-loading); "Book a Consultation" modal 400ms fade/scale; CSS-only chevrons (repeating-linear-gradient), sunbursts (conic-gradient), fans/stepped frames (clip-path)

## SECTIONS
- header: sticky; logo, anchor links (hover deco underline, scroll-margin-top), theme toggle, CTA button, mobile menu/close disclosure
- hero: CSS sunburst/chevron/stepped-frame deco; Poiret One display h1 (--gold-gradient-text accent), Cinzel eyebrow, Jost copy, dual CTAs
- features: 3 cards; gold Material Symbol inside diamond or stepped clip-path deco frame
- how_it_works: 3 steps with Cinzel deco numerals, titles, copy; CSS chevron/fan dividers
- testimonials: 3 cards; gold format_quote icon, gold monogram circle avatar with initials (no external images), name + role
- pricing: 3 tiers; middle featured with --gold-gradient border, shimmer, slight lift/scale, "Most Popular" badge in Champagne/Gold; CTAs trigger consultation modal
- faq: one-panel-open accordion, rotating chevron Material Symbol, 400ms height transition
- cta: Final CTA with newsletter .input-group (inline JS validation + success state) + "Book a Consultation" modal trigger
- footer: brand blurb, secondary link columns, social Material Symbol icons, copyright; chevron/fan dividers collapse gracefully on mobile

## DO / DONT
- do: pair gold/metallic fills only with Jet Black; Ivory/Champagne only with Jet Black or Deep Navy; Jet Black/Navy only with Ivory, Gold, or Silver; default OS-neutral first visit to dark
- dont: never use #ffffff (Ivory #FFFFF0 is lightest); never use inline <svg> (even for fan dividers); never use gold text on Ivory below 24px; never round corners beyond --radius-lg (4px)
