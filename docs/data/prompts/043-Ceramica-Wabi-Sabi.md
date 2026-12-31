# THEME: Wabi-Sabi Ceramics
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: wabi-sabi, ceramic, imperfect beauty, natural, contemplative, earth tones, handcrafted, organic textures, kintsugi, minimalist; timeless Japanese aesthetic; matte unsaturated surfaces only (no glossy gradients or saturated glows)
- brand: "Wabi-Sabi Ceramics" handcrafted pottery studio; English copy only; clean custom CSS in `style.css` (no framework); BEM naming exclusively (e.g. `.hero`, `.hero__title`, `.card`, `.card__icon`, `.pricing-tier--featured`); `localStorage` key `wabi-sabi-theme`

## TOKENS
- light: `--primary: #A0522D` (Clay Brown, pairs with cream text); `--secondary: #8B8680` (Stone Grey); `--bg-primary: #FAF0E6` (Cream, never pure white; `#fefefe` if near-white needed); `--bg-secondary: #F1E6D6` (Aged cream); `--text-primary: #36454F` (Charcoal); `--text-secondary: #6E6A64` (Darkened stone grey, AA on cream); `--text-success: #55632E` (Deep matcha); `--text-error: #A63D2F` (Fired rust); `--accent-gold: #D4AF37` (Kintsugi gold, pairs with charcoal text); `--accent-matcha: #6B7B3A`; `--accent-indigo: #3F51B5`; `--accent-blush: #E8C4B8`; `--border-default: #8B8680`; `--border-success: #55632E`; `--border-error: #A63D2F`; `--focus-ring: #3F51B5`; `--shadow-sm: 2px 4px 12px rgba(54, 69, 79, 0.1)`; `--shadow-md: 4px 10px 24px rgba(54, 69, 79, 0.16)`
- dark: charcoal-derived palette (`@media (prefers-color-scheme: dark)` + `.dark` class); `--bg-primary: #2A343C`; `--bg-secondary: #36454F`; `--text-primary: #FAF0E6`; `--text-secondary: #A9A49B`; `--border-default: #5C6670`; `--text-success: #9DB06A`; `--text-error: #E0917F`; `--focus-ring: #7986CB`; deeper shadows (`rgba(0,0,0,0.35)`); clay-brown fills keep cream text; gold accents remain `#D4AF37`
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 24px`; `--radius-imperfect: 0 12px 0 12px` (primary surfaces); `--radius-imperfect-alt: 12px 0 12px 0` (alternated/mirrored across sibling cards); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 300ms ease`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes crack-reveal` (2s ease-out) entrance for hero and section content via `IntersectionObserver`, disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Cormorant Garamond', Georgia, serif`; `--font-handwritten: 'Caveat', cursive` (Google Fonts `<link>`)
- scale: Caveat handwritten contemplative notes (e.g. "beauty in the flaw") rotated -2deg to -3deg via `transform`, colored stone grey or clay brown, as section accents
- icons: Google Material Symbols (`gesture`, `auto_fix_high`, `grain`, `landscape`, `pan_tool`, `local_fire_department`, `menu`, `close`, `light_mode`, `dark_mode`, `alternate_email`, `rss_feed`, `share`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (clay fill, cream text); `.btn--secondary` (transparent, stone-grey border); `.btn--gold` (`#D4AF37` fill, charcoal text, kintsugi CTA); `.btn--danger` (rust-toned, distinct in both themes); loading shows rotating Material Symbol spinner
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-imperfect` alternating `--radius-imperfect-alt` across siblings, `--shadow-sm` shifting to `--shadow-md` on hover; kintsugi gold (`#D4AF37`) seams crossing cards via CSS gradients/borders/`::before`/`::after` at irregular angles; crackle/clay textures (replacing `clay-texture.png`) via layered CSS `repeating-linear-gradient` + radial speckles with `background-blend-mode: multiply` on cream surfaces (`opacity: 0.95` on textured layers)
- other: FAQ `<button>` headers + `aria-expanded`/`aria-controls`, CSS `grid-template-rows` or max-height transition, rotating chevron Material Symbol; email capture `.input-group` in Final CTA

## SECTIONS
- header: sticky; brand "Wabi-Sabi Ceramics" with small gold seam accent; smooth-scroll nav (Features, Process, Testimonials, Pricing, FAQ); theme toggle (`light_mode`/`dark_mode`); mobile `menu` dropdown (`--z-dropdown`, `Esc` closable); skip-to-content link
- hero: Caveat eyebrow "beauty in the imperfect"; H1 "Imperfect by Hand, Timeless by Nature"; subcopy "Wheel-thrown ceramics finished with mineral glazes and kintsugi gold - each piece carrying the quiet character of clay, fire, and time."; CTAs "Browse the Collection" (primary) + "Our Story" (secondary); CSS-only decorative vessel composition (organic asymmetric shape, crackle texture, diagonal gold kintsugi seam); `crack-reveal` entrance
- features: 3 cards: "Hand-Thrown Forms" (`gesture`) "No two pieces share the same curve. Each vessel is shaped on the wheel, never molded."; "Kintsugi Gold Repair" (`auto_fix_high`) "When clay cracks, we mend it with gold lacquer - the flaw becomes the signature."; "Mineral Matte Glazes" (`grain`) "Ash and mineral glazes fired to a soft, matte finish that ages gracefully."
- how_it_works: 3 steps joined by organic dotted line (collapses on mobile): "Source the Clay" (`landscape`, local river clay, hand-sieved); "Shape by Hand" (`pan_tool`, wheel-thrown in small batches); "Fire & Mend" (`local_fire_department`, kiln-fired, then gilded where the kiln leaves its mark)
- testimonials: 3 quotes: "The kintsugi bowl sits on my tea table like a small lesson in patience." - Mariko T., Tea Ceremony Practitioner; "I asked for something imperfect. What arrived was something honest." - Daniel R., Interior Designer; "No two pieces match, and that is exactly why the set feels alive." - Sofia L., Collector
- pricing: 3 tiers with full-CTA buttons: "Single Vessel - $48" (one hand-thrown piece, mineral matte glaze, studio stamp, gift wrapping); "Kintsugi Pair - $120" (featured middle tier: gold kintsugi seam border, elevated shadow, "Most Cherished" badge, two gold-mended bowls, certificate of repair, care card); "Studio Collection - $340" (six-piece set, kintsugi mending on request, clay care kit, priority firing)
- faq: 5 warm English items: What is kintsugi?; Is every piece really one of a kind?; Are the glazes food-safe?; How do I care for matte ceramics?; Do you ship internationally?
- cta: heading "Bring the quiet home."; email form label "Join the studio letter", button "Reserve Your Piece"; loading -> success "You're on the list - the next firing is soon." via `aria-live`
- footer: short brand blurb; links (`href="#"`): About, Process, Care Guide, Shipping & Returns, Privacy, Terms; social row with Material Symbols (`alternate_email`, `rss_feed`, `share`) + `aria-label`s; Caveat sign-off "fired with patience"; dynamic copyright year

## DO / DONT
- do: alternate `--radius-imperfect` / `--radius-imperfect-alt` so adjacent elements never match; adjust lightness only (never hue) for AA contrast
- dont: use uniform rounding as default; use image assets for kintsugi seams or clay textures; use glossy gradients or saturated glows; mix BEM with other naming conventions
