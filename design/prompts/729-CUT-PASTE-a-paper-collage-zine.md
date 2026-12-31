# THEME: CUT & PASTE - A Paper-Collage Zine
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: hand-assembled 2020s paper-collage zine; torn `clip-path` paper edges, masking tape, tilted blocks (`rotate()`), hand-cut wobble radii, typewriter labels, duotone paper washes, paper-softened dual neumorphic shadows, `multiply` blend layering, scribble energy; playful craft-forward irreverent English zine voice (e.g. "Snip. Layer. Ship.")
- brand: "Cut & Paste", fictional web app for digital paper-collage zines; zero image assets (100% CSS-composed visuals + CSS monogram avatars); no lorem ipsum

## TOKENS
- light: designed default (`[data-theme="light"]`, first visit defaults to light instead of `prefers-color-scheme`); `--primary:#e04a2a` (zine red-orange); `--secondary:#2e7fa4` (cut-paper blue); `--bg-primary:#f2e8d5` (cream paper); `--bg-secondary:#faf3e3` (paper card/sheet); `--text-primary:#1b1512` (ink black); `--text-secondary:rgba(27, 21, 18, 0.68)` (faded ink); `--text-success:#2e7d4f`; `--text-error:#b3261e`; `--border-default:#d9c9a3` (aged paper tan); `--border-success:#2e7d4f`; `--border-error:#b3261e`; `--tape:rgba(217, 201, 163, 0.8)` (masking-tape overlay)
- dark: mandatory under `[data-theme="dark"]` (`color-scheme`, `localStorage`, early init in `script.js`); `--bg-primary:#1b1512`; `--bg-secondary:#2a211b`; `--text-primary:#faf3e3`; `--text-secondary:#d9c9a3`; `--primary:#ff6b47`; `--secondary:#6fb6d9`; `--border-default:#4a3b30`; `--text-success:#7fd6a0`; `--text-error:#ff8f80`; swap `multiply` blend for `screen`/`soft-light` or plain layering where contrast drops; re-tokenize neumorphic/poster shadows; keep tape visible
- shape: `--radius-sm:4px`; `--radius-md:12px`; `--radius-lg:24px`; `--radius-wobble:255px 15px 225px 15px / 15px 225px 15px 255px`; `--shadow-sm`, `--shadow-md`, `--shadow-poster` (hard offset ink shadow), `--shadow-neu` (dual cream-derived neumorphic shadow); `--spacing-gap:1.5rem`; `--section-padding:clamp(4rem, 10vw, 7rem)`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(.4,0,.2,1)`; `--ease-paper:cubic-bezier(.34,1.56,.64,1)`; staggered float keyframes, infinite tape marquee (`translateX`), hover lift/rotate, shimmer skeletons, CSS spinner; under `prefers-reduced-motion: reduce`, stop floats/marquee, fade-only modal, shorten transitions

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Archivo Black'` (display); `--font-base:'Space Grotesk'` 400/500/700 (body); `--font-zine:'Special Elite'` (typewriter kickers, labels, tape notes)
- scale: fluid `clamp()` sizing; `<768px` stack breakpoint; `sepia`/`saturate`/`contrast` aged-paper CSS filters
- icons: Google Material Symbols Rounded; required glyphs: `content_cut`, `content_paste`, `check`, `close`, `expand_more`, `dark_mode`, `light_mode`, `progress_activity`, `star`

## COMPONENT OVERRIDES
- btn: wobble radius + hard offset poster shadow, min 44x44px; `.btn-primary` (red-orange), `.btn-secondary` (blue), `.btn-ghost` (ink outline, transparent), `.btn-danger` (distinct in both themes); hover `translate(-2px, -2px)` with growing shadow; active `scale(0.97)` collapsing shadow ("pressed into paper"); `.is-loading` swaps label to spinning `progress_activity` icon
- card: paper-scrap base (`--bg-secondary`, torn `clip-path` polygon, slight rotation, tape pseudo-element, `filter:drop-shadow()` so shadow follows torn silhouette); hover `translateY(-2px)` settling rotation to `0deg`; `.card--featured` (primary border, raised shadow/scale, tape badge); `.skeleton` shimmer on testimonials
- other: Tailwind CDN optional for structural utilities ONLY (all thematic skins in `style.css`, strict BEM); `.input-group` with Special Elite tape-styled label + zine-voiced error copy (e.g. "That email looks torn - try again?"); CSS-driven `[data-theme]` icon swap on toggle

## SECTIONS
- header: sticky; "CUT & PASTE" wordmark + `content_cut` icon; smooth-scroll anchor nav; theme toggle; compact CTA; `<768px` `aria-expanded` menu disclosure
- hero: Special Elite uppercase masking-tape kicker ("ISSUE Nº 01 - MAKE SOMETHING"); display `<h1>` with hard offset text-shadow; subcopy; `.btn-primary` "Start Collaging" + ghost "See How It Works"; floating CSS collage (`aria-hidden="true"`, `pointer-events:none`, torn `clip-path` shapes in red-orange/blue/tan/cream with duotone washes, `multiply` blend, tape strips, scattered Material Symbol chips, staggered float keyframes)
- extra (Tape Marquee Divider): thin infinite-scroll `translateX` band "CUT • PASTE • CREATE • REPEAT" (halts under reduced motion)
- features: 3 paper-scrap `.card`s with alternating `~ ±1.5deg` rotation, Material Symbol on tilted paper chip, title, 2-line copy
- how_it_works: 3 steps in flex row (`<768px` vertical), blue numbered paper badges (1/2/3), dashed "cut line" connectors with small `content_cut` icon
- testimonials: 3 paper-scrap quote cards with tape corner pseudo-element, `star` row (`aria-hidden`), CSS monogram avatar circles, zine-voiced name + role
- pricing: 3 tiers (e.g. SCRAP / STAPLER / PRESS) on Special Elite tape labels, `check` icon feature lists; middle `.card--featured` (primary border, slight raise, tape badge "MOST INKED"); small-print billing note
- faq: 5+ custom `<button>` + `grid-template-rows: 0fr -> 1fr` independent accordion items (`expand_more` 180deg, `role="region"`); "Still have questions?" `.btn-secondary` opens contact modal (dimmed backdrop `--z-modal`, `0.96->1` fade, `close` icon, focus trap, `Esc`/overlay close)
- cta: full-width collage banner with torn `clip-path` top/bottom edges & gradient wash; display headline; inline email `.input-group` (stacked mobile) routing button `.is-loading` -> `.is-success`
- footer: ink strip in light mode (`bg #1b1512`, text `#faf3e3`/`#d9c9a3`; in dark mode `--bg-secondary` + dark tokens); brand blurb, 3 link columns (Product anchors, Company, Legal), labeled Material Symbol social buttons, copyright, "hand-assembled with CSS" credit

## DO / DONT
- do: default first visit to light mode (ignoring `prefers-color-scheme`); use `filter:drop-shadow()` on `clip-path` cards; ensure blend layers are `aria-hidden`/`pointer-events:none` and never dim text contrast
- dont: use `#ffffff`, `box-shadow` alone on `clip-path` cards, raw inline SVGs, emoji icons, or external image assets
