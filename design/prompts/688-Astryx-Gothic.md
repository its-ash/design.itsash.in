# THEME: Astryx Gothic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-only atmospheric, moody, cinematic, industrial gothic 2026 Meta aesthetic; deep blue-gray surfaces, distressed typography; 1-2 large soft radial glows (`--secondary` <=18% alpha, `--primary` <=12% alpha) on hero & CTA panels over flat `--bg-primary`, max 1 `--glow-accent` per section, optional <=4% repeating-gradient distressed texture; zero external assets beyond Google Fonts
- brand: "Astryx Gothic" / "ASTRYX" wordmark; cohesive moody/cinematic English copy for one invented product concept; kebab-case classes + `.is-*` states (`.is-open`, `.is-loading`, `.is-success`, `.is-error`) + small utility set (`.flex`, `.items-center`, `.justify-between`, `.gap-md`); pure custom CSS in `@layer tokens, base, layout, components, utilities;`; single strict-mode IIFE in `script.js`

## TOKENS
- light: dark-only theme (no light palette, no theme toggle, no `localStorage`)
- dark: `:root` (mirrored under `@media (prefers-color-scheme: dark)` & `.dark`): `--bg-primary:#0A0E14`; `--bg-secondary:#141A22`; `--surface:#141A22`; `--primary:#5A7A9A` (subtle accent: icons, borders, glows, large display text); `--secondary:#3A4A5C` (muted blue-gray: dividers, border-adjacent deco, icon washes, gradient stops only, NEVER body text); `--accent-strong:#6B8BAD` (filled btn fill paired with dark `--bg-primary` text); `--accent-bright:#7E9CBB` (focus rings, accent body-size text); `--text-primary:#C8CDD3`; `--text-secondary:#8B98A8` (>=4.5:1 on both bgs); `--text-success:#8FB5A3`; `--text-error:#E08585`; `--border-default:#1E2830`; `--border-success:#4E7A63`; `--border-error:#A85A5A`
- shape: `--radius-sm:8px` (chips/badges); `--radius-md:12px` (signature radius: buttons, cards, inputs, FAQ items); `--radius-lg:18px` (hero/CTA panels); `--shadow-sm:0 2px 10px rgba(0,0,0,0.45)`; `--shadow-md:0 10px 32px rgba(0,0,0,0.55)`; `--glow-accent:0 0 24px rgba(90,122,154,0.15)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`; container 1120-1200px; single-col <640px; `overflow-x:clip` safety net on `body`
- motion: `--transition-fast:175ms`; `--transition-normal:410ms`; `--ease-standard:cubic-bezier(0.24,1,0.4,1)`; transition explicit properties (`color, background-color, border-color, box-shadow, transform, opacity`), never `transition:all`; staggered hero/scroll reveals (`IntersectionObserver` adding `.is-visible`, <=120ms stagger, content visible without JS)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `Grenze Gotisch` (400-700) -> `--font-display` (all headings, tier names, oversized step numerals, wordmark); `Inter` (400-600) -> `--font-base` (body, buttons); `JetBrains Mono` (400-600) -> `--font-mono` (eyebrow labels, badges, meta micro-copy: uppercase, letter-spacing `0.18-0.22em`, `--text-secondary`)
- scale: display leading `1.05-1.15`, optional minimal glow on hero display text; supporting hero copy max ~60ch
- icons: Material Symbols Outlined (configured via `font-variation-settings`); signature glyphs: `format_quote`, `check`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn-primary` (filled `--accent-strong` + `--bg-primary` text, hover brightness + subtle `--glow-accent`), `.btn-ghost` (transparent bg, 1px `--border-default`, `--text-primary`, hover accent border + faint accent tint); `--radius-md`, `--font-base` 600; `:focus-visible` `outline:2px solid var(--accent-bright); outline-offset:2px`; `.is-loading` (`aria-busy="true"`), `.is-success`/`.is-error`
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`); hover `--shadow-md` + `translateY(-2px)` + border toward `--primary`; `.card.is-loading` shimmer sweep (`#141A22` <-> `#1E2830`); `.empty-state` centered flex
- other: `.faq-item` via native `<details>` + `<summary>` (`<h3>` + `expand_more` rotating 180deg, `grid-template-rows:0fr->1fr`, open border/elevation change, optional single-open JS); `.input-group` with `--radius-md`, focus ring + `--primary` border, `check` valid icon, >=600ms simulated submit; `.btn-danger` defined for future use if ever needed

## SECTIONS
- header: none (header-less page; include skip-to-content link only, no sticky nav)
- hero: full-bleed atmospheric panel (`min-height` ~88vh); `JetBrains Mono` eyebrow, `h1` in `--font-display` with gradient text (`--text-primary` -> `--accent-bright`), `--text-secondary` copy (max ~60ch), `.btn-primary` + `.btn-ghost`, optional minimal stat strip, staggered entrance (<=120ms)
- features: 3 `.card`s in wrapping flex row (<640px 1-col); Material icon in accent-tinted chip, `h3`, feature copy
- how_it_works: 3 steps in flex row -> col; oversized `01`/`02`/`03` numerals in `--font-display` with minimal glow, `h3`, copy; hairline (`--border-default`) CSS pseudo-element connector
- testimonials: 3 quote `.card`s: `format_quote` icon, quote, CSS initials monogram circle (no external images), name, role
- pricing: 3 tiers; middle tier elevated (accent border, faint glow, "Most chosen" badge, elevated surface); tier name (`--font-display`), large price, feature list with `check` icon, `.btn-primary` on featured / `.btn-ghost` on others
- faq: 5-6 Q&As using `<details class="faq-item">`
- cta: atmospheric band (gradient + minimal glow): display-font heading, copy, email-capture form + `.btn-primary` submit + secondary ghost link
- footer: multi-col flex: "ASTRYX" wordmark (`--font-display`) + tagline, 2-3 link groups (`Product`/`Company`/`Legal`), Material social row with `aria-label`s, bottom bar with auto-year copyright + back-to-top link (`href="#"` allowed only for unspecified footer/social links)

## DO / DONT
- do: enforce dark-only contract verbatim; use kebab-case + `.is-*` states (no BEM); keep decorative wrappers empty (e.g. `.bg-glow`) if pseudo-elements/multi-bg cannot handle them; label each section via `aria-labelledby`
- dont: never add a `<header>`, sticky nav, theme toggle, or light mode; never use `--secondary:#3A4A5C` for body text; never use `transition:all`; never mix BEM into kebab-case classes
