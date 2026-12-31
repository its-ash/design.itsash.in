# THEME: Anti-Polish / Raw Aesthetic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Brutalism & Raw; hand-drawn, collage, scanned textures, unfinished, imperfect, authentic, human; Full Light + Full Dark ("charcoal sketchbook": chalk strokes, warm kraft tape, inverted pencil marks).
- brand: Invent 1 coherent fictional brand (e.g., indie sketchbook/design tool celebrating the unfinished creative process); authentic, slightly imperfect English copy; no lorem ipsum.

## TOKENS
- light: `--primary:#1A1A1A` (Marker Black); `--secondary:#C4A77D` (Kraft Brown); `--bg-primary:#FAFAF8` (Paper White, never `#ffffff`); `--bg-secondary:#F1EDE3` (aged paper); `--text-primary:#1A1A1A`; `--text-secondary:#4A4A4A` (Pencil Grey); `--text-success:#3E6B4F` (ink green); `--text-error:#B3261E` (marker red); `--border-default:#4A4A4A`; `--border-error:#B3261E`; `--border-success:#3E6B4F`.
- dark: `--bg-primary:#1E1D1B` (charcoal sketchbook); `--bg-secondary:#262521`; `--text-primary:#F4F1E8` (chalk); `--text-secondary:#B9B4A9`; `--primary:#F4F1E8`; `--secondary:#C4A77D`; `--text-error:#E57368`; `--text-success:#8FBF9A`; `--border-default:#B9B4A9` (both `@media (prefers-color-scheme: dark)` and `.dark`).
- shape: `--radius-sm:2px`; `--radius-md:2px`; `--radius-lg:4px`; `--shadow-sm:3px 3px 0 var(--border-default)`; `--shadow-md:6px 6px 0 var(--primary)` (hard offset shadows, 0 blur); `--spacing-gap:1rem`; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:200`.
- motion: `--transition-fast:60ms`; `--transition-normal:140ms`; `--ease-standard:steps(3, end)`; abrupt hand-made `steps()` transitions (60-150ms); `IntersectionObserver` `.is-visible` sketch reveal (opacity/clip-path, stepped); disable jitter and reveals under `prefers-reduced-motion`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Permanent Marker` (`--font-display`, headings), `Kalam` (`--font-base`, body), `Caveat` (`--font-accent`, margin annotations); plain CSS via `@layer tokens, base, layout, components, utilities` + BEM (no CSS framework).
- scale: fluid sizing; zero horizontal scroll at 320px.
- icons: Google Material Symbols (`dark_mode`/`light_mode`, `progress`, `check`, `close`, `error`, `expand_more`, `format_quote`, social links); hand-drawn decorative SVGs (wobbly borders, scribble underlines, `feTurbulence` paper grain) allowed ONLY as CSS background data-URIs.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger`, `.btn--success`, `.btn--error`; hand-drawn border + hard offset shadow; hover `translate(-1px,-1px)` + shadow growth + tiny rotate jitter; focus-visible `outline:2px dashed var(--border-default); outline-offset:3px`; active `translate(2px,2px)` + shadow collapse (stamped feel); loading `[aria-busy="true"]` rotating `progress` icon/spinner.
- card: `.card` with `--bg-secondary`, hand-drawn border, semi-transparent rotated kraft tape `::before` corner; hover `translateY(-2px)` + shadow growth (stepped); `:focus-within` border -> `--secondary`; collage rotations via `:nth-child()` (`-1deg`, `0.75deg`, `-0.5deg`); `.card--skeleton`, `.card--empty`.
- other: `.input-group` dashed focus ring + `check`/`error` icons; `.accordion` native `<button>` + `role="region"` panels, `expand_more` rotates 180deg stepped; fixed `body::before` (`pointer-events:none`) CSS-synthesized paper grain, ink splatters, and tape in both themes; `grayscale()`/`contrast()` filters on decorative layers only, never text.

## SECTIONS
- header: sticky; `Permanent Marker` wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), Material Symbol theme toggle; mobile nav wraps/stacks via CSS only.
- hero: oversized marker H1 with wavy hand-drawn pseudo-element underline; `Kalam` subcopy; `.btn--primary` + `.btn--secondary`; taped-card collage layer; `Caveat` margin annotations; ink-splatter radial-gradient accents; sketch-reveal on load.
- features: 3 `.card`s; Material Symbol inside scribbled circle, title, copy, tape corner, `:nth-child()` rotations.
- how_it_works: 3 steps; numbered `Permanent Marker` hand-drawn badges, dashed pencil connector line, vertical stack on mobile.
- testimonials: 3 quote cards; `format_quote`, name + role, sticker/tape accents, slight rotations.
- pricing: 3 tiers; middle tier highlighted with rotated kraft "MOST POPULAR" sticker; `check`/`close` icons; per-tier CTAs.
- faq: 5-6 `.accordion` items.
- cta: big marker H2 + `.input-group` email capture + `.btn--primary` (loading -> success/error with `aria-live`).
- footer: Product / Company / Resources columns, Material Symbol social links, copyright, small `Caveat` "made by hand" annotation.

## DO / DONT
- do: restrict `#C4A77D` (Kraft Brown) to decorative tape/stickers/borders and large display text only (fails body contrast on paper); set `aria-labelledby` on every section; synthesize all textures purely in CSS.
- dont: use `#ffffff`, soft blurred shadows, external image files, CSS frameworks, modals/carousels/extra sections beyond spec, or inline SVG icons.
