# THEME: Modern Gothic (Nocturne Atelier)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Contemporary Gothic Revival, Luxury & Editorial; moody, sophisticated, romantic, edgy, intricate, high-contrast, architectural; generous negative space, thin 1px rules, typographic ornaments (`❦`, `✦`, `❧`)
- brand: fictional house of couture and objects **Nocturne Atelier**; English copy; `https://picsum.photos/seed/<seed>/<w>/<h>.jpg` photos with `filter:contrast(1.2) grayscale(1)`

## TOKENS
- light: (`html.light` + `@media (prefers-color-scheme: light)` targeting `html:not(.dark)`, "Gothic Ivory" mandatory override despite dark-only source; `localStorage` key `nocturne-theme`, `<meta name="theme-color">` `#1A1A1A`/`#F5F5F5`; use `#fefefe` when white surface needed, never `#ffffff`) `--primary:#8B0000`; `--primary-hover:#6E0000`; `--secondary:#480048`; `--bg-primary:#F5F5F5`; `--bg-secondary:#EBEBEB`; `--text-primary:#1A1A1A`; `--text-secondary:#555555` (never Silver on light); `--text-success:#1E7A1E`; `--text-error:#8B0000`; `--border-default:rgba(26,26,26,0.3)`; `--border-strong:#1A1A1A`; `--border-error:#8B0000`; `--border-success:#1E7A1E`; `--shadow-sm:0 0 10px rgba(26,26,26,0.12)`; `--shadow-md:0 0 15px rgba(26,26,26,0.22)`
- dark: (DEFAULT "Onyx" theme) `--primary:#8B0000` (Blood Red); `--primary-hover:#A81818`; `--secondary:#480048` (Deep Purple); `--bg-primary:#1A1A1A` (Onyx Black); `--bg-secondary:#242424`; `--text-primary:#F5F5F5` (Off-White); `--text-secondary:#C0C0C0` (Silver); `--text-success:#3FA950`; `--text-error:#FF6B6B` (WCAG-AA red text on onyx); `--border-default:rgba(192,192,192,0.4)`; `--border-strong:#C0C0C0`; `--border-error:#FF6B6B`; `--border-success:#3FA950`; `--shadow-sm:0 0 10px rgba(192,192,192,0.15)`; `--shadow-md:0 0 15px rgba(192,192,192,0.3)`
- shape: sharp architectural lines: `--radius-sm:0`; `--radius-md:2px`; `--radius-lg:4px`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`; `.container` `width:min(100% - 3rem, 1200px); margin-inline:auto`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; ambient smoke `@keyframes fade-in-out` (`4s infinite alternate`, staggered delays on blurred radial-gradient pseudo-elements, `pointer-events:none`); IntersectionObserver `.reveal` -> `.is-visible`; `prefers-reduced-motion` disables smoke, scroll reveals, and decorative animations

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'UnifrakturMaguntia', cursive` (blackletter, `h1` and section `h2` titles only); `--font-heading:'Cormorant Garamond', serif` (incl. italics, editorial subheads/quotes/numerals); `--font-base:'Inter', sans-serif` (body/UI)
- scale: oversized display type with `text-shadow:0 0 5px var(--primary)` (decorative only, base color `--text-primary`); letterspaced uppercase microcopy; reusable section header: blackletter `h2`, thin 1px silver rule, `❦` ornament, Cormorant italic intro
- icons: Google Material Symbols (Outlined) (`dark_mode`, `light_mode`, `menu`, `close`, `keyboard_arrow_down`, `content_cut`, `diamond`, `auto_awesome`, `forum`, `check`, `expand_more`); exception: gothic arch/quatrefoil/thorn line-art texture allowed ONLY as embedded SVG data-URI or pure-CSS gradients in `style.css` (`background-blend-mode:overlay`, low opacity)

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--ghost`, `.btn--danger`; uppercase, `letter-spacing:0.08em`, `border-radius:var(--radius-sm)`; primary hover red-tinted glow; ghost hover `--shadow-md` silver glow
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, intricate double-frame via inset pseudo-element border; hover `translateY(-2px)` + `--shadow-md` + `--border-strong`; `:focus-within` `--primary` border; shimmer skeleton on hero photograph while loading
- other: framework-free custom CSS (do not load Tailwind); strict BEM; documented flex `align-items` exceptions (`stretch` on `.input-group` and pricing card bodies to pin CTAs, `flex-start` on desktop step columns)

## SECTIONS
- header: sticky translucent blurred `--bg-primary` + 1px silver bottom border at `--z-dropdown`; blackletter "Nocturne Atelier" + `❦`; nav links (Features, The Ritual, Testimonials, Membership, FAQ) with animated underline-grow; 44px theme toggle (`aria-pressed="true"` dark); `.btn--ghost` "Book a Consultation"; mobile `menu`/`close` `.nav--open` (`Esc` + click-outside close); `scroll-margin-top` on sections
- hero: `min-height:100svh` layered background: grayscale high-contrast picsum photo (shimmer skeleton while loading), gothic pattern (`background-blend-mode:overlay`), dark legibility gradient, 2 ambient smoke layers; centered column: Cormorant italic silver eyebrow ("Maison de Couture - Est. in Shadow"), blackletter `h1` "Where Darkness Becomes Elegance" (`text-shadow:0 0 5px var(--primary)`), editorial subhead, `.btn--primary` "Explore the Collection" + `.btn--ghost` "Book a Consultation", animated `keyboard_arrow_down` cue (`aria-hidden`)
- features: "The Craft" (3 cards): "Bespoke Construction" (`content_cut`), "Rare Materials" (`diamond`), "Timeless Silhouettes" (`auto_awesome`); icon in ornamented silver frame, Cormorant title, Inter body
- how_it_works: "The Ritual" (3 steps): I. The Consultation (`forum`), II. The Crafting (`content_cut`), III. The Reveal (`auto_awesome`); Cormorant Roman numerals; continuous 1px silver connecting line through markers; vertical mobile, 3 cols desktop
- testimonials: 3 cards; oversized low-opacity silver Cormorant quotation mark; italic Cormorant quote; square grayscale picsum avatar with 1px silver border; Inter semibold name + silver role (e.g. "Vivienne Cross, Creative Director at Obscura Magazine")
- pricing: "The Covenant" (3 tiers): The Novice `$89/mo` (`.btn--ghost`), The Devotee `$189/mo` (featured: `--primary` border, "Most Coveted" badge, elevated glow, slight scale, `.btn--primary`), The Sovereign `$449/mo` (`.btn--ghost`); `check` icon feature lists; distinct featured tier in both themes
- faq: 5 items (bespoke fittings, worldwide shipping, returns, materials & care, membership cancellation); `.faq-item__trigger` + rotating `expand_more` + CSS max-height/opacity panel
- cta: full-bleed band with smoke, gothic pattern, red ambient glow; blackletter `h2` "The Night Is Waiting"; email `.input-group` + `.btn--primary` "Request an Invitation" (validate -> loading -> success/error via `aria-live`); microcopy "One letter a month. No noise, only shadow."
- footer: brand block + tagline ("Crafted between shadow and silver.") + letterspaced uppercase text social links (no brand-logo icons); 3 columns: Atelier (About, Journal, Stockists, Careers), Client Care (Shipping, Returns, Size Guide, Contact), Legal (Privacy, Terms, Cookies); auto-updating copyright year

## DO / DONT
- do: use typographic ornaments (`❦`, `❧`, `✦`) for flourishes; apply `filter:contrast(1.2) grayscale(1)` to picsum photos; use `--text-error` (`#FF6B6B`) for red text on onyx
- dont: use `#8B0000` as text color on `#1A1A1A` onyx (fails WCAG); use Silver `#C0C0C0` as text in light mode (use `#555555`); use UnifrakturMaguntia for body text; load Tailwind or raw inline `<svg>` icons; use `#ffffff`
