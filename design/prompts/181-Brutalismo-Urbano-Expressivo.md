# THEME: Expressive Urban Brutalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ urban art & streetwear store; street culture, graffiti, edgy, expressive, raw, bold, authentic, disruptive, unique; English copy (translate Portuguese source)
- brand: fictional streetwear store (e.g. RAW DISTRICT, CONCRETE CULT); authentic streetwear copy

## TOKENS
- light: ("Concrete Day", default) `--primary:#CC5500` (burnt orange); `--secondary:#00BFFF` (electric blue, focus rings/borders/accents only, never light-bg text); `--accent-green:#39FF14` (neon green, ONLY on black surfaces); `--accent-purple:#6A0DAD`; `--accent-yellow:#FFD700`; `--bg-primary:#A9A9A9` (concrete gray + CSS texture); `--bg-secondary:#000000`; `--bg-surface:#fefefe` (never `#ffffff`); `--text-primary:#000000`; `--text-secondary:#2E2E2E`; `--text-on-dark:#F5F5F5`; `--text-success:#39FF14` (black chips only); `--success-ink:#0B6B0B` (light surfaces); `--text-error:#C40000`; `--border-default:#000000`; `--border-error:#C40000`; `--border-success:#0B6B0B`
- dark: ("Night Concrete", mandatory under `.dark` + `@media (prefers-color-scheme: dark)`) `--bg-primary:#111111`; `--bg-secondary:#000000`; `--bg-surface:#1E1E1E`; `--text-primary:#F5F5F5`; `--text-secondary:#B5B5B5`; `--text-on-dark:#F5F5F5`; `--text-success:#39FF14`; `--success-ink:#39FF14`; `--text-error:#FF5C5C`; `--border-default:#F5F5F5`; `--border-error:#FF5C5C`; `--border-success:#39FF14`; `--shadow-sm:4px 4px 0 0 #F5F5F5`; `--shadow-md:10px 10px 0 0 var(--primary)`
- shape: `--radius-sm:0px`; `--radius-md:0px`; `--radius-lg:0px`; `--shadow-sm:4px 4px 0 0 #000000`; `--shadow-md:10px 10px 0 0 var(--primary)`; 3-5px solid borders; `--spacing-gap:1.5rem`; jagged `clip-path:polygon(...)` torn edges
- motion: `--transition-fast:60ms`; `--transition-normal:120ms`; `--ease-standard:steps(3, jump-none)` (abrupt stepped snaps); `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `"Permanent Marker", cursive` (`--font-display`), `"Saira Stencil One", "Archivo", sans-serif` (`--font-stencil`), `"Archivo", sans-serif` wght 400-900 (`--font-base`, 900 for sub-headlines), `"Space Mono", monospace` (`--font-mono`, labels/prices/tags/nav)
- scale: giant stencil H1 + marker-circled `.graffiti-text`, uppercase mono `letter-spacing:0.08em`, Archivo 900 subheads
- icons: Google Material Symbols (Outlined variable font) only (`dark_mode`/`light_mode`, `menu`, `close`, `progress_activity`, `local_fire_department`, `brush`, `shield`, `star`, `check`, `add`)

## COMPONENT OVERRIDES
- btn: `.btn` (`--primary`, `--secondary`, `--ghost`, `--danger`) + `.distressed-button` (jagged single-corner `clip-path` notch); 3-4px border, `--shadow-sm`, mono uppercase; primary has `--primary` bg + black text in both themes; hover `translate(-2px,-2px)` + `--shadow-md` + `.spray-hover`; focus `outline:3px dashed var(--secondary); outline-offset:3px`; active `scale(0.97) translate(2px,2px)` + shadow collapse
- card: `.card` (`--bg-surface`, 4px solid border, `--shadow-sm`, alternating orange/blue/purple shadow modifiers, 0px radius); hover `translateY(-2px)` + shadow growth; focus-within `--secondary` border; `.card--skeleton` linear-gradient shimmer
- other: CSS-only concrete texture on `--bg-primary` (radial-gradient speckles + fine `repeating-linear-gradient` grain + soft radial stains); `.spray-hover` (`::before` radial splatter dots + blurred blob driven by `--spray-color`, snaps on hover/focus); torn `clip-path:polygon(0 4%, 6% 0, 24% 3%, 45% 0, 68% 4%, 88% 1%, 100% 5%, 98% 40%, 100% 70%, 96% 100%, 70% 97%, 45% 100%, 22% 96%, 4% 100%, 2% 60%, 0 30%)` on hero art, testimonial posters, CTA panel, `.distressed-button`; 3px bordered `--font-mono` input + dashed `--secondary` focus ring; mobile nav overlay (`role="dialog"`, `rgba(0,0,0,0.7)` backdrop, 5px border, `--shadow-md`)

## SECTIONS
- header: sticky black bar; stencil brand logotype, mono anchor links (FEATURES, HOW IT WORKS, PRICING, FAQ), theme toggle, mobile `menu` button
- hero: 2-column flex; left: rotated -2deg mustard tape label (`NEW DROP - FW26`), stencil H1 (e.g. "WEAR THE WALLS.") with `.graffiti-text` marker circle, subcopy, `.btn--primary` ("SHOP THE DROP") + `.btn--secondary` ("SEE THE ART"), mono stat line, CSS spray splatters behind headline; right: large seeded picsum street-art photo (`https://picsum.photos/seed/<seed>/1200/800`) with torn `clip-path`, 5px border, `--shadow-md`, duotone `mix-blend-mode` tint, rotated -1deg, tape caption; below: full-width black marquee ticker ("RAW // BOLD // AUTHENTIC // LIMITED DROPS // NO RESTOCKS //", duplicate `aria-hidden`)
- features: mono index ("01 / WHAT WE'RE ABOUT") + stencil H2 + marker scribble note; 3 `.card`s in flex-wrap row: "Limited Drops" (`local_fire_department`), "Artist-Made" (`brush`), "Built Raw" (`shield`), alternating shadow accents
- how_it_works: 3 steps in flex row with pseudo-element dashed connector; oversized stencil numerals (`01`/`02`/`03`) in black chips with neon-green text, Material icon, title, copy ("Catch the Drop", "Claim Your Size", "Rep It Everywhere")
- testimonials: 3 wheatpaste poster cards (`--bg-surface`, torn `clip-path`, tape corner strips, rotated `-1.5deg`/`1deg`/`-0.5deg`, straighten+lift on hover); quote, 5 `star` icons (`aria-label` "Rated 5 out of 5"), mono name/role/city
- pricing: 3 tiers: "LOCAL" (free), "CREW" ($19/mo, featured: `--bg-secondary`, `--text-on-dark`, neon-green mono price, mustard "MOST WANTED" tape label, slightly larger, `--shadow-md`), "KING" ($49/mo); `check` lists, `.btn` CTAs, mono footnote
- faq: 5-6 real Q&As (drops, returns, sizing, international shipping, artist collabs) via native `<details>`/`<summary>`; 3px dividers, `add` icon rotating 45deg on `[open]`, open state gets 6px accent left border + `--bg-surface` shift, stepped reveal
- cta: full-bleed black panel, torn top/bottom `clip-path`, corner spray splatters, stencil headline ("STOP SCROLLING. START WEARING."), `.input-group` + `.btn--primary` "JOIN THE CREW", simulated async states ("YOU'RE ON THE LIST." / "THAT EMAIL LOOKS WRONG - TRY AGAIN.")
- footer: black bg, `--text-on-dark`, 4 secondary link columns (SHOP, SUPPORT, COMPANY, FOLLOW text links), logotype + tagline, mono copyright; hover snaps to `--accent-yellow`

## DO / DONT
- do: framework-free custom CSS in `@layer tokens, base, layout, components, utilities`; strict BEM (`block__element--modifier`) plus ONLY 3 global utilities (`.graffiti-text`, `.distressed-button`, `.spray-hover`); Flexbox-only layout; `script.js` strictly for theme toggle, mobile menu overlay, and newsletter validation/async submit (FAQ uses native `<details>`); disable marquee/spray/keyframes under `prefers-reduced-motion`
- dont: Tailwind/CSS frameworks; local texture files (e.g. `concrete-texture.jpg`) or inline SVGs; `#ffffff` (use `#fefefe`); `#00BFFF` or `#39FF14` as text on concrete/white surfaces; rounded corners or blurred box-shadows; mixing naming conventions
