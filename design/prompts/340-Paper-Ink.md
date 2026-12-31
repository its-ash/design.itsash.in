# THEME: Paper & Ink
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Classic Literary + 2024 Modern (Luxury & Editorial); editorial, literary, thoughtful, elegant; generous whitespace, ~60-65ch prose measure, hairline rules, restrained ornamentation
- brand: premium literary writing & publishing studio (e.g., "Folio"); measured publishing-house English voice; forbidden clichés ("supercharge", "unlock", "game-changing", "10x"); no lorem ipsum

## TOKENS
- light: default on first visit; `--bg-primary: #faf9f7` (warm cream; never `#ffffff`), `--bg-secondary: #f5f3ef` (light cream), `--primary: #c41e3a` (crimson accent), `--primary-hover: #a51830`, `--secondary: #8b7355` (soft brown), `--text-primary: #1a1a1a` (charcoal), `--text-secondary: #666666`, `--text-success: #2e6b4f`, `--text-error: #a4243b` (distinct from `--primary`), `--border-default: #e4dfd5`, `--border-success: #2e6b4f`, `--border-error: #a4243b`
- dark: Midnight Ink mandatory override under `@media (prefers-color-scheme: dark)` + `.dark` (light remains first-visit default); `--bg-primary: #171412`, `--bg-secondary: #1f1b18`, `--text-primary: #f2ecdf`, `--text-secondary: #b5aca0`, `--primary: #d4576a`, `--secondary: #a08b6f`, `--border-default: rgba(242,236,223,0.16)`
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px` (print-like corners); `--shadow-sm: 0 1px 8px rgba(26, 26, 26, 0.05)`, `--shadow-md: 0 8px 24px rgba(26, 26, 26, 0.08)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms` (page-like transitions), `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; IntersectionObserver scroll reveals (12px fade-up, 300ms, 60-80ms stagger via `.is-visible`); `prefers-reduced-motion` disables transforms/reveals/shimmer, keeps opacity-only

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cormorant Garamond` (`--font-display`, weights 500-600, numerals & prices), `Source Serif 4` (`--font-base`, ~1.0625rem, line-height 1.75)
- scale: Hero `h1` `clamp(2.75rem, 7vw, 5rem)` (line-height ~1.05, 1 crimson italic word via class); `h2` `clamp(2rem, 4vw, 3rem)`; `h3` `1.5rem`; eyebrows uppercase `0.75rem`, `letter-spacing: 0.18em`
- icons: Google Material Symbols Outlined (FILL 0, weight 200-300); Unicode ornaments (`❦`, `❧`, `✦`) allowed as text characters; no inline SVG, no local icon files

## COMPONENT OVERRIDES
- btn: `.btn` uppercase `0.08em` tracking, small label; `.btn--primary` (crimson fill, cream text), `.btn--ghost` (hairline charcoal border, transparent bg), `.btn--danger`; hover `--primary-hover`; active `scale(0.97)`
- card: `.card` on `--bg-secondary` or cream with `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; focus-within crimson hairline border; equal-height stretch
- other: `.drop-cap::first-letter` (`font-size: 4em; float: left; line-height: 0.8; padding-right: 8px; font-family: var(--font-display); color: var(--primary);` + smaller mobile fallback); `.pull-quote` (`font-family: var(--font-display); font-size: 1.5em; font-style: italic; border-left: 3px solid var(--primary); padding-left: 20px;`); `hr.elegant` (`height: 1px; background: linear-gradient(to right, transparent, var(--text-primary), transparent);`) + `hr.elegant--ornament` with centered crimson `❦`; Tailwind Play CDN layout utilities + `@layer components` in `style.css` + strict BEM; `.modal` (~60% charcoal backdrop, fade+scale 300ms, focus trap, `Esc`/overlay close) for testimonial full-letter dialog; `.toast` cream card + hairline border

## SECTIONS
- header: sticky `--bg-primary` with hairline bottom border, Cormorant wordmark, links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, compact `.btn--primary`, disclosure mobile menu (`--z-dropdown`); sections separated by `hr.elegant--ornament` with `clamp(4rem, 10vh, 7rem)` vertical rhythm
- hero: eyebrow -> `h1` with 1 crimson italic word -> lede with `.drop-cap` -> `.btn--primary` ("Begin your manuscript") + `.btn--ghost` -> edition/trust meta line; staggered 300ms entrance
- features: eyebrow + `h2` + intro -> 3 equal-height `.card`s: `--secondary` Material Symbol, Cormorant `h3`, 2-3 sentences Source Serif body, crimson underlined "Learn more" link
- how_it_works: 3 steps (e.g., Draft -> Refine -> Publish), oversized `--secondary` Cormorant `01 / 02 / 03`, hairline connectors (horizontal desktop, vertical mobile), `h3` + body
- testimonials: featured `.pull-quote` + 2-3 cards (italic Cormorant quote, small-caps `--text-secondary` attribution, "Read the full letter" trigger opening `.modal`)
- pricing: 3 `.card` tiers (e.g., The Quire / The Folio / The Colophon); middle tier featured (crimson hairline border, "Most Cherished" badge, slight elevation); Cormorant name/price, `--secondary` check list; CTA click runs loading -> success + `.toast`
- faq: 5-6 `<button>` accordion items (Cormorant question, 300ms rotating `expand_more`, `grid-template-rows: 0fr -> 1fr`)
- cta: centered `hr.elegant--ornament` -> display `h2` -> lede -> `.input-group` email capture (loading >=300ms -> success + `.toast`) + privacy microcopy
- footer: `--bg-secondary` + hairline top border, wordmark + 1-line manifesto, Explore / Company / Legal columns, Material social icons, dynamic copyright year + "Back to top" smooth-scroll link

## DO / DONT
- do: enforce light mode as first-visit default while keeping Midnight Ink dark mode fully implemented; pair crimson text only with large/semibold weights or charcoal for AA
- dont: use glassmorphism, neon, heavy gradients (only fading `hr.elegant`), `#ffffff`, or marketing clichés ("supercharge", "unlock", "game-changing", "10x")
