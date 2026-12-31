# THEME: Creative AI Style (Generative AI Art & Illustration Tool)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: artistic, innovative, user-empowering; 2026+ Creative AI Revolution; keywords: creative, AI, generative, design, art, innovation, intuitive, powerful, vibrant, seamless
- brand: invented generative AI art & illustration platform; all copy in English

## TOKENS
- light: `--primary:#FF0000` (Creative Red); `--secondary:#800080` (Purple); `--bg-primary:#fefefe`; `--bg-secondary:#F8F8F8`; `--text-primary:#2D2D2D`; `--text-secondary:#5C5C5C`; `--border-default:#E0E0E0`; hero/section bg `linear-gradient(to bottom right,#F8F8F8,#fefefe)`; `#FFFFFF` allowed only on small accent surfaces (button labels, logo marks on dark surfaces), never large backgrounds; neon decorative accents (gradient stops, glows, borders): `--accent-cyan:#00FFFF`, `--accent-green:#00FF00`, `--accent-orange:#FFA500`; light-bg text-safe variants: `--accent-cyan-text:#007A8A`, `--accent-green-text:#008A00`, `--accent-orange-text:#B87500`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: `--primary:#FF0000`; `--secondary:#B366B3` (lightened for contrast); `--bg-primary:#161616`; `--bg-secondary:#2D2D2D`; `--text-primary:#F5F5F5`; `--text-secondary:#A9A9A9`; `--border-default:#3D3D3D`; neon accents usable directly on dark surfaces; deeper shadows in dark mode; `.dark` + `@media (prefers-color-scheme: dark)`
- shape: `--radius-md:8px` (plus `--radius-sm`, `--radius-lg`); `--shadow-md:0 5px 15px rgba(0,0,0,0.1)` (plus `--shadow-sm`); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-normal:all 0.3s ease-in-out` (plus `--transition-fast`, `--ease-standard`); `.creative-gradient` animated multi-stop gradient (red -> purple -> cyan, `background-size:200%`, keyframed position); `.ai-transform-animation` keyframed shimmer sweep + hue-rotate/gradient shift; IntersectionObserver `.is-visible` reveals; disable all keyframe/reveal animations under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk','Helvetica Neue',Arial,sans-serif`; `--font-base:'Inter','Helvetica Neue',Arial,sans-serif` (`Helvetica Neue, Arial, sans-serif` strictly as fallback)
- scale: fluid `clamp()` typography; Space Grotesk display/headings; Inter body
- icons: Google Material Symbols Outlined exclusively; header theme toggle swaps `dark_mode`/`light_mode`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (red gradient, white label), `.btn--secondary` (dark gray/purple), `.btn--ghost` (outline), `.btn--danger` (defined & visually distinct in both themes even if unused); `.is-loading`, `.is-success`, `.is-error`
- card: `.card` on `--bg-secondary`, `--border-default`, `--radius-md`, `--shadow-sm`; `.card--skeleton` shimmer used in hero "Generate" demo (skeleton -> transform sweep -> reveal); `.empty-state` used in drag-and-drop zone
- other: clean custom CSS with strict BEM (`block__element--modifier`); only non-BEM globals permitted: `.creative-gradient`, `.ai-transform-animation`, `.is-*` state hooks, `.dark`; accent switcher widget (4 swatches: red, cyan, purple, orange) remapping `--primary` + `localStorage` persistence + `aria-label` + `aria-pressed` + toast at `--z-toast`; modal optional

## SECTIONS
- header: sticky with backdrop blur; smooth-scroll nav links; theme toggle (`aria-live` announcement); 4-swatch accent customizer; mobile hamburger panel at `--z-dropdown` with `Esc` close
- hero: headline + subheadline; dual CTAs ("Start Creating" primary / "See How It Works" secondary); interactive before/after comparison slider (pure CSS artwork: grayscale "Before" vs vibrant "After"; `role="slider"`, `aria-valuemin="0"`, `aria-valuemax="100"`, live `aria-valuenow`, pointer drag + keyboard arrows +-5%/Home/End, >=44px handle, visible Before/After labels); "Generate" demo trigger (`.card--skeleton` -> `.ai-transform-animation` -> reveal); trust strip (e.g. "10M+ artworks created")
- features: 3 cards: Text-to-Art Generation, Style Transfer Studio, Drag-and-Drop Sketch Upgrade (Material Symbols Outlined icon, title, real copy); interactive dashed drag-and-drop zone (default -> dragover highlight + icon change -> valid drop preview + success border -> invalid error border + message; click/Enter/Space opens file picker; `aria-live` announcements)
- how_it_works: 3 numbered steps (Drop your sketch or type a prompt -> AI transforms it -> Export & share) with CSS connector visuals; vertical stack on mobile
- testimonials: 3 quote cards with CSS gradient initials avatars (no external images), names, roles
- pricing: 3 tiers (Free / Pro / Studio); middle tier featured with "Most Popular" badge; check-icon feature lists, prices, CTAs
- faq: accordion (>=5 real product questions), `aria-expanded`/`aria-controls`, rotating chevron icon, CSS height/opacity transition
- cta: `.creative-gradient` panel with headline and `.input-group` email capture form
- footer: brand + tagline; columns (Product, Company, Legal); social icon links; copyright; back-to-top link

## DO / DONT
- do: generate all showcase visuals (before/after art, avatars, step graphics) with pure CSS gradients, blend modes, and `clip-path`; remap `--primary` via 4-swatch accent customizer with `localStorage` and toast confirmation
- dont: use image files, inline SVGs, `#FFFFFF` on page/section backgrounds, or non-BEM classes outside `.creative-gradient`, `.ai-transform-animation`, `.is-*`, and `.dark`
