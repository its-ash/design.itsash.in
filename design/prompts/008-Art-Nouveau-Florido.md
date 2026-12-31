# THEME: Art Nouveau Florido
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Ornate, organic late-19th-century Belle Epoque flowering Art Nouveau; flowing floral motifs, whiplash curves, gold borders, stained-glass patterns, delicate animations
- brand: Fictional high-end art & illustration atelier (e.g., "Flourish & Vine: Art Nouveau Illustration Atelier"); elegant, period-appropriate English marketing copy throughout

## TOKENS
- light: `--primary: #008080` (Deep Teal); `--secondary: #CFB53B` (Old Gold); `--accent-mauve: #E0B0FF`; `--accent-olive: #808000`; `--accent-burgundy: #800020`; `--accent-peacock: #005F9E`; `--bg-primary: #FFFFF0` (Ivory); `--bg-secondary: #FFFDD0` (Cream); `--text-primary: #0F3D3D` (deep teal ink, AA on ivory); `--text-secondary: #3F6B6B`; `--text-success: #556B00`; `--text-error: #800020`; `--border-default: #CFB53B`; `--border-error: #800020`; `--border-success: #808000`; near-white max `#fefefe`
- dark: "Belle Epoque Nocturne" (`prefers-color-scheme: dark` & `.dark` on `<html>`): `--bg-primary: #0B2B2B`; `--bg-secondary: #123A3A`; `--text-primary: #FFFFF0`; `--text-secondary: #D4DCC8`; `--primary: #4FB3B3`; `--secondary: #E3C866`; `--border-default: #A68B2E`; `--text-error: #F2A0A8`; `--border-error: #F2A0A8`; `--text-success: #C9DA8A`
- shape: `--radius-sm: 6px`; `--radius-md: 16px`; `--radius-lg: 28px`; organic curves e.g. `60% 40% 55% 45% / 45% 55% 40% 60%`; ornate border `2px solid var(--border-default)`; `--shadow-sm: 0 2px 8px rgba(0,128,128,0.12)`; `--shadow-md: 0 5px 15px rgba(0,128,128,0.2)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.65, 0, 0.35, 1)`; signature `bloom-effect` keyframes (`1.5s ease-in-out` scale-and-settle) on hero ornaments & card entrances; `IntersectionObserver` scroll-reveal fade-ups

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Quattrocento', serif` (400, 700) for all headings; `--font-base: 'Cormorant Garamond'` (400-600) for body copy (Google Fonts `<link>`)
- scale: Display headings add `text-shadow: 1px 1px 0 rgba(255,253,208,0.5)` in light mode only
- icons: Google Material Symbols (Rounded style) only; `'FILL' 1` via `font-variation-settings` for filled stars; glyphs: `light_mode`, `dark_mode`, `brush`, `local_florist`, `palette`, `forum`, `edit`, `verified`, `star`, `format_quote`, `check`, `expand_more`, `check_circle`

## COMPONENT OVERRIDES
- btn: `.btn--primary` teal fill + ivory text; `.btn--secondary` gold-bordered outline; `.btn--danger` burgundy (distinct in both modes); active `scale(0.97)`
- card: `--bg-secondary` surface, `2px solid var(--border-default)`, `--shadow-sm`, gold corner flourishes via pseudo-elements; hover `translateY(-2px)` + shadow shift; `:focus-within` intensifies gold border
- other: Pure-CSS decorative flourishes (floral rosettes, whiplash curves, corner ornaments, stained-glass washes) via pseudo-elements, organic `border-radius`, layered radial/conic gradients, `background-blend-mode: soft-light` (replaces `floral-pattern.png`)

## SECTIONS
- header: Sticky; translucent ivory backdrop with blur; ornate gold bottom border; Quattrocento wordmark; anchor nav (Features, Process, Testimonials, Pricing, FAQ); `light_mode`/`dark_mode` theme toggle; mobile menu dropdown (`--z-dropdown`)
- hero: Stained-glass backdrop (translucent mauve/peacock/burgundy gradients, `soft-light` blend, subtle lead-line repeating gradient); ornate double-gold framed panel with corner rosettes; eyebrow ("A Belle Epoque Illustration Atelier"); Quattrocento headline (e.g. "Where Every Line Blooms"); subhead; primary CTA "Commission a Masterwork" (`#pricing`), secondary outline "Explore the Craft" (`#features`); `bloom-effect` entrance; scroll cue
- features: 3 cards (3-col -> 1-col mobile), icons in gold-ringed medallions: "Botanical Illustration" (`brush`), "Ornamental Design" (`local_florist`), "Atelier Workshops" (`palette`)
- how_it_works: 3 steps with Quattrocento numbered gold medallions (`01`/`02`/`03`): "The Consultation" (`forum`), "The Study & Sketch" (`edit`), "The Finished Masterwork" (`verified`); connected by flowing CSS whiplash curve (pseudo-element organic `border-radius`, vertical on mobile); scroll-reveal entrance
- testimonials: 3 quotes; monogram avatars (initials in gold-ringed circles, no photos); 5 filled `star` icons; `format_quote` icon per card; client quotes praising craft and elegance
- pricing: 3 tiers with `check` icon feature lists & loading -> success CTA demo (`aria-live`, no navigation): "The Sketch" ($150: single botanical study, ink & wash, 1 revision); "The Atelier" ($480, featured: "Most Cherished" badge, teal panel, double gold border, elevated scale); "The Grand Commission" (from $1,200: multi-panel stained-glass-palette work, 5 revisions, priority atelier time)
- faq: Accordion (one open at a time), 5-6 questions (commission process, timelines, revisions, licensing, shipping originals, workshop dates); `expand_more` rotates 180deg
- cta: Ornate framed panel (double gold border, corner flourishes, stained-glass tint); headline; email capture with "Request a Consultation" submit; invalid shows burgundy border + error icon; submit transitions loading spinner -> `--text-success` state + `check_circle`
- footer: Brand + 1-line description; 3 columns: "Studio" (About, Process, Journal, Commissions), "Support" (Contact, FAQ, Artwork Care, Shipping), "Legal" (Privacy, Terms, Licensing); Material Symbols social icons; current-year copyright; back-to-top link

## DO / DONT
- do: Generate all floral patterns & stained-glass textures purely in CSS (`radial-gradient`/`conic-gradient` + `background-blend-mode: soft-light`); enforce AA contrast in both light and dark modes; apply display `text-shadow` in light mode only; write real period-appropriate English copy
- dont: Never use `#ffffff` (use `#fefefe` max), local/external image assets (`floral-pattern.png`), inline SVGs, or lorem ipsum; never run decorative animations under `prefers-reduced-motion`
