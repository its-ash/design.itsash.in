# THEME: Art Deco / Golden Age
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxurious 1920s Art Deco / Golden Age; elegant, timeless, symmetrical, Gatsby-era opulence; geometric motifs (chevrons, sunbursts, fans, stepped shapes), gold metallic accents, ornamental frames, dark grounds with gold highlights, serif typography; dark is default.
- brand: Original English copy in an elegant 1920s luxury voice (e.g., "Step Into the Golden Age" / "Timeless elegance, engineered for the modern era"); no lorem ipsum.

## TOKENS
- light: `.light` class + `@media (prefers-color-scheme: light)` fallback: `--bg-primary: #F2E6CF` (cream, never `#ffffff`; `#fefefe` max if needed); `--bg-secondary: #EAE0C9` (deeper cream panel); `--text-primary: #0A0E27`; `--text-secondary: #4A4A4A`; `--accent-text: #8C6D1F` (darkened gold >=4.5:1 on cream; decorative borders may stay `#D4AF37`).
- dark: Default (`:root`): `--primary: #D4AF37` (gold); `--secondary: #8C7348` (bronze); `--bg-primary: #050507` (deep black); `--bg-secondary: #0A0E27` (dark navy); `--text-primary: #F2E6CF` (cream); `--text-secondary: #BFB39A` (muted cream); `--border-default` (gold ~35% opacity); `--text-success`, `--text-error`, `--border-error`, `--border-success`; `--accent-text: #D4AF37`; extras: `--gold-gradient` (`#8C7348 -> #D4AF37 -> #F5E7C1 -> #D4AF37 -> #8C7348`), `--teal: #2B3A42`, `--silver: #4A4A4A`, `--glow-gold: 0 0 20px rgba(212,175,55,0.3)`.
- shape: sharp Deco geometry (no pills): `--radius-sm: 0px`; `--radius-md: 2px`; `--radius-lg: 4px`; `--shadow-sm`, `--shadow-md`, `--glow-gold`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms` (signature hover duration); `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; rAF-throttled scroll parallax on hero ornamental frame (disabled on reduced motion & touch devices); `IntersectionObserver` `.is-visible` scroll reveals gated on `html.js`; `prefers-reduced-motion` disables shimmer, parallax, and scroll reveals.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: `'Cinzel', Georgia, serif`; `--font-base`: `'Marcellus', Georgia, serif`; Google Fonts `<link>` + `preconnect`; fluid `clamp()` scale.
- scale: H1 uses gold gradient text (`background-clip: text`); Cinzel headings, Marcellus body.
- icons: Google Material Symbols (Outlined): `diamond`, `auto_awesome`, `workspace_premium`, `format_quote`, `star`, `check`, `expand_more`, `arrow_forward`, `dark_mode`, `light_mode`.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gold-gradient` bg, dark navy text); `.btn--outline` (transparent, 1px gold border, `--accent-text`); `.btn--ghost`; `.btn--danger` (distinct in both themes); hover brightness shift + `--glow-gold` (300ms); `:focus-visible` 2px-offset gold ring.
- card: `--bg-secondary`, 1px `--border-default`, ornamental chevron top edge via `repeating-linear-gradient`; hover `translateY(-2px)` + shadow/glow shift; focus-within gold border; shimmer gradient sweep `.card--skeleton`; empty state with Material icon.
- other: pure CSS ornamentation (`repeating-conic-gradient()`, `repeating-linear-gradient()`, `clip-path: polygon()`, layered borders, `::before`/`::after`); Tailwind allowed for structural layout utilities only (mapped to CSS variables); `.toast` (`aria-live="polite"`, `--z-toast`, ~4s auto-dismiss); `localStorage` key `artdeco-theme`.

## SECTIONS
- header: sticky, slim, gold hairline bottom border, CSS geometric monogram, anchor links with animated gold underline, theme toggle, mobile menu (`--z-dropdown`, `Esc` closes).
- hero: full-viewport; radial-gradient spotlight; low-opacity `repeating-conic-gradient` sunburst rays radially masked behind headline; symmetrical ornamental frame (double gold borders + pseudo-element corner brackets) with rAF parallax; eyebrow, gold-gradient-text H1, subheadline, 2 CTAs (primary + outline), scroll cue.
- features: 3 equal cards; Material icon inside 45-deg rotated diamond frame, Cinzel title, description, chevron top ornament.
- how_it_works: 3 numbered steps in gold diamond markers connected by ornamental chevron divider line (horizontal desktop, vertical mobile).
- testimonials: 3 quote cards, oversized gold `format_quote` icon, quote, CSS geometric monogram initials avatar (no external images), name, role, 5 `star` icons with `aria-label`.
- pricing: 3 tiers; middle tier featured with `padding-box`/`border-box` gold gradient border, desktop scale-up, `clip-path` geometric "Most Popular" badge, `check` feature lists, featured = primary CTA, others = outline CTA.
- faq: 5-6 items; `<button>` (`aria-expanded`/`aria-controls`) + rotating `expand_more` + CSS height/opacity panel, gold dividers, `<noscript>` override revealing all panels.
- cta: dramatic dark panel with spotlight + sunburst, headline, newsletter `.input-group` demonstrating loading -> success/error + toast feedback.
- footer: chevron-pattern top border; flex columns (brand + monogram, secondary link groups, `aria-label` social icon buttons), copyright.

## DO / DONT
- do: use `--accent-text` (`#8C6D1F`) for gold text on cream in light mode; build all Deco geometry with pure CSS; gate reveal hiding behind `html.js`.
- dont: use pill shapes; use inline SVGs, local icons, or emoji as icons; use `#ffffff`; use `#D4AF37` as small text on `#F2E6CF`.
