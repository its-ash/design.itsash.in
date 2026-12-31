# THEME: Contemporary Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: luxury editorial, 2026+ visual journalism, digital culture & art magazine; multilayer overlapping composition, generous whitespace, magazine grids, hairline rules, ornamental frames, page-turn 3D motion, wine red & gold on paper canvas
- brand: invented magazine masthead in Playfair (e.g. "FOLIO" or "MERIDIAN"); all user-facing copy in original English (source spec was Portuguese); zero lorem ipsum

## TOKENS
- light: `--primary:#800000` (CTAs, rules, hover underlines, featured frames); `--secondary:#FFD700` (decorative accents); `--bg-primary:#FEFEFE` (never `#FFFFFF`); `--bg-secondary:#F5F5DC` (beige bands, cards); `--text-primary:#000000`; `--text-secondary:#333333`; `--text-success:#1E8C2E`; `--text-error:#C62828`; `--border-default:#E0E0E0`; `--border-error:#C62828`; `--border-success:#2ECC40`; `--accent-navy:#000080` (links, focus rings, numerals)
- dark: light mode is primary experience, dark also defined on `@media (prefers-color-scheme: dark)` & `[data-theme="dark"]`: `--bg-primary:#0D0D0D`; `--bg-secondary:#1B1B1B`; `--text-primary:#FEFEFE`; `--text-secondary:#C9C5B5`; `--text-success:#2ECC40`; `--text-error:#FF7A70`; `--border-default:#333333`; keep `--primary:#800000` (fills/borders with light text) & `--secondary:#FFD700`; never use `#000080` or `#800000` as text on dark surfaces (use gold, beige, or white); never use `#FFD700` as text on light surfaces
- shape: `--radius-sm:0`; `--radius-md:2px`; `--radius-lg:4px` (sharp printed-page corners); `--shadow-sm:0 1px 3px rgba(0,0,0,.08)`; `--shadow-md:0 10px 30px rgba(0,0,0,.14)`; hairline dividers `1px solid var(--border-default)`; `--spacing-gap:1.5rem`; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:200`
- motion: `--transition-fast:.25s ease-in-out`; `--transition-normal:.5s ease-in-out`; `--ease-standard:ease-in-out`; page-turn scroll reveal via CSS 3D `perspective` + `rotateY` on `.is-visible`; `prefers-reduced-motion` falls back to simple fades

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Playfair Display", Georgia, serif` (400/700/900 + italic); `--font-base:"Inter", Arial, sans-serif` (400/500/700)
- scale: body `line-height:1.7`; uppercase letter-spaced kickers; drop caps on article excerpts; oversized Playfair numerals for steps & prices; oversized Playfair quotation marks
- icons: Google Material Symbols (Outlined); sun/moon theme toggle, step icons, pricing check icons, rotating FAQ expand icon

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`#800000` fill, `#FEFEFE` text); `.btn--outline` (black border, transparent); `.btn--gold` (`#FFD700` fill, `#000000` text); `.btn--danger` for destructive links/actions (e.g. "Cancel subscription"); focus ring navy on light, gold on dark
- card: `--bg-secondary` or `#FEFEFE` surface, `1px solid var(--border-default)`; hover `translateY(-2px)` + shadow; article cards zoom image `scale(1.03)` in `overflow:hidden` frame + `#800000` underline reveal on headline; `:focus-within` highlights border in wine/gold
- other: mandatory spec classes `.magazine-cover`, `.article-layout-multilayer`, `.decorative-frame`

## SECTIONS
- header: sticky (`--bg-primary`, bottom `1px` border), Playfair masthead, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), sun/moon theme toggle, compact "Subscribe" `.btn--primary`
- hero: `.magazine-cover` full-viewport; oversized Playfair masthead/headline, issue number & date framed by hairline rules, deck subheading, layered `.article-layout-multilayer` imagery in `.decorative-frame`, two CTAs ("Subscribe" primary, "Read the Latest Issue" outline), subtle scroll cue, page-turn entrance on load
- features: section kicker + Playfair headline + one-line intro; 3 `.article-layout-multilayer` cards with `picsum.photos/seed/<seed>/<w>/<h>` imagery, kicker (CULTURE / ART / DESIGN), Playfair headline, drop-cap excerpt, byline + read time, "Read article" stretched link
- how_it_works: 3 steps (choose plan, receive weekly issue, unlock archive); oversized Playfair numerals (`01`/`02`/`03`) in gold or navy, one Material Symbol per step, title + description, connected by hairline rules
- testimonials: `--bg-secondary` beige band; 3 pull-quotes with oversized Playfair quote mark, italic serif quote, gold rule, critic/curator/reader attribution, hover lift or accent underline
- pricing: 3 editorial tiers (e.g. Reader free, Subscriber monthly, Collector annual); middle tier featured via wine border or `.decorative-frame`, gold "Most Popular" badge, slight elevation; Playfair price + period, Material check feature list, CTA button
- faq: 5-6 items (billing, delivery, cancellation, gifting, archive access), rotating Material expand icon, hairline separators; "Cancel subscription" styled with `.btn--danger` / error styling
- cta: full-width `#800000` (or black) band, light text, gold accents, Playfair headline, supporting line, `.input-group` email capture + submit
- footer: `border-top:1px solid var(--border-default)`; masthead repeat + tagline; columns for Magazine (About, Contact, Careers), Legal (Privacy, Terms), Social (Instagram, X, Pinterest); optional mini newsletter form; copyright

## DO / DONT
- do: preserve sharp `0`-`4px` corners, editorial whitespace, overlapping image/type layers, subtle `rotateY` page-turn reveals, and realistic English art/culture copy
- dont: never use `#FFFFFF` as a background (use `#FEFEFE`), never render `#FFD700` gold as text on light backgrounds, never render `#000080` or `#800000` as text on dark backgrounds, never include placeholder/lorem text
