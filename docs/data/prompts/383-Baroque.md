# THEME: Baroque
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 17th-Century Baroque luxury & editorial; dramatic, ornate, rich, theatrical, opulent, gold leaf, intense contrast, layered depth; CSS-built double borders, corner flourishes, and radial-gradient spotlights
- brand: invent one fictional Baroque maison; English luxury-editorial voice; zero lorem ipsum or unrequested placeholders

## TOKENS
- light: `--primary: #8B0000` (Deep Crimson: fills, links, interactive text); `--secondary: #DAA520` (Royal Gold: borders, ornaments, large display accents only); `--bg-primary: #FFFFF0` (Ivory, never `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary: #F7E7CE` (Champagne); `--text-primary: #0D0D0D` (Midnight Black); `--text-secondary: #4B0082` (Royal Purple); `--text-success: #046307` (Emerald); `--text-error: #C0392B`; `--border-default: #DAA520`; `--border-success: #046307`; `--border-error: #C0392B`; `--accent-interactive: #8B0000`; `--accent-sienna: #E97451` (decorative only, never body text)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` key `baroque-theme`): `--bg-primary: #0D0D0D`; `--bg-secondary: #1A0A00`; `--text-primary: #FFFFF0`; `--text-secondary: #F7E7CE`; `--text-success: #5DBB63`; `--text-error: #FF6B6B`; `--border-error: #FF6B6B`; `--accent-interactive: #DAA520` (gold carries text/interactive accents; crimson reserved for filled surfaces + ivory text); hero/spotlight `radial-gradient(ellipse, #1a0a00, #0D0D0D)`
- shape: `--radius-sm: 2px`, `--radius-md: 4px`, `--radius-lg: 8px` (sharp Baroque frames); signature border `3px double #DAA520` (`var(--border-default)`); `--shadow-gold: 0 0 40px rgba(218,165,32,0.3)`; `--text-emboss: 1px 1px 3px rgba(0,0,0,0.5)`; `--shadow-sm`, `--shadow-md` (layered, dramatic); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.25, 0.46, 0.45, 0.94)`; reduced-motion limits transitions/spinners to opacity-only

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `'Cinzel Decorative', serif` (400/700/900) -> `--font-display`; `'Cormorant Garamond', serif` (400-700 + italic) -> `--font-base`; optional `'Cinzel', serif` (eyebrows/labels/buttons) -> `--font-ui`; Tailwind (`@layer`/`@apply`) or custom CSS mapped to tokens; BEM only
- scale: sharp framing with generous padding; fluid display sizing via `clamp()`
- icons: Google Material Symbols Rounded (`diamond`, `workspace_premium`, `auto_awesome`, `theater_comedy`, `format_quote`, `star`, `check`, `close`, `menu`, `expand_more`, `dark_mode`, `light_mode`, `arrow_forward`, `progress`, `error`); all flourishes, dividers, medallions, and corner ornaments built in pure CSS (pseudo-elements, borders, gradients)

## COMPONENT OVERRIDES
- btn: Cinzel labels; `.btn--primary` crimson fill, ivory text, inner gold double border; `.btn--outline` transparent, `3px double` gold border; `.btn--gold` gold gradient fill, black text; `.btn--danger` distinct in both themes; hover brightness shift + `--shadow-gold` glow (300ms)
- card: `--bg-secondary`, `3px double var(--border-default)` frame, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + gold glow (300ms); `.card--skeleton` gold-tinted shimmer; `.card--empty`, `.card--feature`, `.card--testimonial`, `.card--pricing`, `.card--pricing-featured`
- other: newsletter `.input-group` (gold focus ring via `box-shadow`, emerald border + `check` when valid, error border + `error` icon + message); FAQ `.faq__trigger`/`.faq__panel` (300ms transition, rotating `expand_more`, gold ornamental dividers); no modal required

## SECTIONS
- header: sticky, double-gold bottom border, Cinzel Decorative wordmark, nav links (gold underline flourish on hover), theme toggle (`dark_mode`/`light_mode`), compact `.btn--primary`, mobile `menu` toggle
- hero: `min-height` near 100vh; dark `radial-gradient(ellipse, #1a0a00, #0D0D0D)` + soft gold spotlight; light warm ivory-to-champagne radial + subtle crimson glow; inset `3px double` gold frame with CSS corner flourishes; Cinzel eyebrow, Cinzel Decorative `h1` with `--text-emboss`, Cormorant subhead, primary + outline CTAs, ornamental divider, scroll cue
- features: eyebrow + Cinzel Decorative title + gold ornamental divider; 3 `.card--feature` (row -> col <768px) with gold-ringed medallion Material Symbol, Cinzel title, Cormorant copy
- how_it_works: 3 steps (row -> col); Roman numerals `I`, `II`, `III` in gold Cinzel Decorative inside ornate medallions, connected by decorative gold rule (horizontal desktop, vertical mobile)
- testimonials: 3 `.card--testimonial` (row -> col); oversized gold `format_quote`, italic Cormorant quote, gold divider, Cinzel name + muted title; optional 5 gold `star` icons (`aria-hidden="true"`)
- pricing: 3 `.card--pricing` (row -> col); middle `.card--pricing-featured` elevated scale, richer frame (double gold + `--shadow-gold` or crimson gradient header), "The Crown Jewel" Cinzel small-caps badge, `.btn--gold` CTA; theatrical Cinzel Decorative prices, emerald `check` / muted `close` lists
- faq: 5-6 Q&As in luxury-editorial voice with section heading pattern and gold dividers
- cta: full-width band, theatrical radial spotlight (gold glow dark, crimson glow light), ornate double-gold frame, Cinzel Decorative headline, short Cormorant line, large `.btn--primary`
- footer: double-gold top border; brand block (wordmark + tagline), link groups (Maison, Collection, Legal), newsletter `.input-group`, Material Symbol social links, copyright bar; gold underline on link hover

## DO / DONT
- do: tokenize all reference gradients, double borders, `--shadow-gold`, and `--text-emboss`; keep crimson fills paired with ivory text and gold text on dark surfaces only; ensure featured pricing tier stands out in both modes
- dont: use `#ffffff` as background, small gold text on light surfaces, Burnt Sienna for body text, raw inline SVGs, local icon files, emoji icons, or invent a modal
