# THEME: Brutalist Web Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Contemporary Anti-Design Movement; raw, unpolished, confrontational, monospaced, stark contrast, utilitarian, bold oversized typography, exposed 4px grid structure, zero rounded corners, hard offset shadows (no blur), underlined links, deliberate misalignment (`translate`/`rotate(-1deg)`), yellow highlight blocks.
- brand: Fictional anti-design product (e.g., "BRUTAL//KIT", anti-design website builder); blunt, imperative, confrontational English copy ("NO ROUNDED CORNERS. NO MERCY."); no lorem ipsum or stubs.

## TOKENS
- light: Default `:root`: `--primary: #000000`; `--secondary: #808080` (decorative rules/borders only, fails AA text); `--accent-red: #FF0000`; `--accent-blue: #0000FF` (System Blue); `--highlight: #FFFF00` (Yellow Highlight); `--bg-primary: #FFFFFF` (pure white exception); `--bg-secondary: #FFFF00`; `--bg-inverted: #000000` + `--text-on-inverted: #FFFFFF`; `--text-primary: #000000`; `--text-secondary: #595959`; `--text-success: #0000FF`; `--text-error: #CC0000` (body text; `#FF0000` reserved for borders/blocks/icons/large bold display); `--border-default: #000000`; `--border-error: #FF0000`; `--border-success: #0000FF`.
- dark: Overrides unsupported-dark source spec via stark black/white inversion in `.dark` + `@media (prefers-color-scheme: dark)` (explicit choice wins): `--primary: #FFFFFF`; `--bg-primary: #000000`; `--bg-inverted: #FFFFFF` + `--text-on-inverted: #000000`; `--text-primary: #FFFFFF`; `--text-secondary: #ADADAD`; `--text-success: #9999FF`; `--text-error: #FF0000`; `--border-default: #FFFFFF`; `--border-success: #9999FF`; `--border-error: #FF0000`; `--shadow-sm: 4px 4px 0 0 #FFFFFF`; `--shadow-md: 8px 8px 0 0 #FFFFFF`; `--highlight: #FFFF00` with `#000000` text in both themes.
- shape: `--radius-sm: 0`, `--radius-md: 0`, `--radius-lg: 0` (zero rounded corners everywhere); `--border-width: 4px`; `--shadow-sm: 4px 4px 0 0 #000000`; `--shadow-md: 8px 8px 0 0 #000000` (hard offset, zero blur); `--spacing-gap: clamp(1rem, 3vw, 2rem)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: `--transition-fast: 60ms`; `--transition-normal: 120ms`; `--ease-standard: steps(2, end)` (abrupt mechanical snaps); CSS `@keyframes translateX` marquee; `steps()` modal snap-in from `translate(0, -16px)`; disable marquee, transitions, and transforms under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Space Mono', 'Courier New', monospace` (400/700); `--font-display: 'Archivo Black', 'Arial Black', sans-serif`; loaded via Google Fonts `<link>` (overrides system-font source spec while keeping fallbacks).
- scale: Hero `<h1>` `clamp(3rem, 12vw, 9rem)` (`letter-spacing: -1px`, each line in own `<span>` with distinct offset class); section headings `clamp(1rem, 3vw, 2.5rem)` in `--font-display`, `letter-spacing: -1px`; body monospace `line-height: 1.5`.
- icons: Google Material Symbols Outlined (`dark_mode`, `light_mode`, `close`, `check`, `error`, `expand_more`) inside square 4px-bordered boxes, `border-radius: 0`, `currentColor`.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--danger`, `.btn--inverted`, `.btn--loading`, `.btn--success`, `.btn--error`; uppercase monospace 700, `4px` border, `0` radius, `--shadow-md`, `background: var(--primary); color: var(--bg-primary)`; hover presses into shadow `translate(4px, 4px)` shrinking shadow to `4px 4px 0`; focus-visible `4px solid var(--accent-blue)`, `outline-offset: 4px`; active `translate(8px, 8px); box-shadow: none`; `.btn--loading` renders rotating 4px-bordered square CSS spinner; `.btn--danger` `background: #FF0000; color: #000000;` with theme border/shadow.
- card: `.card`, `.card--featured`, `.card--skeleton`, `.card--empty`; `4px` border, `--shadow-md`, `border-radius: 0`; hover `translate(-2px, -2px)` + larger offset shadow; focus-within border switches to `var(--accent-blue)`; `.card--skeleton` uses `steps()` blink alternating `--bg-primary`/`--secondary`; `.card--empty` uses bordered icon square + `"NOTHING HERE. YET."`.
- other: `.input` square monospace block, `4px` black border, no shadow, uppercase label, focus `4px var(--accent-blue)` ring; `.highlight` (`background: var(--highlight); padding: 2px 6px;`); BEM + closed utilities (`.container`, `.section`, `.highlight`, `.visually-hidden`).

## SECTIONS
- header: Sticky, `4px` `border-bottom`; "SKIP TO CONTENT" first focusable link; `--font-display` wordmark; underlined nav links (hover/focus swaps in `--highlight` yellow block); "MANIFESTO" modal trigger; `dark_mode`/`light_mode` toggle.
- hero: Full-viewport flex column; giant multi-line `<h1>` with staggered `<span>` offset classes; one keyword in `.highlight`; monospace meta line; primary `.btn` + underlined secondary link; stark `#FF0000` accent block.
- features: Prefixed `[ 02 / FEATURES ]`; 3 `.card`s in 3-column CSS Grid (1-column <768px) with bordered Material icon square, `--font-display` title, monospace copy, `"MORE ->"` underlined link.
- how_it_works: Semantic `<ol>` of 3 steps; giant `01 / 02 / 03` `--font-display` numerals, exposed `4px` top borders, monospace instructions.
- testimonials: 3 `<figure>`+`<blockquote>`+`<figcaption>` quote cards with `4px` borders, one inverted (`--bg-inverted` + `--text-on-inverted`), underlined attribution links.
- pricing: 3 `.card--pricing` tiers; middle `.card--featured` with `background: var(--highlight)`, `"MOST BRUTAL"` tag, `.btn--inverted`; oversized monospace prices; `check` feature lists.
- faq: Native `<details>`/`<summary>` bordered rows, marker hidden, rotating `expand_more` (`180deg` on `[open]`).
- cta: Inverted block (`--bg-inverted` + `--text-on-inverted`), oversized headline, email `.input-group` (`.btn--loading` -> `role="alert"` error or `.btn--success` + `.toast`).
- footer: `4px` `border-top`; Product/Company/Legal underlined link columns, "MANIFESTO" link, small print, copyright, `"BACK TO TOP"` link.
- extra: Marquee Divider (`aria-hidden="true"`, `4px` `border-block`, scrolling CSS `@keyframes translateX` uppercase slogan); Manifesto Modal (`.modal`, `rgba(0,0,0,0.85)` or CSS diagonal hatch `repeating-linear-gradient` backdrop, `steps()` snap animation, numbered anti-design manifesto, loading/success/error CSS states); Toast (`.toast`, fixed bottom-left, `4px` border + hard shadow, `--z-toast`, auto-dismiss + `close` button).

## DO / DONT
- do: Separate every section with `4px` borders and prefix with monospace index label (`[ 02 / FEATURES ]`); restrict deliberate misalignment (`translate`/`rotate(-1deg)`) to display headings, decorative blocks, and labels; enforce `0` border-radius and hard blur-free shadows everywhere.
- dont: Never apply misalignment transforms to interactive controls or alter DOM/focus order; never use rounded corners, blurred shadows, smooth easing, `#808080` for readable text, or `#FF0000` for small body text on white.
