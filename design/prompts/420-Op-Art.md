# THEME: Op Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1960s Optical Art (Bridget Riley Movement in Squares, Victor Vasarely concentric targets); near-monochrome high-contrast vibration, repeating black/near-white stripes, concentric rings, graduated square grids; mechanical, hypnotic precision
- brand: coherent fictional brand (suggested: OPTIKA, precision pattern-design engine for the web); consistent across nav, hero, pricing, footer; English copy, no lorem ipsum

## TOKENS
- light: --bg-primary:#fefefe; --bg-secondary:#f0f0f0; --text-primary:#0a0a0a; --text-secondary:#4a4a4a; --primary:#0a0a0a; --secondary:#e10600 (sole chromatic accent: signal red); --text-error/--border-error:#e10600; --text-success/--border-success:#0f6b3f; --border-default:#0a0a0a (3px standard); --stripe-pattern (90deg repeating 6px #0a0a0a / 6px #fefefe); --stripe-pattern-tight (3px pitch); --concentric-pattern (repeating-radial 4px rings)
- dark: @media (prefers-color-scheme: dark) then .dark (wins over media); --bg-primary:#0a0a0a; --bg-secondary:#1c1c1c; --text-primary:#fefefe; --text-secondary:#b0b0b0; --primary:#fefefe; --secondary:#ff453a; --text-error/--border-error:#ff5147; --text-success/--border-success:#35d07f; --border-default:#fefefe; patterns & hard shadows invert (#fefefe ink on #0a0a0a)
- shape: --radius-sm/--radius-md/--radius-lg:0px (zero softness); --radius-pill:999px (badges only); --shadow-sm:0 0 0 transparent; --shadow-md:0 6px 0 #0a0a0a; --shadow-lg:0 10px 0 #0a0a0a (flip ink to #fefefe in dark); --spacing-gap:24px; --space-1..24; --z-nav:30; --z-dropdown:40; --z-modal:50; --z-toast:60
- motion: --transition-fast:120ms; --transition-normal:240ms; --ease-standard:steps(6,end) (mechanical stepped easing); prefers-reduced-motion disables motion AND replaces --stripe-pattern-tight vibrating fills with solid bands (photosensitivity safeguard)

## TYPOGRAPHY & ICONS
- fonts: --font-display:'Jost',Futura,sans-serif; --font-base:'Inter','Helvetica Neue',sans-serif; --font-mono:'Space Mono',monospace; --text-xs..--text-5xl scale
- scale: display headings --font-display uppercase, tight tracking; eyebrows & step numerals --font-mono uppercase, wide tracking; --space-16 mobile / --space-24 desktop section padding
- icons: Google Material Symbols Outlined; glyphs dark_mode/light_mode, format_quote, check, close, expand_more; zero raster images, zero inline <svg>

## COMPONENT OVERRIDES
- btn: 3px --border-default, --shadow-md, --font-base 700; hover solid inversion (--primary fill, --bg-primary text) + 6px border-image:var(--stripe-pattern) band; :focus-visible 3px --secondary outline (3px offset); .is-loading rotating hollow square spinner (3px border, --radius-lg); .btn--inverse, .btn--danger
- card: --bg-secondary or --bg-primary, 3px --border-default, --shadow-md, ::before 10px --stripe-pattern top band, overflow:hidden; hover translateY(-2px) + --shadow-lg; :focus-within border -> --secondary; variants --inverted, --tier, --quote
- other: Tailwind Play CDN (no config script) for layout/spacing utilities only + BEM in style.css (.card__title, .btn--primary, .faq__item, .is-*); "Plan details" modal with skeleton -> content; .toast at --z-toast; flex align-items:flex-start exception allowed only on footer link columns & pricing/feature card tops

## SECTIONS
- header: sticky (--z-nav); --font-display wordmark + CSS concentric-target mark; hover --primary underline; theme toggle; compact .btn--primary; bottom border-image:var(--stripe-pattern) 6; <details> disclosure <768px; skip link + scroll-padding-top
- hero: centered flex column; red .badge eyebrow, uppercase --font-display h1, --text-secondary copy, wrapping CTA row (.btn--primary + .btn); solid --bg-primary copy panel; decorative Riley Movement in Squares CSS graduated grid (aria-hidden="true") or layered repeating gradients
- features: mono eyebrow + h2 + lede; 3 .card items each with Material Symbol inside square tile backed by --concentric-pattern (Vasarely target)
- how_it_works: <ol> of 3 steps; giant outlined numeral (01/02/03, --font-display, text-stroke), Material Symbol, h3, copy; horizontal .steps__rule filled with --stripe-pattern (removed or verticalized on mobile)
- testimonials: 3 .card--quote cards; middle --inverted for rhythm; oversized format_quote, quote, black square .avatar (--radius-lg, white initials), name + role
- pricing: 3 .card--tier cards; middle --featured inverted fill + --shadow-lg + slight scale-up + red .badge "MOST POPULAR"; name, large price+period, check list + one close excluded item, .btn (.btn--inverse on featured) + "Plan details" modal trigger
- faq: 5-6 <details class="faq__item">/<summary> (no JS); 3px --border-default dividers; expand_more rotates 180deg on [open]
- cta: full-width inverted band (--primary fill, --bg-primary text) with top/bottom --stripe-pattern border-image; --font-display h2; email .input-group + .btn--inverse -> validate -> .is-loading -> .is-success + .toast
- footer: inverted band; brand + tagline, 3 link groups (Product, Company, Resources; flex-start allowed), dynamic JS copyright year + legal links, --secondary hover underline

## DO / DONT
- do: co-invert --primary fills with --bg-primary text; validate both light and dark modes; use #fefefe inside pattern gradients
- dont: never use #ffffff; never use stripe-fill hover behind text (fails contrast); never use Tailwind color or arbitrary hex utilities; never use radius > 0 outside --radius-pill badges or spinner --radius-lg
