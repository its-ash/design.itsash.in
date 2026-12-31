# THEME: Hyperpop Visuals
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2019-present, 100 gecs / SOPHIE-adjacent; oversaturated candy colors, glitch chaos, 3D chrome type, distorted display headlines, motion blur, RGB chromatic-aberration cyan/magenta split, loud/playful/youthful/internet-native
- brand: coherent fictional browser-based toolkit for hyperpop-grade visuals & motion assets; loud, ironic, playful English copy; no lorem ipsum or external images

## TOKENS
- dark: `.dark` + `@media (prefers-color-scheme: dark)`: `--bg-primary: #0d0018`, `--bg-secondary: #1a0330`, `--bg-tertiary: #290548`, `--text-primary: #fbf3ff`, `--text-secondary: #d6a9f0`, `--primary: #ff2fd0`, `--secondary: #2ff3ff`, `--lime: #c6ff2f`, `--border-default: #ff2fd0`, `--text-success: #c6ff2f`, `--border-success: #c6ff2f`, `--text-error: #ff5d5d` (hot red, distinct from magenta `--primary`), `--border-error: #ff5d5d`
- light: `:root` default (`<meta name="color-scheme" content="light dark">`): `--bg-primary: #fef6ff` (never `#ffffff`; `#fefefe` neutral baseline), `--bg-secondary: #f4eaff`, `--bg-tertiary: #ead9fb`, `--text-primary: #1a0330`, `--text-secondary: #6b2fa8`, `--primary: #ff2fd0` / `--secondary: #2ff3ff` / `--lime: #c6ff2f` kept saturated for borders/buttons/gradients, `-text` variants (`--primary-text: #c100a3`, `--secondary-text: #0087a8`) for AA text on light, `--text-success: #4d7c0f`, `--text-error: #c9184a`
- shape: `--radius-sm: 4px`, `--radius-md: 10px`, `--radius-lg: 18px`, `--radius-pill: 999px`; chromatic-aberration `--shadow-sm/md/lg` (cyan/magenta split; ~50% glow alpha in light); `--candy-gradient: linear-gradient(120deg, var(--primary), var(--secondary) 50%, var(--lime))` (always `#0d0018` text in both themes); `--glitch-text-shadow: -1px 0 var(--secondary), 1px 0 var(--primary)`; `--spacing-gap: 16px`, `--space-1..24`; `--z-nav: 40`, `--z-dropdown: 50`, `--z-modal: 100`, `--z-toast: 200`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: cubic-bezier(0.68, -0.55, 0.27, 1.55)`; glitch flicker <=3 flashes/s (slow single twitch on decorative layers only); `prefers-reduced-motion: reduce` disables marquee, glitch flicker, shimmer, hover/active transforms, smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (`--font-base`, 400-700), `Rubik` (`--font-display`, up to 900), `JetBrains Mono` (`--font-mono`, 400/700 for `// 001: FEATURES` kickers & microcopy)
- scale: `--text-xs..5xl` scale with `clamp()` for display sizes; Rubik 800/900 uppercase display headlines
- icons: Google Material Symbols Rounded only (`dark_mode`/`light_mode`, `star`, `check`, etc.); no inline SVG, no local files, no emoji

## COMPONENT OVERRIDES
- btn: `.btn` pill radius, Rubik 800 uppercase; `.btn--primary` (`--candy-gradient`, `#0d0018` text), `.btn--secondary` (surface-strong bg, primary border), `.btn--danger`; hover `scale(1.04) rotate(-1deg)` + `--shadow-md`; focus-visible `3px` lime outline + `3px` offset; active `scale(0.97)`
- card: `.card` on `--bg-secondary`, `2px solid var(--border-default)`, `--radius-lg`, chromatic `--shadow-md`, `--space-6` padding; hover `translateY(-2px)` + `--shadow-lg`; focus-within border shifts to `--secondary`
- other: Tailwind Play CDN layout/spacing + `@layer components` in `style.css` + strict BEM; `localStorage` key `hyperpop-theme`; `.modal` (Hero "See it in action" or Pricing details dialog) at `--z-modal` tinted from `--bg-primary`; `.toast` at `--z-toast` (~4s auto-dismiss); `.faq__panel` `grid-template-rows: 0fr -> 1fr`

## SECTIONS
- header: sticky pill `.nav` with chromatic border, Rubik 900 + glitch shadow wordmark, anchors (`scroll-margin-top`), pill theme toggle, primary CTA; mobile hamburger (`--z-dropdown`)
- hero: badge ("v2.0 - NOW 200% LOUDER"), `<h1>` with `--candy-gradient` (`background-clip: text`) + `--glitch-text-shadow` + optional CSS chrome-sheen layer, 1-2 sentence subhead, primary CTA + "See it in action" (opens modal), layered radial candy glows; optional marquee strip (`overflow: hidden`, duplicated `aria-hidden` text, paused under reduced motion)
- features: mono kicker + `<h2>`, 3 `.card`s in flex-wrap grid (1-col -> 3-col), gradient icon badge + Material Symbol, `<h3>` with glitch shadow, 2-3 sentence copy
- how_it_works: mono numerals `01 / 02 / 03` in gradient badges, title + copy, dashed desktop connector line (collapses on mobile)
- testimonials: 3 `.card`s, gradient-initials circle avatar, quote, name + mono `@handle`, filled Material `star` icons
- pricing: 3 tiers; middle highlighted ("MOST LOUD" badge, `--shadow-lg`, `scale(1.03)` on desktop); display plan name, price + "/month", Material `check` list, featured=primary / others=secondary CTA (triggers modal or toast), mono "No credit card required."
- faq: 4-6 accordion items
- cta: full-width `--bg-tertiary` or gradient-tinted panel, display headline, email `.input-group` (validate -> `.is-loading` -> success + toast), mono privacy microcopy
- footer: wordmark, Product / Company / Legal links (`href="#"` with hover/focus styles), Material social icons, dynamic year copyright, flex-wrap bottom bar

## DO / DONT
- do: repeat cyan/magenta RGB chromatic-aberration split across nav, cards, and display headlines; keep `--primary-text` / `--secondary-text` darkened for light-mode AA text while keeping candy tokens saturated
- dont: distort body copy (display headlines only), flash >3x/s, use `#ffffff`, or depend on external images
