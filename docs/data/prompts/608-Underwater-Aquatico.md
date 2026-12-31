# THEME: Underwater / Aquatic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Infographic landing page; calming, peaceful, exploratory, marine, deep-sea; structured as a descent through ocean depth zones from sunlit shallows at top to deep abyss at footer; numbered steps, hero stat row, connected flow lines, depth-zone visual markers, cool blue illumination, light shafts, bubbles, wave motion, fish swimming, coral sway, depth layering with distance blur
- brand: Invent one coherent fictional marine-education or ocean-exploration platform with real English marketing copy (no lorem ipsum; `#` hrefs permitted only for unspecified targets like social URLs)

## TOKENS
- light: "Sunlit Shallows"; `--primary: #006994` (Ocean Blue); `--secondary: #0277BD` (Cerulean); `--bg-primary: #E0F6FF` (Light Aqua); `--bg-secondary: #fefefe` (near-white card surfaces, never `#ffffff`); `--text-primary: #0B3C5D` (Deep Navy); `--text-secondary: #01579B` (Dark Blue); `--text-success: #0B7A4B`; `--text-error: #C62828`; `--border-default: rgba(0,105,148,0.25)`; `--border-success: #0B7A4B`; `--border-error: #C62828`; `--accent-teal: #004D73`; `--accent-steel: #005885`; `--accent-cobalt: #0D47A1`
- dark: "Deep Sea" (`.dark` + `@media (prefers-color-scheme: dark)`); `--bg-primary: #0B3C5D` (Deep Navy); `--bg-secondary: #004D73` (Teal card surfaces); `--text-primary: #E0F6FF` (Light Aqua); `--text-secondary: #A9D6EA`; `--primary: #4FA8DC` (brightened Cerulean for AA contrast); `--secondary: #63B8E8`; `--text-success: #4CAF8E`; `--text-error: #EF9A9A`; `--border-default: rgba(224,246,255,0.2)`; deeper shadows (`rgba(0,0,0,0.4)`); header toggle (`light_mode`/`dark_mode`) with `aria-pressed`/`aria-label` + `localStorage` + minimal `<head>` inline theme-bootstrap snippet (single permitted inline script to prevent dark-mode FOUC)
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md` theme-aware variables; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`; documented z-scale depth layering: background gradient -> distant marine silhouettes (`filter: blur(3px)` + reduced opacity) -> mid-ground coral/plants -> content -> foreground bubbles, inside `overflow: hidden` containers; Tailwind CDN OR `@layer`/`@apply` custom CSS + BEM
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; animate only `transform` and `opacity`: `bubble-rise` (CSS radial-gradient bubbles rising + gentle horizontal sway, staggered sizes/delays/durations), `wave-drift` (2 overlapping parallax wave layers), `fish-swim` (horizontal traverse + subtle vertical bob), `coral-sway` (+/-2deg rotation, `transform-origin: bottom center`), `light-rays` (low-opacity light-shaft gradient shifting position/opacity), IntersectionObserver scroll reveals; `prefers-reduced-motion: reduce` disables bubble/fish/wave/light-ray animations and scroll reveals while preserving hover/focus feedback

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Quicksand` (500/700) -> `--font-heading`; `Inter` (400/500/600) -> `--font-base`
- scale: fluid `clamp()` sizing, single `h1`, infographic stat row & numbered step badges
- icons: Google Material Symbols (Rounded style) for all functional UI icons (no inline SVGs/local files for icons); EXCEPTION: purely decorative marine art (sine-curve wave dividers colored via `currentColor`/CSS variables, fish since Material Symbols has no fish glyph, coral, seaweed silhouettes, bubbles) allowed as inline SVG or CSS-drawn shapes with `aria-hidden="true"` and `pointer-events: none`

## COMPONENT OVERRIDES
- btn: `--radius-md` (12px); `.btn--primary` (filled Ocean Blue), `.btn--secondary` (outlined Cerulean), `.btn--ghost`, `.btn--danger` (distinct in both themes); `.is-loading` renders CSS spinner + `aria-busy="true"`
- card: `--bg-secondary`, `--border-default`, `--shadow-sm`, `--radius-lg` (24px); hover `translateY(-2px)` + `--shadow-md`; `.skeleton` fixed-height shimmer
- other: sine-curve wave SVG/CSS dividers between major sections using `currentColor`/variables; Pricing CTAs open §4.4 modal (`--z-modal`) containing demo form + demonstrating loading -> success button states; footer newsletter `.input-group`

## SECTIONS
- header: sticky (gains translucent backdrop on scroll); `waves` icon + wordmark, anchor links to every section, theme toggle (`light_mode`/`dark_mode`), keyboard-operable mobile hamburger (`aria-expanded`, animated panel)
- hero: full-viewport underwater scene; `linear-gradient(180deg, #E0F6FF, #006994)` (Light) / `#0B3C5D -> #012A40` (Dark), `light-rays`, distant blurred fish, rising bubbles, swaying coral at base; headline + subheadline + primary CTA ("Start Exploring") + secondary CTA; infographic stat row (3 themed stats); bottom wave divider flowing into Features
- features: 3 cards; themed Material Symbols (`scuba_diving`, `explore`, `school`), title, description, staggered scroll-reveal
- how_it_works: 3 infographic steps with numbered badges (`01`/`02`/`03`) connected by flowing CSS "current" line, 1 icon + text per step; vertical flow on mobile
- testimonials: 3 `<figure>`/`<blockquote>`/`<cite>` cards; `format_quote` icon, quote, avatar (initial circle or `person` icon), name + role, `star` icon ratings
- pricing: 3 tiers with themed names (e.g. Shallows / Reef / Abyss); middle tier `.card--featured` (accent border, slight scale, "Most Popular" badge); price, `check_circle` feature list, CTA per tier opening modal; optional monthly/annual toggle (`aria-pressed`) updating prices
- faq: 5-6 themed accordion items (`<button>` `aria-expanded`/`aria-controls` + `role="region"`), CSS open/close + rotating chevron
- cta: immersive deep-gradient band (deepest visual point of page), headline + primary button + bubble accents
- footer: top wave divider; logo + tagline, 4 link columns (Product, Company, Support, Legal), Material Symbol social icons (`aria-label`), newsletter `.input-group` (`aria-live` validation), copyright

## DO / DONT
- do: permit minimal `<head>` inline theme-bootstrap script to prevent dark-mode flash; wrap decorative animated layers in `overflow: hidden` with `aria-hidden="true"` and `pointer-events: none`; verify >= 4.5:1 body and >= 3:1 large/UI contrast in both Light and Dark modes
- dont: never use `#ffffff` (use `#fefefe`); never use inline SVGs for functional UI icons; never animate properties other than `transform` and `opacity`; never let decorative marine layers overlap `--z-dropdown`/`--z-modal`/`--z-toast`
