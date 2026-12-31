# THEME: Memphis Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Retro & Pop (1980s Postmodern); bold geometric shapes (triangles, squiggles, circles), bright clashing colors, playful patterns, dotted textures, asymmetric layouts, pure CSS decorative art (no images, no inline SVGs)
- brand: Invent a short, punchy fictional creative/design SaaS brand fitting 80s Memphis mood; real English copy

## TOKENS
- light: `--primary:#FF71CE` (Hot Pink); `--secondary:#6A7BB4` (Blue Purple); `--accent-yellow:#FFCE5C`; `--accent-teal:#86CCCA`; `--bg-primary:#FEF9F0` (warm cream, never `#ffffff`; `#fefefe` only if unavoidable); `--bg-secondary:#FFF6E5`; `--text-primary:#221E33`; `--text-secondary:#5A5470`; `--text-success:#0E8A5F`; `--text-error:#D6304C`; `--border-default:#221E33` (2px solid bold outlines); `--border-error`; `--border-success`; accent fills (yellow/pink/teal) always carry `--text-primary` in light mode; verify 4.5:1 body / 3:1 display
- dark: `--bg-primary:#171233`; `--bg-secondary:#241E52`; `--text-primary:#FEF9F0`; `--text-secondary:#B8B0D9`; `--secondary:#9DB1F0` (lightened); `--text-success:#4ADE9C`; `--text-error:#FF6B81`; `--border-default:#FEF9F0`; switch `mix-blend-mode` per theme (`multiply` light, `screen` dark)
- shape: `--radius-sm:0px`; `--radius-md:4px`; `--radius-lg:12px` (circles `50%`); `--shadow-sm` & `--shadow-md` hard offset shadows with ZERO blur (e.g. `4px 4px 0` / `8px 8px 0` in accent colors); `--spacing-gap`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.34, 1.56, 0.64, 1)` (bouncy); decorative shapes gently float/bob 6-10s loops; icon badges rotate on hover

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Archivo Black'` (bold, uppercase, geometric headings); `--font-base:'Space Grotesk'` (body)
- scale: bold uppercase geometric display headings
- icons: Google Material Symbols Rounded (`light_mode`/`dark_mode`, `check_circle`, `error`, `expand_more`, `star`); pure-CSS Memphis art (`clip-path: polygon()` triangles, `50%` circles, `repeating-linear-gradient`/`repeating-radial-gradient` squiggles/zigzags, `radial-gradient` dots, `transform: rotate()`, dashed/dotted borders) marked `aria-hidden="true"` + `pointer-events: none`

## COMPONENT OVERRIDES
- btn: 2px solid `--border-default`, hard offset shadow, bold uppercase label; hover grows shadow + `translate(-2px, -2px)`; focus 3px `outline` `--secondary` 2px offset (visible over patterns); active `scale(0.97)` + shadow flattens; loading CSS `border-top` spinner or rotating Material icon; `.btn--danger` distinct in both themes
- card: `--bg-secondary`, 2px solid `--border-default`, hard offset shadow, alternating rotation (`-1deg`/`1deg`); hover `translateY(-2px)` + growing hard shadow + straightens rotation; `:focus-within` border shifts to `--primary`
- other: Tailwind CDN for layout utilities only, BEM classes in `style.css` (`@layer components`); `.input-group` uses `check_circle` / `error` icons; FAQ `expand_more` rotates 180deg

## SECTIONS
- header: sticky solid `--bg-primary`, 2px bottom border; text logo + small CSS shape mark, nav links (repeating-gradient squiggle underline on hover), theme toggle, CTA button; collapsible mobile menu
- hero: asymmetric flex; left: display headline with `--accent-yellow` marker highlight class on key words, subcopy, `.btn--primary` + `.btn--ghost`; right: pure-CSS Memphis collage (rotated `clip-path` triangles, circles, squiggles, dotted-pattern panel); layered low-opacity dot/confetti patterns, subtle floating shapes, `overflow: hidden` clipping
- features: 3 `.card`s with unique accents (pink / yellow / teal) and Material icon inside geometric badge (rotated square, circle, `clip-path` triangle)
- how_it_works: 3 numbered steps with large `--font-display` numerals inside accent shapes, connected by dashed/squiggle CSS connector (horizontal desktop, vertical/hidden mobile); alternating slight rotations on desktop only
- testimonials: 3 cards with quote, CSS initials avatar (accent circle or rotated square), name, role, 5-star Material `star` rating + sr-only "Rated 5 out of 5"; alternating rotations straightening on hover
- pricing: 3 tiers; middle featured (elevated, thicker border, larger hard shadow, rotated "MOST POPULAR" badge, `.btn--primary` vs `.btn--ghost`); `--font-display` prices, `check_circle` feature lists
- faq: 5-6 items accordion (`--transition-normal`, 180deg `expand_more`)
- cta: full-width bold pattern bg + `mix-blend-mode` overlay (below content legibility), display headline, email capture (regex blur+submit, loading->success + `aria-live`)
- footer: 2px top border, brand block, 2-3 link cols, Material Symbols inside bordered circles for social icons, copyright (`href="#"` allowed only for footer/social links with no target)

## DO / DONT
- do: clip decorative shapes with `overflow: hidden` on sections; ensure 3px `--secondary` focus outline is readable over patterns; disable all motion under `prefers-reduced-motion`
- dont: use blurred shadows, `#ffffff`, external images, or inline SVGs; mix Tailwind visual classes with BEM
