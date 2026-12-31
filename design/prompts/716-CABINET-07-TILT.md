# THEME: CABINET 07 - TILT
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1990s arcade retro; pixel type, CRT glass, neon glow, deep purple gradients, light-mode soft dual-shadow neumorphism
- brand: CABINET 07 - TILT arcade experience; original English arcade-voice copy ("PRESS START", "PLAYER 1 READY", "INSERT COIN"); Light default, Dark mode mandatory; Tailwind CSS via CDN for layout utilities + `style.css` BEM component classes (`.btn`, `.card`, `.input-group`, `.section`, `.badge`, `.skeleton`)

## TOKENS
- light: `--primary:#2a2140; --secondary:#3a2b5e; --bg-primary:#efe9f7; --bg-secondary:#fefefe; --text-primary:#171226; --text-secondary:#4a3f66; --text-success:#0f7a3d; --text-error:#c92a4a; --border-default:#cfc4e8; --border-success:#35a06a; --border-error:#e05c75; --glow-a:#9d7bff; --glow-b:#ff4fd8; --glow-c:#4ffcff; --scanline-color`
- dark: `--primary:#3a2b5e; --secondary:#241a40; --bg-primary:#0b0913; --bg-secondary:#171226; --text-primary:#f2ecff; --text-secondary:#b3a6d9; --text-success:#5be49b; --text-error:#ff7a8f; --border-default:#3a2b5e; --border-success:#2f9e63; --border-error:#b2334c`
- shape: `--radius-sm:2px; --radius-md:4px; --radius-lg:8px`; light `--shadow-sm`/`--shadow-md` soft dual neumorphic shadows (light top-left highlight + dark bottom-right shade on `--bg-primary`); dark `--shadow-sm`/`--shadow-md` subtle outer-glow shadows; optional pixel-step border (`box-shadow: Npx Npx 0`); `--spacing-gap; --z-dropdown:1000; --z-modal:2000; --z-toast:3000`
- motion: `--transition-fast; --transition-normal; --ease-standard; --ease-pixel:steps(4, end)`; keyframes `blink` ("INSERT COIN"), `float` (hero cabinet), marquee `translateX` infinite (pauses on hover), `.skeleton` shimmer, IntersectionObserver `.is-visible` staggered reveal via `--ease-pixel`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `"Press Start 2P"` -> `--font-display`; `"Chakra Petch"` -> `--font-base`
- scale: fluid `clamp()` sizing; `--font-display` strictly on headings, badges, and short button labels; `--font-base` on all body copy; hero headline gradient text via `background-clip: text` + neon `text-shadow`
- icons: Google Material Symbols exclusively (`star`, `check`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `--font-display` labels, hard pixel-step shadow or glow ring; hover intensifies glow (`--glow-a`/`--glow-b`); active `translate(2px, 2px)` collapsing pixel shadow or `scale(0.97)`; `.btn-primary` (solid purple + neon glow), `.btn-ghost`, `.btn-danger` (distinct in both themes)
- card: `--bg-secondary`, border + light neumorphic `--shadow-sm` / dark glow shadow; hover `translateY(-2px)` + glow border shift; testimonials demonstrate `.skeleton` shimmer -> JS data-array render (`aria-live="polite"`) + empty-state fallback (Material Symbol + guidance text)
- other: `.input-group` neumorphic dual shadows, valid adds `check` icon, feedback copy ("PLAYER 2 ADDED - check your inbox" / "Continue? Insert a valid email"); pricing "Full details" modal at `--z-modal` with loading -> content -> success/error states; FAQ `grid-template-rows: 0fr -> 1fr` + rotating chevron; `mix-blend-mode: screen` decorative only

## SECTIONS
- header: sticky; logo, anchor nav to all sections, mobile hamburger (Material Symbol), theme toggle (`aria-pressed`, dynamic `aria-label`)
- hero: gradient `background-clip: text` headline + neon glow, subheadline, dual CTAs, CSS-only arcade cabinet (`aspect-ratio: 4/3`, radial/linear palette gradients, `repeating-linear-gradient` scanline pseudo-element, `mix-blend-mode: screen` glow `aria-hidden="true"`, blinking "PRESS START", `float`)
- extra: neon ticker strip after hero: infinite `translateX` marquee ("HIGH SCORE * INSERT COIN * ..."), `aria-hidden="true"`, pauses on hover
- features: 3 cards (Material Symbol icon, title, copy)
- how_it_works: 3 steps with pixel-styled numbered badges + connecting line
- testimonials: 3 quote cards with `star` ratings and icon avatars, hydrated from JS array via skeleton loading
- pricing: 3 tiers; middle tier highlighted as "MOST PLAYED" with neon glow; each tier has CTA + "Full details" modal trigger
- faq: accessible animated accordion (5-6 questions)
- cta: glowing gradient panel with email-capture `.input-group` form
- footer: secondary columns (Product, Company, Support), Material Symbols social icons, theme toggle, copyright with auto-updating year

## DO / DONT
- do: keep radii small (`2px/4px/8px`); use `#fefefe` instead of `#ffffff`; use Flexbox, `mix-blend-mode`, keyframes, gradients, box/text shadows, `aspect-ratio`; disable marquee, blink, float, scanlines under `prefers-reduced-motion` (reveals opacity-only)
- dont: use `"Press Start 2P"` on body text; hardcode theme colors in Tailwind utilities; use pure `#ffffff`
