# THEME: Dadaist / Collage Web
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: `claude-artisan/brutalist` 2015-present digital revival of 1916 Dada photomontage; cut-and-paste photomontage, ransom-note type, absurd juxtaposition and chaos, mixed-media scraps and stickers, anti-rational composition; signature pasted-sticker scraps (hard 2px black outline, zero-blur flat offset shadow, slight fixed-set rotation) across nav, cards, badges, buttons, photo scraps, inputs, modal, footer
- brand: one coherent invented cut-and-paste collage/design tool; original absurdist Dada-toned English copy with instantly understandable CTAs, labels, and links; zero lorem ipsum

## TOKENS
- light: `--color-bg` / `--bg-primary: #fff6ea` (cream, never pure `#ffffff`); `--color-surface` / `--bg-secondary: #fefefe` (exception: source `#ffffff` implemented as `#fefefe`); `--color-surface-strong: #ffe37a`; `--color-border: #101010`; `--color-text` / `--text-primary: #101010`; `--color-text-muted` / `--text-secondary: #514c3f`; `--color-primary` / `--primary: #ff3b30` (decorative accent, or primary btn with `#101010` text or darkened AA red, since `#ff3b30` + white fails AA); `--color-accent` / `--secondary: #0043ff`; `--color-sticker: #34c759`; `--color-scrap-shadow: rgba(16,16,16,0.9)`; `--text-success: #0e7a33`; `--text-error: #d70015`; `--border-default`, `--border-success`, `--border-error` mapped to theme palette
- dark: `.dark` + `@media (prefers-color-scheme: dark)` scoped to `:root:not(.light)`; `--color-bg: #141414`; `--color-surface: #1f1f1f`; `--color-surface-strong: #ffe37a` (`#101010` text); `--color-text: #fff6ea`; `--color-text-muted: #a39a86`; `--color-border: #fff6ea`; `--color-scrap-shadow: rgba(255,246,234,0.9)`; lightened `--color-accent: #7aa2ff` for text; `localStorage` key `dada-theme`
- shape: `--radius-sm: 0px`; `--radius-md: 2px`; `--radius-lg: 3px`; `--radius-pill: 999px`; zero-blur flat `--shadow-sm: 3px 3px 0`, `--shadow-md: 6px 6px 0`, `--shadow-lg: 9px 9px 0` (color `--color-scrap-shadow`); `--cutout-border: 2px solid var(--color-border)`; `--scrap-rotate-1: rotate(-2.2deg)`; `--scrap-rotate-2: rotate(1.8deg)`; `--scrap-rotate-3: rotate(-0.7deg)` (+/-3deg custom allowed); `--space-1`..`--space-24` (4px..96px); `--spacing-gap: 16px`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; `body { overflow-x: clip }`
- motion: `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; `--transition-fast: 150ms`; `--transition-normal: 300ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts primary: `--font-base`/`--font-sans` (Space Grotesk or Archivo, fallback `'Helvetica Neue'`), `--font-display` (Playfair Display or DM Serif Display, fallback `'Times New Roman'`), `--font-stamp`/`--font-mono` (Courier Prime or Space Mono, fallback `'Courier New'`)
- scale: `--text-xs`..`--text-5xl` (0.75rem -> 4rem), fluid `clamp()`; ransom-note headlines mix all 3 font families per word/letter with varied size, weight, case, background scraps, and class-only rotation while DOM text stays one coherent string for screen readers
- icons: Google Material Symbols (`content_cut`, `stamp`, `bolt`, `check`, `close`, `expand_more`, `dark_mode`, `light_mode`, `menu`, `arrow_forward`, `error`, `priority_high`); zero raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn` BEM (`--primary`, `--danger`/`.btn-danger`, `--ghost`); pill radius, `--cutout-border`, `--shadow-sm`; hover lifts with `--scrap-rotate-2`, `translateY(-2px)`, `--shadow-md` (`--transition-fast` + `--ease-standard`); focus `outline: 3px solid var(--color-accent); outline-offset: 3px`; active `scale(0.97)` + flattened `1px 1px 0 var(--color-scrap-shadow)` (extending source `.btn:active { transform: none }`); `--loading` CSS spinner or animated Material Symbol
- card: `.card` BEM; `--bg-secondary`, `--cutout-border`, `--shadow-lg`, `--space-6` padding, alternating `--scrap-rotate-*`; hover `translateY(-2px)` and/or `--shadow-md` -> `--shadow-lg`; `.skeleton` CSS shimmer on images until `load`
- other: custom CSS in `@layer` (`tokens`, `base`, `layout`, `components`, `utilities`) with BEM (`.btn`, `.card`, `.input-group`, `.badge`, `.nav`, `.nav__toggle`); CSS-generated repeating-linear/radial halftone dots & paper grain (no external texture files), semi-transparent pseudo-element tape strips; photos strictly `https://picsum.photos/<w>/<h>?seed=<seed>` with grayscale/contrast CSS filters, fixed `aspect-ratio`, cutout border, offset shadow, rotation; native `<details>/<summary>` FAQ scraps with `expand_more` rotating 180deg on `[open]`

## SECTIONS
- header: sticky scrap bar (`--scrap-rotate-3`), ransom-note wordmark, anchors (Features, How It Works, Pricing, FAQ), sticker-scrap theme toggle (`>=44x44px`), mobile `menu` button -> dropdown panel (`--z-dropdown`)
- hero: sticker `.badge`, ransom-note `h1`, stamp/mono subcopy, `.btn--primary` ("Start the chaos" -> smooth-scrolls to Pricing) + secondary `.btn` ("Read the manifesto" -> opens modal), photomontage scrap collage, decorative `aria-hidden` marquee strip (static under reduced motion)
- features: 3 `.card` scraps, alternating rotations, Material icon in sticker chip, title, description
- how_it_works: semantic `<ol>` of 3 rotated scrap steps; stamp-font numerals in sticker badges; dashed "cut-line" connectors
- testimonials: 3 `<figure>/<blockquote>/<figcaption>` quote scraps, alternating rotations, grayscale picsum avatars with `.skeleton` loading, stamp-font attribution
- pricing: 3 `.card` tiers; middle tier featured with `--color-surface-strong` bg, rotated "MOST POPULAR" `.badge`, larger shadow; ransom-note prices; Material `check` icons; CTAs demo loading -> success cycle
- faq: 4-6 native `<details>` scrap items
- cta: full-width `--color-surface-strong` banner scrap, big rotation, `--shadow-lg`, ransom-note headline, email-capture form (empty -> "This field refuses to stay blank"; valid -> loading -> "Welcome to the chaos. Check your inbox."), secondary link opening manifesto modal
- footer: wrapping flex link columns (1 col mobile), Material Symbol social links, stamp-font copyright, back-to-top anchor
- extra: Manifesto Modal triggered by hero secondary CTA & final CTA link (opening drop-in with rotation settle, loading spinner, internal "Sign the manifesto" action with temporary success/error feedback, closing)

## DO / DONT
- do: apply pasted-sticker scrap border/shadow/rotation everywhere; keep overlaps clear of text and interactive targets; disable rotations, marquee, shimmer, and modal motion under `prefers-reduced-motion: reduce`
- dont: pair `#ff3b30` with white text, use external texture image files or non-picsum photos, use inline styles/SVGs, or exceed +/-3deg scrap rotations
