# THEME: Voxel Art
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Voxel Art; 3D cubes as pixels, blocky charming forms, bright toy-like palette, isometric CSS voxel dioramas, hard offset cube shadows, chunky solid outlines, top-face highlight gradients; strictly 0px radius, zero blur, zero soft gradients
- brand: "VoxelForge" (browser-based voxel art studio, Minecraft/MagicaVoxel-adjacent); playful, crafty, confident English copy; zero lorem ipsum

## TOKENS
- light: `:root`; `--color-bg: #a8e0f0` (sky blue, never white); `--color-surface: #ffffff` (declared exception for card/nav surfaces only); `--color-surface-strong` / `--color-bg-secondary: #eef7fb`; `--color-border` / `--color-border-default: #16324a`; `--color-text` / `--color-text-primary: #16324a`; `--color-text-muted` / `--color-text-secondary: #3b5a72`; `--color-primary: #ff6b3d` (`--color-on-primary: #16110c`); `--color-accent: #2fbf71` (`--color-on-accent: #0a2416`); `--color-yellow: #ffc93c` (`--color-on-yellow: #16324a`); `--color-text-success: #15734a`; `--color-text-error: #b3362e`; `--color-border-success: #1a8f55`; `--color-border-error: #b3362e`
- dark: "night diorama" moonlit navy under `.dark` and `@media (prefers-color-scheme: dark) { :root:not(.light) }` (`localStorage` key `voxelforge-theme`); `--color-bg: #141f33`; `--color-surface: #1d2b42`; `--color-surface-strong: #273a58`; `--color-border: #a8d8ec`; `--color-text: #eef7fd`; `--color-text-muted: #a9c4d9`; `--color-primary: #ff6b3d`; `--color-accent: #2fbf71`; `--color-yellow: #ffc93c`; `--color-text-success: #6fdcae`; `--color-text-error: #ff9d8f`; `--color-border-success: #2fbf71`; `--color-border-error: #ff6b5e`
- shape: `--radius-sm/md/lg/pill: 0px`; `--shadow-sm: 3px 3px 0 var(--color-border)`, `--shadow-md: 5px 5px 0 var(--color-border)`, `--shadow-lg: 8px 8px 0 var(--color-border)`; `--space-1: 4px`, `--space-2: 8px`, `--space-3: 12px`, `--space-4: 16px`, `--space-6: 24px`, `--space-8: 32px`, `--space-12: 48px`, `--space-16: 64px`, `--space-24: 96px`, `--spacing-gap: var(--space-4)`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`; signature: `--voxel-top: linear-gradient(180deg, rgba(255,255,255,0.55) 0 30%, transparent 30%)`, `--voxel-side: 4px solid var(--color-border)`, `--pixel-notch: 8px`
- motion: `--ease-standard: steps(4, end)` (signature stepped motion); `--transition-fast: 0.1s`, `--transition-normal: 0.2s`; diorama bob `translateY` +-4px ~2.4s `steps(6, end)` infinite alternate; `prefers-reduced-motion` disables all animations/transforms globally

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect` + `display=swap`; `--font-sans` / `--font-base: 'Space Grotesk', 'Segoe UI', sans-serif` (500, 700); `--font-display: 'Press Start 2P', 'Space Grotesk', monospace` (400); `--font-mono: 'VT323', ui-monospace, monospace` (400)
- scale: `--text-xs: 0.75rem`, `--text-sm: 0.875rem`, `--text-base: 1rem`, `--text-lg: 1.125rem`, `--text-xl: 1.375rem`, `--text-2xl: 1.75rem`, `--text-3xl: 2.25rem`, `--text-4xl: 2.75rem`, `--text-5xl: 3.5rem`; fluid `clamp()` hero H1
- icons: Google Material Symbols **Sharp variant with FILL 1** (`.icon { font-variation-settings: 'FILL' 1, 'wght' 400, 'GRAD' 0, 'opsz' 24 }`); `view_in_ar`, `download`, `groups`, `star`, `check`, `close`, `expand_more`, `menu`, `dark_mode`/`light_mode`, `arrow_upward`, `error`

## COMPONENT OVERRIDES
- btn: Default `--color-yellow` (`--color-on-yellow`) + `--voxel-top` + `--voxel-side` + `--shadow-sm`; `.btn--primary` `--color-primary` (`--color-on-primary`); hover `translate(-2px,-2px)` + `--shadow-md`; active `translate(3px,3px)`, `box-shadow: none`; focus-visible `3px solid var(--color-primary)` offset 3px; `.is-loading` hides text (`visibility: hidden`) with centered rotating square CSS spinner (`steps(8, end)`); `.btn--success` (`--color-accent`/`--color-on-accent` + `check`), `.btn--error` (`--color-border-error` + `--color-text-error` + `error`); `.btn-danger` error border + error text on surface
- card: `--color-surface`, `--voxel-side`, `--shadow-lg`, `::before` 10px top `--voxel-top` strip; hover `translate(-2px,-2px)` + shadow growth; `:focus-within` border `--color-primary`; `.card--skeleton` flat hard-edged repeating-gradient sweep (no blur)
- other: Clean custom CSS organized in `@layer tokens, base, components, sections, utilities;` (implement mandatory base sheet `.nav`, `.btn`, `.card`, `.input`, `.badge`); `.badge` `--color-accent`/`--color-on-accent`, `2px solid var(--color-border)`, 0px radius; `.voxel-cube` pure-CSS 3-face `clip-path` polygons (top `50% 0, 100% 25%, 50% 50%, 0 25%` lightest, left `0 25%, 50% 50%, 50% 100%, 0 75%` mid, right `50% 50%, 100% 25%, 100% 75%, 50% 100%` darkest, upper-left lighting via `color-mix()` or hexes); `<details name="faq">` with 90deg stepped `expand_more` rotation; no modal

## SECTIONS
- header: Sticky `.nav` (`--voxel-side`, `--shadow-md`), mini `.voxel-cube` + "VOXELFORGE" wordmark, smooth-scroll links (Features, How It Works, Pricing, FAQ), theme toggle, mobile `menu` dropdown (`--z-dropdown`, `Esc` closes); `scroll-margin-top` on sections
- hero: 2-col flex (stacks mobile); left: `.badge`, Press Start 2P fluid `clamp()` H1, muted Space Grotesk subtitle, `.btn--primary` "Start building free" (`#pricing`) + `.btn` "See how it works" (`#how`), VT323 stats ("1.4M cubes placed · 12,000 builders"); right: `aria-hidden` CSS isometric diorama of 6-12 `.voxel-cube`s (floating grass platform, orange-trunk/green-leaf tree, yellow cloud cube; 1-2 bobbing cubes)
- features: 3-col -> 1-col grid of `.card`s; square `--voxel-side` + `--shadow-sm` icon tile cycling yellow/primary/accent (`view_in_ar`, `download`, `groups`), Space Grotesk 700 title, muted copy
- how_it_works: Flex row -> vertical mobile; square Press Start 2P number tiles (`01/02/03` on cycling palette fills), title, copy ("01 Pick your canvas -> 02 Stack your cubes -> 03 Export & share"); desktop flat `repeating-linear-gradient` dashed pixel divider
- testimonials: 3 cards; 5 filled `star`s, Space Grotesk quote, dashed divider, square palette-filled avatar tile with VT323 initials, name + muted role
- pricing: 3 `.card`s; middle tier featured (`.badge` "MOST POPULAR", `--shadow-lg`, `translateY(-8px)` on >=768px, `.btn--primary`); large VT323 prices + "/month"; `check` (`--color-text-success`) & muted `close` feature rows; outer tiers `.btn` -> `#cta`
- faq: 4-6 `<details name="faq">` cards styled as voxel cards under H2
- cta: Full-bleed `--color-surface-strong` band, `--voxel-side` top/bottom, Press Start 2P headline, email `.input-group` (row -> col mobile, visible label, `.btn--primary`, ~800ms loading -> success "Cube reserved - check your inbox." + cleared input)
- footer: `--color-surface` + top `--voxel-side`; top: mini `.voxel-cube` + wordmark, 1-line blurb, 44px square social icon buttons; middle: 3 columns (Product, Resources, Company); bottom: `© <year> VoxelForge`, "Made of 100% cubes.", back-to-top (`arrow_upward`)

## DO / DONT
- do: Pair bright fills (`--color-primary`, `--color-accent`, `--color-yellow`) with `--color-on-*` dark text; contrast-validate both modes (>=4.5:1); keep strict BEM naming
- dont: Load Tailwind CDN or mix utility classes into HTML; use `border-radius > 0`, blur shadows, soft gradients (except `--voxel-top`), modals, external images, or inline SVGs
