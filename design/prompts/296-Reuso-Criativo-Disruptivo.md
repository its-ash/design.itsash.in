# THEME: Disruptive Creative Reuse
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful & Youth; 2026+ Circular Economy; innovative, sustainable, raw, playful, DIY; Campana Brothers inspired: pure-CSS scrap/rope/corrugated-cardboard/dotted recycled textures, imperfect stencil type, collage/cut-out section edges, tape strips, assembly/disassembly hover, Before->After transformations
- brand: **SCRAPLAB**, creative reuse & upcycling community platform; energetic, irreverent, clear English copy

## TOKENS
- light: (default first-visit, `:root`) `--primary:#32CD32` (Lime Green); `--secondary:#FF8C00` (Vibrant Orange); `--accent-blue:#00BFFF`; `--accent-purple:#8A2BE2`; `--accent-yellow:#FFD700`; `--accent-red:#CB4154`; `--bg-primary:#fefefe` (never `#FFFFFF`); `--bg-secondary:#F2F1ED` (light concrete); `--text-primary:#333333`; `--text-secondary:#5A5A5A`; `--text-success:#1F7A1F`; `--text-error:#B23344`; `--border-default:#A9A9A9` (Concrete Gray: borders/textures only, never body text); `--border-error:#CB4154`; `--border-success:#1F7A1F`; `--border-scrap:2px dashed var(--border-default)`. Note: `#32CD32`, `#FF8C00`, `#FFD700`, `#00BFFF` fail AA as text on light bg (use only as fills w/ `#1A1A1A` text, borders, or large decor; text-safe on light: `#333333`, `#5A5A5A`, `#8A2BE2`, `#1F7A1F`, `#B23344`)
- dark: ("workshop at night", `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`) `--bg-primary:#141414`; `--bg-secondary:#1E1E1C`; `--text-primary:#F5F4EF`; `--text-secondary:#B9B9B9`; border `#6E6E6E`; bright accents become text-safe on dark
- shape: `--radius-sm:5px` (default); `--radius-md:10px`; `--radius-lg:20px`; `--shadow-sm`, `--shadow-md` hard-edged cut-paper shadows (e.g. `4px 4px 0 rgba(51,51,51,0.15)`); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast:0.2s ease-in-out`; `--transition-normal:0.5s ease-in-out`; `--ease-standard:ease-in-out`; `--ease-snap:cubic-bezier(0.34, 1.56, 0.64, 1)`; list explicit transition properties only (never `transition: all`); `.reveal` -> `.is-visible` via IntersectionObserver, disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Permanent Marker', cursive`; `--font-base:'Space Grotesk', sans-serif` (400/500/700); optional `'Allerta Stencil'` for tags, labels, eyebrows; `.stencil-text`: stencil/marker font, uppercase, wide letter-spacing, `nth-child` `-2deg` to `2deg` rotation, high contrast, hover `scale(1.02)` + rotation settle
- scale: fluid `clamp()` typography
- icons: Google Material Symbols (Outlined); filled `star`, `check`, 180deg-rotating chevron, theme toggle, menu, close, feature/step/social icons

## COMPONENT OVERRIDES
- btn: `.btn-primary` (lime bg, `#1A1A1A` text), `.btn-secondary` (orange bg, `#1A1A1A` text), `.btn-outline` (`--border-scrap` dashed, `--text-primary`, hover fills concrete tint), `.btn-danger` (brick red `#CB4154`, white text); `--radius-sm`; hover pseudo-element scrap layer shifts 2-3px ("assembly"); focus `outline:3px solid var(--accent-blue); outline-offset:2px`; active `scale(0.97)`; `.is-loading`, `.is-success`, `.is-error`
- card: `.card` (`--bg-secondary`, dashed/solid border, hard shadow, `--spacing-gap` padding); hover `translateY(-2px)` + shadow shift + pseudo-element tape/corner-patch scrap pieces shift 2-6px & rotate 2-4deg; `:focus-within` border `--accent-blue`; `.card--skeleton`, `.card--empty`
- other: plain hand-written CSS (no Tailwind/preprocessors) + consistent kebab-case naming (`.recycled-texture-bg` pure-CSS corrugated cardboard/rope-twist/dotted gradients, `.stencil-text`, `.collage-transition` `clip-path` torn-paper edges & `#fefefe` <-> concrete <-> charcoal alternation w/ rotated semi-transparent tape strips, `.field-error`, `.faq-trigger`); seeded picsum photos (`https://picsum.photos/seed/...`) w/ torn `clip-path` edges, tape accents, grayscale->color hover; no unrequested modals

## SECTIONS
- header: sticky; stencil wordmark "SCRAPLAB", anchor links, theme toggle, `.btn-primary` "Join the Makers"; mobile hamburger (`--z-dropdown`)
- hero: `.stencil-text` eyebrow "EST. 2026 · CIRCULAR ECONOMY", Permanent Marker `h1` ("Trash In. Treasure Out."), subcopy, `.btn-primary` "Start Making" + `.btn-outline` "Explore the Gallery"; collage of 2-3 rotated picsum photos w/ tape/torn edges + labeled pair ("BEFORE: SCRAP" / "AFTER: UPCYCLED"); gentle bounce scroll cue (reduced-motion safe)
- features: `.stencil-text` label + `h2`; 3 `.card` items w/ Material icon in lime/orange scrap badge, title, 1-2 sentence copy, "Learn more ->": "Material Marketplace", "DIY Workshops & Guides", "Community Swap Meets"
- how_it_works: oversized stencil numerals `01 / 02 / 03` ("Rescue", "Rebuild", "Release"), desktop dashed "rope" connector (vertical mobile), icon + copy, staggered scroll-reveal
- testimonials: 3 quote cards as taped torn-paper notes w/ `nth-child` rotations; torn-frame picsum maker photo, name, role (e.g. "Pallet Furniture Builder"), quote, 5 filled `star` icons w/ SR label
- pricing: 3 tiers: "Scavenger" (Free: browse + 1 swap/mo + community), "Maker" ($12/mo, "MOST POPULAR" stencil tag, lime border + hard shadow, `.btn-primary`, unlimited swaps/workshops/selling), "Studio" ($39/mo: teams, bulk sourcing, priority pickup); `check` lists
- faq: 5 items (accepted materials, DIY experience, pickup/shipping, selling creations, environmental impact); `<h3><button class="faq-trigger">`, `grid-template-rows: 0fr -> 1fr`, 180deg chevron
- cta: full-width dark charcoal band (both themes) w/ `.collage-transition` torn edges, stencil `h2` ("Landfill is full of good ideas. Dig in."), email `.input-group` + `.btn-primary` "Get the Scrap Drop" (loading -> `.is-success` + `aria-live`), "No spam. Just scraps."
- footer: dark charcoal; stencil logo + 1-line mission, 4 link cols (Platform, Community, Support, Legal), Material social icons, "© 2026 SCRAPLAB - Built from 100% reused pixels."

## DO / DONT
- do: list explicit transition properties; enforce light/dark contrast pairing rules; keep `.recycled-texture-bg`, `.stencil-text`, `.collage-transition`
- dont: use `#FFFFFF`, `transition: all`, Tailwind/frameworks, Concrete Gray `#A9A9A9` or bright lime/orange/yellow/blue as text on light bg, or unrequested modals
