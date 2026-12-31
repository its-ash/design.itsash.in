# THEME: Coquette
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: soft pastel, romantic, delicate florals, bows, lace, charming silhouettes, feminine, dainty, Valentine-like; blush pink, soft cream, dusty rose, pearl white, lavender, soft gold, baby blue, warm ivory; hairline borders (0.5-1px), feathered shadows, gentle pink gradients
- brand: single coherent fictional English brand across header, hero, CTA, footer (e.g. "Wrap your world in ribbon and rose"); no lorem ipsum

## TOKENS
- light: `--primary:#D4A0A0` (Dusty Rose); `--secondary:#D8C4E8` (Lavender); `--bg-primary:#FFF8F0` (Soft Cream); `--bg-secondary:#F8F0F0` (Pearl White); `--bg-accent:#FFD6E0` (Blush Pink); `--bg-ivory:#FFF5E6` (Warm Ivory); `--text-primary:#6A4A5A` (deep plum-mauve); `--text-secondary:#8A6474` (muted mauve); `--text-success:#5F7A6A` (muted sage); `--text-error:#B85C6C` (dusty raspberry); `--border-default:rgba(212,160,160,0.4)`; `--border-success`/`--border-error` matched; `--accent-gold:#D4C090`; `--accent-blue:#B8D8E8`; pairing: all light bgs pair with `#6A4A5A`; never `#ffffff` (page bg `#FFF8F0`, near-white max `#fefefe`)
- dark: "Midnight Coquette" (mandatory override despite theme marking Not Recommended); deep plum/mauve tones (no `#000000`): `--bg-primary:#2A1F26`; `--bg-secondary:#382B34`; `--bg-accent:#4A3540`; `--text-primary:#F8E8EE`; `--text-secondary:#C9AEBB`; borders `rgba(212,160,160,0.3)`; deep-plum glow shadows with faint blush rim; `localStorage` key `coquette-theme`
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:24px`; `--shadow-sm:0 2px 12px rgba(255,214,224,0.3)`; `--shadow-md:0 8px 28px rgba(212,160,160,0.28)` (feathered edges only); base surface `border:1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`; container `max-width:1140px`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; hero corner bows slow 6s floating animation; disable transforms/animations under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'Cormorant Garamond', serif` (300/400/500/600 + italics); `--font-accent:'Dancing Script', cursive` (400/500)
- scale: body `font-weight:300; letter-spacing:0.04em; line-height:1.7`; fluid `clamp()` headings; reserve `Dancing Script` for flourishes only (hero accent word, section eyebrows, badges, step numerals, quotation marks), never body copy or button labels
- icons: Google Material Symbols (Rounded) for all functional icons (`light_mode`/`dark_mode`, `progress_activity`, `local_florist`, `favorite`, `auto_awesome`, `star`, `check`, `error`, `expand_more`, social); exception: inline SVG or CSS-drawn elements allowed ONLY for bow/ribbon/floral/lace ornaments (`aria-hidden="true"`, `pointer-events:none`)

## COMPONENT OVERRIDES
- btn: Cormorant Garamond 500; primary = blush fill (`--bg-accent`) + deep plum text (`#6A4A5A`); `.btn-outline`, `.btn-ghost`, `.btn-danger` (dusty raspberry tint); hover `scale(1.02)` + blush glow `0 6px 20px rgba(255,214,224,0.55)`; focus-visible 2px dusty-rose outline, 3px offset; loading CSS spinner or animated `progress_activity` with fixed `min-width`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` blush glow; focus-within higher-alpha dusty rose border; empty state `local_florist` or `favorite`
- other: Tailwind Play CDN with `tailwind.config` mapped to CSS vars + `@layer components` in `style.css`; BEM classes (`block__element--modifier`); `.input-group` focus dusty-rose ring + blush tint, valid sage border + `check`, invalid raspberry border + `error`; `.accordion` first item open by default, `expand_more` rotates 180deg; no modal unless necessary (plum-tinted backdrop with blur if used)

## SECTIONS
- header: sticky; `Dancing Script` wordmark; anchor links (Features, How It Works, Testimonials, Pricing, FAQ); `light_mode`/`dark_mode` toggle; translucent blush `backdrop-blur` + hairline lace bottom border; mobile dropdown (`--z-dropdown`); `scroll-margin-top`
- hero: `min-height:90vh` centered flex column; `linear-gradient(160deg, #FFF8F0, #FFD6E0 55%, #F8F0F0)`; CSS floral overlay (layered radial-gradients <=8% opacity); scalloped lace edges top/bottom via repeating radial-gradient pseudo-elements; `Dancing Script` eyebrow; Cormorant H1 with 1 script/italic accent word; subcopy; `.btn-primary` + `.btn-outline`; 6s floating corner bows (SVG/CSS); trust row with `--accent-gold` Material Symbol stars
- features: 3 `.card`s (flex row->col); thin lace divider across card top; alternating icon-circle tints (blush, lavender, baby blue) holding `favorite`, `local_florist`, `auto_awesome`; Cormorant title + body
- how_it_works: 3 steps (`01`/`02`/`03` in `Dancing Script`) joined by dotted dusty-rose CSS connector line (hidden on mobile); Material Symbol in pearl circle + title + description
- testimonials: `--bg-ivory` band; 3 `.card`s with oversized `Dancing Script` quote mark, Cormorant italic quote, 5 `--accent-gold` `star` icons, CSS circle avatar with `Dancing Script` initial (no external images), name + role
- pricing: 3 `.card`s; middle tier featured (slight scale, blush gradient or 1.5px `--accent-gold` border, "Most Loved" `Dancing Script` badge + bow ornament, elevated shadow); large Cormorant price, sage `check` feature list, primary CTA on featured / outline on others
- faq: 5-6 themed Q&As in `.accordion` on pearl-white band with hairline borders; first item open by default
- cta: full-width blush-gradient band with top/bottom lace borders; bow ornament; `Dancing Script` headline; short line; inline email `.input-group` + `.btn-primary` (JS validation -> loading -> sage heart success or raspberry error via `aria-live`) + small privacy note
- footer: blush-tinted pearl bg + top lace border; brand wordmark + tagline; secondary link groups (Explore, Company, Support); Material Symbol social icons; copyright with heart icon; link hover animated dusty-rose underline offset

## DO / DONT
- do: pair light bgs with `#6A4A5A` and dark bgs with `#F8E8EE`; keep shadows feathered and low-opacity; craft lace/floral textures via CSS radial-gradients
- dont: put white text on blush or dusty-rose fills; use `#ffffff` or `#000000`; use `Dancing Script` for body copy or buttons; use inline SVGs for functional icons or invent a modal
