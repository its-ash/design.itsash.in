# THEME: Retro Travel Poster
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1930s-60s vintage mid-century screen-printed tourism poster; flat, warm, illustrative, bold 2px ink borders, hard offset letterpress shadows
- brand: Invent one fictional vintage adventure travel company (e.g. "The Wanderpost - Small-Group Expeditions", scenic rail journeys, guided tours) in nostalgic adventurous English copy; no lorem ipsum

## TOKENS
- light: "Warm Paper" default; `--primary:#A83E36` (Rust Red); `--secondary:#5B8A72` (Forest Green); `--bg-primary:#F3EAD3` (Warm Paper); `--bg-secondary:#EAE0C4` (deeper paper); `--text-primary:#3E2F26` (Dark Brown); `--text-secondary:#6E5A48`; `--text-success:#3F6B52`; `--text-error:#8C3129` (distinct from `--primary`); `--border-default:#3E2F26` (2px print frame); `--border-error:#8C3129`; `--border-success:#3F6B52`; extras `--accent-tan:#E8B67C` (sun disc), `--accent-sand:#D4A574` (dunes), `--ink:#3E2F26`; no pure `#ffffff` (use `#fefefe` max if needed)
- dark: "Starlit Night" (`.dark` + `@media (prefers-color-scheme: dark)`, persisted in `localStorage` as first action in `script.js`); `--bg-primary:#241B15`; `--bg-secondary:#3E2F26`; `--text-primary:#F3EAD3`; `--text-secondary:#CDBB97`; `--primary:#C9584C`; `--secondary:#7FA98F`; `--accent-tan:#E8B67C`; `--border-default:rgba(243,234,211,0.4)`; near-black offset shadows; hero landscape re-skins (night sky, pale moon sun) via variables only
- shape: `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm:3px 3px 0 rgba(62,47,38,0.25)`, `--shadow-md:6px 6px 0 rgba(62,47,38,0.3)` (hard offset letterpress shadows only, zero blur); `--spacing-gap:1.5rem`; `--z-dropdown:1000`, `--z-modal:1100`, `--z-toast:1200` (sticky header below dropdown, e.g. 900)
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` adds `.is-visible` (`translateY(12px)` fade-in with staggered delays; hero staggers on load); `prefers-reduced-motion` disables reveals/transforms, keeps instant opacity

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Abril Fatface'` (oversized headlines); `--font-base:'Libre Franklin'` (body); `--font-accent:'Bebas Neue'` (uppercase letter-spaced eyebrows, step numerals, ticket stamps, buttons)
- scale: fluid `clamp()` typography
- icons: Google Material Symbols (Rounded) (`dark_mode`, `light_mode`, `menu`, `expand_more`, `check`, train/plane/compass); no external images/photos; avatars are CSS initial circles; exception: non-interactive decorative landscape layers (sun, mountains, dunes, waves, clouds) may use inline SVG shapes and/or CSS `clip-path`

## COMPONENT OVERRIDES
- btn: Bebas Neue uppercase with letter-spacing, 2px solid border, hard offset shadow; `.btn--primary` (`--primary` bg, `--bg-primary` text, `--ink` border), `.btn--secondary` (transparent, 2px `--text-primary` border), `.btn--danger` (deep rust fill); hover `translate(-2px,-2px)` + larger shadow offset; active `scale(0.97)` + zero shadow offset; focus-visible 3px ring in `--secondary` (light) / `--accent-tan` (dark) with 2px offset
- card: `--bg-secondary`, 2px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; focus-within border shifts to `--primary`
- other: one subtle paper-grain overlay allowed via fixed `pointer-events:none` pseudo-element repeating dot/noise pattern (CSS or SVG data-URI) at opacity <= 0.06; ticket-edge, zigzag, or wave `clip-path` section dividers alternating palette colors; modal backdrop `rgba(58,43,34,0.6)`; Tailwind CSS CDN for structural layout utilities only; BEM naming in `style.css`

## SECTIONS
- header: sticky (below `--z-dropdown`), `--font-display` wordmark, section anchors, `dark_mode`/`light_mode` toggle, primary CTA, mobile `menu` hamburger -> dropdown at `--z-dropdown`
- hero: full-viewport layered `clip-path` landscape (Warm Paper sky, Warm Tan sun disc, Forest Green & Dark Brown mountains, Sandy Tan dunes, z-index stacked, scale/clip reveal on load), eyebrow label, Abril Fatface headline, lede, primary + secondary CTAs, staggered vintage fade-in
- features: 3 cards (1->3 col) with circular Material Symbol badge on Rust Red or Forest Green, title, description
- how_it_works: 3 steps with Bebas Neue `01`/`02`/`03` numerals, dashed route connector with travel Material Symbol marker (train/plane/compass), icon + title + copy
- testimonials: 3 postcard-styled cards with stamp-corner element, oversized quote mark, quote, CSS initial-circle avatar, name + role
- pricing: 3 tiers; middle featured with Rust Red / Warm Paper "Most Popular" ribbon, thicker border, slight elevation; `check` feature lists (`align-items:flex-start` commented exception); per-tier CTA
- faq: 5-6 real booking/cancellation/group-size/destination Q&As; `expand_more` rotates 180deg; CSS grid-template-rows/max-height animation
- cta: full-bleed Forest Green (`--secondary`) band with Warm Paper text, decorative `clip-path` edge, Abril Fatface headline, inverted primary button (Warm Paper bg, Forest Green text), and/or newsletter email form
- footer: Dark Brown background with Warm Paper text in both themes (deeper in dark mode), brand + tagline, secondary link columns (About, Tours, Journal, Help, Privacy, Terms), Material Symbol social icons, copyright, underline-offset link hover

## DO / DONT
- do: maintain flat screen-printed look with hard offset shadows and `clip-path` landscape/dividers; init `localStorage` theme as first action in `script.js`
- dont: use any color gradients; use soft/blurred shadows or large border radii; use external photos or inline SVG UI icons; use pure `#FFFFFF`
