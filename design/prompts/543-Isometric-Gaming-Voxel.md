# THEME: Isometric Gaming / Voxel
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Isometric projection, voxel-style, Minecraft-esque, floating platforms, gamified, pixel-3D, step-down progression, playful 3D, 2020s Gaming Culture
- brand: Coherent fictional voxel world-building/game-creation platform ("build worlds, one block at a time" messaging); original playful gamer-flavored English copy; zero lorem ipsum

## TOKENS
- light: "Overworld" `:root`; `--primary: #69F0AE` (mint green); `--secondary: #80DEEA` (aqua); `--bg-primary: #E8F0FE` (sky blue); `--bg-secondary: #fefefe` (never `#ffffff`); `--text-primary: #5D4037` (warm brown); `--text-secondary: #8D6E63`; `--text-success: #2E7D32`; `--text-error: #C62828`; `--border-default: #5D4037`; `--border-error: #C62828`; `--border-success: #2E7D32`; `--accent-peach: #FFCCBC`; `--accent-yellow: #FFF59D`; `--accent-pink: #F48FB1`; `--accent-lavender: #B39DDB`
- dark: "Night Biome" under `.dark` and `@media (prefers-color-scheme: dark)`; `--bg-primary: #141522`; `--bg-secondary: #1F2130`; `--text-primary: #F3F0FA`; `--text-secondary: #B9B4CC`; `--voxel-shadow: rgba(0,0,0,0.55)`; deeper soft shadows; reduced-opacity `--border-default` on dark cards; pastel accents (mint, aqua, pink, lavender) remain as glowing neon voxel colors
- shape: `--radius-sm/md/lg: 0` (blocky pixel-perfect edges); `--voxel-shadow: rgba(93, 64, 55, 0.85)`; `--shadow-voxel: 6px 6px 0 var(--voxel-shadow)`; `--shadow-sm: 0 8px 20px rgba(179, 157, 219, 0.30)`; `--shadow-md: 0 14px 34px rgba(179, 157, 219, 0.40)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`, `--ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1)`; `@keyframes float` (`translateY(0)` <-> `-10px`, staggered `0s-4s` delay, infinite alternate ease-in-out); step-down `IntersectionObserver` reveal (`opacity: 0; transform: translateY(24px)` -> `.is-visible` with `transition-delay: calc(var(--step-index) * 120ms)`); `prefers-reduced-motion` disables float, bounce, reveal-translate, and iso scene animation

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-display: "Press Start 2P", monospace` (logo, headlines, section/card titles, sparingly at reduced sizes for legibility); `--font-base: "Inter", sans-serif` (body)
- scale: Fluid `clamp()` sizing
- icons: Google Material Symbols; `sports_esports`, `rocket_launch`, `diamond`, `construction`, `terrain`, `extension`, `emoji_events`, `bolt`, `auto_awesome`, `star`, `check`, `close`, `expand_more`, `menu`, `person`, `light_mode`, `dark_mode`

## COMPONENT OVERRIDES
- btn: 0px radius, 2px solid border; default `box-shadow: 0 6px 0 <darker fill shade>`; hover `translateY(-2px)` + `0 8px 0` with `--ease-bounce`; active `translateY(6px)` + shadow `0` (physical block press); focus-visible `3px solid accent` offset 2px; `.btn-primary` (mint fill, Warm Brown text), `.btn-secondary` (aqua/peach, dark text), `.btn-outline`, `.btn-danger`
- card: `--bg-secondary`, 2px solid `--border-default`, combined `--shadow-voxel` + `--shadow-sm`, 0px radius; hover `translateY(-2px)` or bounce (`--ease-bounce`) + shadow growth; `:focus-within` border shifts to accent
- other: `.input` 0px radius, 2px border, inset voxel shadow on focus; `.iso-scene` CSS Grid permitted ONLY inside decorative isometric hero scene (`transform: rotateX(60deg) rotateZ(45deg)` inside `perspective`, `aria-hidden="true"`, `pointer-events: none`); CSS 3D voxel cubes (light top, mid right, dark left faces) or stacked blocks with `--shadow-voxel`; `.toast` fixed `--z-toast` `aria-live="polite"` slide-in with auto-dismiss + close btn

## SECTIONS
- header: Sticky flex header; CSS voxel-cube logo + Press Start 2P wordmark, nav links, voxel-block theme toggle (`light_mode`/`dark_mode`), primary CTA; <768px `menu` icon toggles slide-down flex panel (`Esc` closes)
- hero: 2-col flex (stacks mobile); left: eyebrow badge, Press Start 2P headline, subcopy, dual CTAs ("Start Building" primary / "Explore Features" outline), trust row; right: isometric floating-island scene (pastel green grass top, Warm Brown dirt sides, 3-5 orbiting floating mint/peach/yellow/lavender cubes, optional CSS voxel character, radial pastel/night ambient glow; scales down or reduces voxel count <640px)
- features: 3 `.feature-card`s; Material icon inside colored voxel tile (mint/aqua/lavender), small Press Start 2P title, body copy; step-down reveal stagger
- how_it_works: Step-down progression layout: 3 descending isometric floating platforms on desktop (step 1 highest -> step 3 lowest via `margin-top` or `translateZ` on decorative platforms); vertical stack with dotted voxel path on mobile; numbered voxel badge (`01`/`02`/`03`), Material icon, title, copy, `--step-index` reveal
- testimonials: 3 quote cards with rotating pastel accents; CSS voxel-block avatars with `person` icon or pixel initials; quote, name, gamer handle/role, 5 repeated `star` icons
- pricing: 3 `.pricing-card`s (e.g., Explorer / Builder / Worldsmith); middle featured ("Most Popular" voxel badge, slight desktop lift/scale); `check` icons (unavailable: `close` icon + strikethrough); "Select Plan" CTA opens confirmation modal
- faq: 5-6 `.faq-item` button-triggered accordions (`aria-expanded`, `aria-controls`), 180deg rotating `expand_more`, CSS height/grid transition
- cta: Full-width pastel (light) / night (dark) gradient band, Press Start 2P headline, newsletter `.input-group`, decorative floating background voxels; submit triggers loading -> success button + fixed `.toast`
- footer: Brand (voxel logo + tagline), secondary columns (Product, Resources, Company), Material icon social links, copyright + legal links
- extra: Plan-Confirmation Modal (triggered by Pricing "Select Plan"): opening/open/loading/success/error/closing states, `close` icon, focus trap & return

## DO / DONT
- do: Pair pastel fills (`--primary`, `--accent-yellow`, `--secondary`, `--accent-peach`) with dark text (`--text-primary` Warm Brown or near-black); use pastel text only on dark backgrounds; separate `index.html`, `style.css`, `script.js` with single deferred script (`script.js` applies stored theme first)
- dont: Apply isometric `rotateX/rotateZ` transforms to text, buttons, inputs, or any interactive control; use pastel-on-pastel text; use rounded corners (`border-radius > 0`), emoji-as-icons, inline SVGs, or external images
