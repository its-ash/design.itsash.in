# THEME: Cottagecore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cottagecore / farmcore / countrycore (2018-present, peak 2020); "Anne with an E" & Cottagecore Tumblr moodboards; soft floral, gingham, pastoral palettes, mushrooms, wildflowers, baking, cottages, warm nostalgia, cozy, wholesome, slow-living; sun-warmed and handmade, never corporate
- brand: fictional slow-living seasonal subscription box `"Hearth & Hedgerow"` (seasonal baking kits, wildflower seeds, handcrafted goods); English copy in warm, unhurried, wholesome voice

## TOKENS
- light: default; `--bg-primary:#f6f0e3` (warm cream, never `#ffffff`); `--bg-secondary:#fffdf7`; `--bg-surface-strong:#ede2c8`; `--text-primary:#3f3423`; `--text-secondary:#6b5c3f`; `--primary:#7a8450` (sage, decorative/large UI only); `--primary-strong:#5a6636` (AA-safe sage for text/links/filled buttons); `--text-on-primary:#fffdf7`; `--secondary:#c1694f` (terracotta); `--secondary-strong:#9e4f38` (AA terracotta text); `--text-success:#3f6e4f`; `--border-success:#3f6e4f`; `--text-error:#9c3324`; `--border-error:#9c3324`; `--border-default:#b8a473`; `--gingham:rgba(122,132,80,0.16)`; `--focus-ring:rgba(90,102,54,0.25)`
- dark: `.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) }` + `localStorage` + nav sun/moon toggle; `--bg-primary:#211b10` (deep soil); `--bg-secondary:#2b2416` (weathered timber); `--bg-surface-strong:#3a3120`; `--text-primary:#f2ead6`; `--text-secondary:#cfc3a4`; `--primary:#a3b07a` (moonlit sage); `--primary-strong:#a3b07a`; `--text-on-primary:#26210f`; `--secondary:#c1694f`; `--secondary-strong:#d99377` (ember terracotta); `--text-success:#9cc5a5`; `--border-success:#9cc5a5`; `--text-error:#e89b8a`; `--border-error:#e89b8a`; `--border-default:#5a4d33`; `--gingham:rgba(163,176,122,0.10)`; `--focus-ring:rgba(163,176,122,0.28)`; `--shadow-sm:0 2px 5px rgba(0,0,0,0.35)`; `--shadow-md:0 6px 14px rgba(0,0,0,0.40)`; `--shadow-lg:0 12px 26px rgba(0,0,0,0.45)`
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:20px`; `--radius-pill:999px`; `--shadow-sm:0 2px 5px rgba(63,52,35,0.10)`; `--shadow-md:0 6px 14px rgba(63,52,35,0.14)`; `--shadow-lg:0 12px 26px rgba(63,52,35,0.16)` (warm-tinted); `--space-1:4px`..`--space-24:96px` (4/8/12/16/24/32/48/64/96); `--spacing-gap:24px`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`; `--gingham-check:repeating-linear-gradient(90deg,var(--gingham) 0 8px,transparent 8px 16px),repeating-linear-gradient(0deg,var(--gingham) 0 8px,transparent 8px 16px)`; `--stitch-border:2px dashed var(--border-default)`
- motion: `--transition-fast:150ms`; `--transition-normal:200ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--ease-entrance:cubic-bezier(0,0,0.2,1)`; `--ease-exit:cubic-bezier(0.4,0,1,1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Nunito',system-ui,sans-serif`; `--font-display:'Playfair Display','Lora',Georgia,serif` (headings); `--font-script:'Caveat',cursive` (handwritten accents)
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem` (fluid `clamp()` for H1)
- icons: Google Material Symbols (one consistent variant: Rounded or Outlined); `local_florist`, `grass`, `cottage`, `bakery_dining`, `volunteer_activism`, `shopping_basket`, `forest`, `coffee`, `favorite`, `check`, `expand_more`, `menu`, `close`, sun/moon toggle

## COMPONENT OVERRIDES
- btn: `.btn` uses `--bg-secondary`, `--stitch-border`, `--radius-pill`, `--shadow-sm`, Nunito 600; `.btn--primary` uses `--primary-strong` fill + `--text-on-primary` + `2px solid var(--primary-strong)`; `.btn--danger` berry-red via `--text-error`/`--border-error`; focus `outline:2px solid var(--primary); outline-offset:2px`
- card: `.card` uses `--bg-secondary`, `background-image:var(--gingham-check)`, `--stitch-border`, `--radius-lg`, `--shadow-md`, `--space-6` padding; hover `translateY(-2px)` + `--shadow-lg`; focus-within `--primary-strong` border; `.skeleton` shimmer (`--bg-surface-strong`); `.card--empty`
- other: `.badge` (`--bg-surface-strong`, `1px solid var(--border-default)`, `--radius-pill`); `.input` (`--bg-secondary`, `--stitch-border`, `--radius-md`, focus `--focus-ring`); `.field-error`; pure custom CSS w/ `@layer`-style section comments (tokens->base->components->sections->states)

## SECTIONS
- header: sticky `.nav` (`--bg-secondary` + `--gingham-check`, `border-bottom:var(--stitch-border)`); Caveat wordmark, anchor links, sun/moon toggle, `.btn--primary` CTA; <768px collapses to `menu` button opening gingham dropdown at `--z-dropdown`
- hero: centered flex col, `--space-24` rhythm, gingham panel + `--stitch-border`; `.badge` `"Handpacked in the countryside"`, Caveat eyebrow `"slow living, delivered by the season"`, Playfair H1 (`--text-4xl`..`--text-5xl`), Nunito lede (~60ch), `.btn--primary` `"Begin your season"` + `.btn` `"See what's inside"`, soft decorative `local_florist`/`grass`/`cottage` icons, fade/rise entrance (`--ease-entrance`)
- features: section header pattern (Caveat eyebrow + Playfair H2 + Nunito lede); 3 `.card`s (`flex:1 1 300px`): `bakery_dining` ("Seasonal baking kits"), `local_florist` ("Wildflower seed library"), `volunteer_activism` ("Handcrafted goods") inside stitched circular chips
- how_it_works: 3 steps in flex row connected on desktop by CSS pseudo-element dashed stitch line (`--border-default`), stacked on mobile; numbered stitched circles + `shopping_basket` ("Choose your box"), `forest` ("We gather the season"), `coffee` ("Slow down & enjoy")
- testimonials: 3 static quote `.card`s (no carousel); Playfair italic or Caveat quote, stitched circular CSS initials avatar (`--bg-surface-strong`), name + locale, 5 `favorite` hearts (`<span role="img" aria-label="Rated 5 out of 5">`)
- pricing: 3 `.card` tiers: `Seedling` ($24/season), `Hearth` ($42/season, `.card--featured` w/ solid 2px `--primary-strong` border, `"Most popular"` `.badge`, `--shadow-lg`, `.btn--primary`), `Homestead` ($68/season); `check` icons; accessible radio group if billing toggle added
- faq: 5-6 Q&As in stitched panel; `grid-template-rows: 0fr -> 1fr` w/ `--transition-normal`, rotating `expand_more`
- cta: full-width gingham + `--stitch-border` panel; Playfair H2, Caveat subline, email `.input-group` (validation -> `.is-loading` ~1.2s -> `.is-success` + `aria-live="polite"`)
- footer: gingham bg, stitched top border; Caveat wordmark + blurb, 3 link groups (Explore, Company, Support; underline on hover & focus), social stitched pill buttons w/ platform names (no brand SVGs), copyright + `"Made slowly"` tagline

## DO / DONT
- do: repeat `--gingham-check` (nav, hero panel, cards, CTA, footer) and `--stitch-border` consistently; use AA-safe `--primary-strong` for text/links/filled buttons and `--secondary-strong` for accent text
- dont: use `#ffffff` anywhere; use pure black shadows in light mode; use auto-rotating testimonial carousels, brand SVGs, or inline `<script>` blocks
