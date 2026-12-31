# THEME: Azulejo Português
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Traditional, Ornamental, Mediterranean; 16th-18th century Portuguese heritage cultural aesthetic; cobalt blue and tile white dominant pairing, repeating 120px azulejo tile patterns, hand-painted blue illustrations, ceramic texture overlays, intricate geometric borders, tile shadow depth, scroll motifs, warm Mediterranean gradients.
- brand: Fictional Lisbon-based azulejo atelier offering heritage tile-painting experiences; polished English copy; no lorem ipsum, no external asset files.

## TOKENS
- light: `--primary: #003399` (Cobalt Blue); `--secondary: #C9A84C` (Warm Gold); `--bg-primary: #F5F5F0` (Tile White; `#fefefe` if near-white needed, never `#ffffff`); `--bg-secondary: #FFFFF0` (Cream); `--text-primary: #1A1A4E` (Deep Navy); `--text-secondary: #003399`; `--text-success: #556B2F` (Olive Green); `--text-error: #B7472A` (Terracotta); `--border-default: #003399`; `--border-error: #B7472A`; `--border-success: #556B2F`; accents `--accent-terracotta: #B7472A`, `--accent-sun: #F4D03F`, `--accent-olive: #556B2F`, `--accent-navy: #1A1A4E`; footer uses `#1A1A4E` bg with `#F5F5F0` text in light mode.
- dark: Overrides unsupported-dark source spec; `@media (prefers-color-scheme: dark)` and `.dark`: `--bg-primary: #1A1A4E`; `--bg-secondary: #12123A`; `--text-primary: #F5F5F0`; `--text-secondary: #C9A84C`; `--primary` lightened to `~#4D7AFF`; `--text-error` lightened to `~#D96A4E`.
- shape: `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 16px`; `--shadow-sm: 0 2px 8px rgba(0,51,153,0.10)`; `--shadow-md: 0 4px 16px rgba(0,51,153,0.15)` (tile depth); `--border-ornamental: 3px double var(--primary)`; `--tile-pattern-size: 120px`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`.
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `tile-fade 1s ease-in` section entrance via IntersectionObserver `.visible`.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Playfair Display', Georgia, serif` (600/700/800 headings); `--font-base: 'Lora', Georgia, serif` (400/500/600 body); loaded via Google Fonts `<link>`; no text shadows.
- scale: Fluid `clamp()` typography; baseline body `background: #F5F5F0; color: #1A1A4E`.
- icons: Google Material Symbols Rounded (`dark_mode`, `light_mode`, `menu`, `brush`, `history_edu`, `palette`, `format_quote`, `star`, `check`, `error`, `expand_more`, `close`); decorative patterns and scroll motifs allowed ONLY as CSS `background-image` SVG data-URIs (`background-size: 120px 120px; background-repeat: repeat`) or pure CSS gradients.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary` (cobalt fill, tile-white text), `.btn-secondary` (transparent, `3px double` cobalt border, navy text, gold hover), `.btn-gold` (warm gold fill, deep navy text), `.btn-danger` (terracotta fill, white text); hover `filter: brightness(1.08)` + `--shadow-md`; focus `outline: 3px solid var(--secondary); outline-offset: 2px`; active `scale(0.97)`.
- card: `.card`, `.tile-panel`, `.pricing-tier`; `--bg-secondary` (Cream), `3px double var(--primary)` border, `--radius-md`, `--shadow-md`; hover `translateY(-2px)` + deeper shadow; focus-within shifts border to gold; feature cards add azulejo corner ornaments via pseudo-elements.
- other: `.ornamental-divider` scroll-motif divider (`aria-hidden="true"`, cobalt on light, gold on dark) between major sections; `.input-group` focus gold ring `0 0 0 3px rgba(201,168,76,0.4)`, valid olive border + `check`, invalid terracotta border + `error`; modal backdrop `rgba(26,26,78,0.6)`; BEM naming (`.hero__title`, `.pricing-card__badge`, `.faq-item__button`).

## SECTIONS
- header: Sticky `.nav`; Playfair Display wordmark; nav links (Features, How It Works, Testimonials, Pricing, FAQ); `dark_mode`/`light_mode` toggle; primary CTA; mobile `menu` hamburger drawer.
- hero: Low-opacity cobalt azulejo pattern over Tile White (`120px` repeat); eyebrow, Playfair headline, subcopy; `.btn-primary` "Book a Workshop" + `.btn-secondary` "Explore the Collections"; hand-painted blue cobalt line-art tile/vase illustration panel as CSS data-URI; `tile-fade` entrance.
- features: 3 `.card`s with cobalt `brush`, `history_edu`, `palette` icons, ornamental top border, pseudo-element corner ornaments.
- how_it_works: 3 `.step` items with gold numerals `01`/`02`/`03` joined by ornamental geometric line; stacks to column on mobile.
- testimonials: 3 quote cards with ceramic-texture overlay, `format_quote`, name + role, 5 gold `star` icons.
- pricing: 3 `.pricing-tier` cards; middle tier featured with gold border, "Most Popular" badge, `.btn-gold`, elevated scale; side tiers `.btn-secondary`; olive `check` lists; "Select Plan" triggers loading -> `aria-live` success.
- faq: 5-6 `.faq-item` accordion items with rotating `expand_more` (`180deg` on open).
- cta: Full-width `#003399` panel with low-opacity white/gold azulejo pattern overlay; Tile White Playfair headline; `.btn-gold` CTA.
- footer: `#1A1A4E` bg with `#F5F5F0` text; blurb, Explore/Visit/Legal link columns, newsletter `.input-group`, Material social icons, copyright bar.

## DO / DONT
- do: Inline `azulejo-pattern.svg` and tile/vase art strictly as CSS `background-image` data-URIs or CSS gradients; enforce BEM throughout; allow `.input-group` `align-items: stretch` exception with CSS comment.
- dont: Never use external asset files, inline `<svg>` in HTML, emoji icons, pure `#ffffff`, or text shadows.
