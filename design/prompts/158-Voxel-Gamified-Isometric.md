# THEME: Voxel Gamified Isometric
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern gaming era; Playful & Youth; playful, structured, friendly; upbeat gamified voice (levels, quests, power-ups, "press start" energy); keywords: voxel, isometric, 3D, game, block, pixel, colorful, floating
- brand: original playful, youth-oriented English copy across all sections; voxel characters and avatars built strictly from styled `div` blocks + Material Symbols

## TOKENS
- light: default & primary art direction; `--primary: #448AFF` (Cube Blue: fills, icon blocks, decoration); `--primary-deep: #1565C0` (AA-safe blue for links/text on light); `--secondary: #66BB6A` (Grass Block: success fills, step accents); `--accent: #69F0AE` (Mint: primary CTA fill, highlights, glows); `--lava: #FF7043` (Lava Orange: badges, hot highlights); `--lava-deep: #D84315` (AA-safe lava for danger fills/text); `--bg-primary: #E8F0FE` (Sky-blue page bg, never white); `--bg-secondary: #fefefe` (card surfaces only); `--bg-tertiary: #DCE9FB` (alternating bands, inset panels); `--text-primary: #5D4037` (warm brown); `--text-secondary: #6D4C41`; `--text-success: #2E7D32`; `--text-error: #C62828`; `--border-default: #C7D7F5`; `--border-error: #E57373`; `--border-success: #66BB6A`
- dark: mandatory "Night World" (`@media (prefers-color-scheme: dark)` + `.dark`); `--bg-primary: #101A33`; `--bg-secondary: #1B2A4A`; `--bg-tertiary: #22345C`; `--text-primary: #E8F0FE`; `--text-secondary: #A9BEE0`; `--border-default: #31486F`; `--primary: #6EA8FF`; voxel shadows `#0A1226`
- shape: small blocky radii `--radius-sm: 4px`, `--radius-md: 8px`, `--radius-lg: 16px`; `--shadow-sm: 0 2px 4px rgba(93,64,55,.08)`; `--shadow-md: 0 6px 16px rgba(93,64,55,.14)`; `--shadow-voxel: -6px 6px 0 #C9D8F0` (buttons, blocks); `--shadow-voxel-lg: -10px 10px 0 #C9D8F0` (hero platforms); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(.34,1.56,.64,1)` (playful overshoot); `@keyframes float` (`translateY` +/-10px) with staggered `animation-delay` on islands and cubes (disabled under `prefers-reduced-motion`)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Nunito', sans-serif` (700 on buttons); `--font-display: 'Baloo 2', var(--font-base)` (Google Fonts)
- scale: fluid sizing; multi-column rows collapse below ~768px
- icons: Google Material Symbols (`dark_mode`, `light_mode`, `menu`, `close`, `progress`, `star`, `check`)

## COMPONENT OVERRIDES
- btn: `--radius-sm`, Nunito 700, `--shadow-voxel`; hover grows shadow to `-8px 8px 0` + `translate(2px, -2px)` (block lifts); focus ring via `--primary-deep`; active `scale(0.97)` + optional `translate(-2px, 2px)` collapsing shadow to 0 ("press block flush"); disabled drops shadow; `.btn--primary` uses `--accent` (`#69F0AE`) fill + `--text-primary` (`#5D4037`); `.btn--danger` uses `--lava-deep` (`#D84315`) fill + white text
- card: flex column, `--bg-secondary`, 2px `--border-default`, `--radius-md`, `--shadow-voxel`; hover `translateY(-2px)` + shadow shift; focus-within border `--primary`
- other: pure CSS isometric construction (`.iso-*`): square `div` top faces via `transform: rotateX(60deg) rotateY(0deg) rotateZ(-45deg)` + skewed child/pseudo-element side faces, `--secondary` grass tops with `--accent` edge lighting, beveled inset hard shadows (`inset 4px 4px 0 rgba(255,255,255,.35), inset -4px -4px 0 rgba(0,0,0,.15)`); voxel avatars = colored blocks (`--radius-sm`, hard shadow, edge lighting) + Material Symbol; multi-stop linear-gradients blending `--bg-primary` into mint/blue tints; Tailwind layout/spacing utilities + BEM (`is-loading`, `is-open`, `has-error`)

## SECTIONS
- header: sticky; voxel-block logo + wordmark, anchor links, theme toggle, compact `.btn--primary` CTA; mobile `menu` slide-down panel
- hero: 2 flex cols -> stack mobile; gradient sky background; left: display headline, subhead, "Start Your Quest" (`.btn--primary`) + "Watch Demo" (opens modal), trust row of voxel avatars + star rating; right: pure CSS isometric scene (1 large floating island, 2 smaller islands, 1 voxel character, 3-4 floating cubes in `--primary`/`--secondary`/`--lava`, staggered `float`, non-interactive, zero overflow)
- features: heading + subheading; 3 `.card`s with blocky Material Symbol containers rotating fills across `--primary`, `--secondary`, `--lava`
- how_it_works: game-level path of 3 steps with numbered voxel badges (01/02/03), dashed CSS border connector line (horizontal desktop, vertical mobile), alternating accent colors, optional slight vertical stagger on desktop only
- testimonials: 3 `.card`s with voxel avatar block, 5 `star` icons, quote, name + role
- pricing: 3 tiers: Starter / Adventurer (featured: "Most Popular" `--lava` badge, stronger border, slight elevation/scale, `--primary` accents) / Legend; `check` icon feature lists; featured uses `.btn--primary`, others `.btn--secondary`; "cancel anytime" microcopy
- faq: 5-6 items (`<details>/<summary>` or button ARIA accordion), full-row >=44px touch target, rotating chevron
- cta: full-width gradient banner with decorative floating voxel cubes, headline, email capture `.input-group` + feedback
- footer: brand + tagline, Product/Company/Support columns, social Material Symbols in voxel blocks, optional newsletter mini-form, copyright + legal links

## DO / DONT
- do: use `--primary-deep` (`#1565C0`) for links/text on light and `--lava-deep` for danger; keep isometric art non-interactive and overflow-safe; perfect light mode first while delivering Night World dark mode
- dont: use raw `--accent` (`#69F0AE`) or `--lava` (`#FF7043`) as text on light backgrounds; use `#ffffff` as page background; use SVGs, other icon fonts, or raster images for voxel avatars/islands
