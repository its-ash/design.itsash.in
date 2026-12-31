# THEME: ISOPOP - A Floating Pastel City
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary isometric/3D soft dreamy weightless pastel glassmorphism + subtle neumorphism; floating city platforms, drifting blurred pastel blobs, clip-path angled section dividers, parallax; light pastel default (dark "Night City" mandatory)
- brand: "ISOPOP - a floating pastel city"; keep floating-city metaphor coherent (Districts, Foundations, Citizens, Residence passes, Visitor questions); original English copy, zero lorem ipsum, zero images/SVG

## TOKENS
- light: `--bg-primary:#DFF3F1`; `--bg-secondary:#FDF1E3`; glass `rgba(254,254,254,0.55)` (`#fefefe`, never `#ffffff`); `--primary:#BEE3F0`; `--secondary:#F9E2E7`; `--tertiary-blue:#E4EEF7`; `--tertiary-lavender:#EFE7F6`; `--accent:#35738C` (AA deepened primary, light text); `--accent-soft:rgba(53,115,140,0.12)`; `--text-primary:#27394A`; `--text-secondary:#4E6983`; `--text-success:#1E7A4F`; `--text-error:#B3261E`; `--border-default:rgba(39,57,74,0.14)`; `--border-success:#1E7A4F`; `--border-error:#B3261E`
- dark: Night City (`.dark` + `@media (prefers-color-scheme: dark)` fallback, `.dark` wins, pre-first-paint `localStorage`); `--bg-primary:#151F2E`; `--bg-secondary:#1C2839`; glass `rgba(28,40,57,0.55)`; `--primary`/`--secondary` retained as glowing window lights/blobs/borders; `--accent:#7CC4DE` (dark ink text); `--text-primary:#E9F2F8`; `--text-secondary:#A9BCCB`; `--text-success:#4CC38A`; `--text-error:#F28B82`; borders `rgba(233,242,248,0.16)`; re-tokenized `--shadow-neu`
- shape: `--radius-sm:10px`; `--radius-md:18px`; `--radius-lg:28px`; `--shadow-sm` / `--shadow-md` (soft pastel-tinted elevation); `--shadow-neu` (dual soft shadows, always paired with visible border/ring); `--blur-glass:16px`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; staggered city bob, drifting blobs, slow gradient shifts; passive transform-only parallax gated on `prefers-reduced-motion`; all motion collapses to static under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Poppins'` (headings); `--font-base:'Inter'` (body); Tailwind `@layer`/`@apply` or clean BEM CSS, bespoke effects authored in `style.css`
- scale: fluid `clamp()` scale; `aspect-ratio` on hero scene frame and `aspect-ratio:1` avatars
- icons: Google Material Symbols (Rounded) via ligatures; signature glyphs: `location_city`, `rocket_launch`, `layers`, `cloud`, `format_quote`, `star`, `check`, `expand_more`, `dark_mode`, `light_mode`, `progress`, `error`, `check_circle`; zero inline SVGs or local icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--accent` bg + light text in light / dark ink in dark), `.btn--secondary` (glass), `.btn--ghost`, `.btn--danger` (distinct in both themes); `.is-loading` spinning `progress` icon or CSS spinner
- card: `.card` glass (`backdrop-filter:blur(var(--blur-glass))` inside `@supports` with higher-alpha solid fallback, 1px translucent border, `--radius-lg`, `--shadow-sm`); hover `translateY(-2px)` + shadow shift; `:focus-within` border highlight; `.card--skeleton` shimmer
- other: CSS Grid required for macro layouts (hero columns, card/step/footer grids) + Flexbox (`align-items:center`) for single-axis/component layouts; page-wide 2-3 fixed blurred drifting pastel blobs + `clip-path` angled section dividers inside `overflow:hidden` wrappers; fixed glass toast at `--z-toast` (`aria-live="polite"`)

## SECTIONS
- header: sticky glass navbar (`backdrop-filter`); `ISOPOP` gradient-text wordmark, section anchors, theme toggle, primary CTA; mobile hamburger overlay/modal (`--z-modal`, backdrop, `Esc` + focus trap + focus return)
- hero: 2-col CSS Grid (stacks on mobile); copy col (eyebrow chip, `<h1>`, subcopy, primary + secondary CTAs, small stat chips); decorative CSS-only animated isometric floating pastel city (`aria-hidden="true"`, `pointer-events:none`, framed with `aspect-ratio`): plain `div`s via `rotateX(60deg) rotateZ(-45deg)` in `preserve-3d` or `skew()`+`clip-path` with pastel `linear-gradient` facades, `repeating-linear-gradient` window rows, hovering platforms, staggered bob, blurred clouds/ground shadows, pointer/scroll parallax
- features: "Districts"; 3 glass cards with neumorphic `--shadow-neu` icon holder (paired with border/ring), Material Symbol, title, copy
- how_it_works: "Foundations"; 3 numbered steps (`01`/`02`/`03`), icon + title + copy, dashed connector line on desktop, vertical stack on mobile
- testimonials: "Citizens"; 3 glass cards with `format_quote`, decorative 5-`star` row (`aria-hidden`), quote, name + role, pastel gradient CSS initials avatar (`aspect-ratio:1`)
- pricing: "Residence passes"; 3 tiers; Monthly/Yearly segmented control (styled radio inputs in `<fieldset>`, price crossfade); middle tier has visible "Most popular" text badge + stronger glass emphasis; `check` checklists; full-state CTAs
- faq: "Visitor questions"; 5-6 Q&A `<button>` accordion (`aria-expanded`, `aria-controls`, `role="region"` panels, `grid-template-rows: 0fr -> 1fr`, rotating `expand_more`)
- cta: full-width glass panel with `clip-path` decorative edges, headline, email form (loading -> success/error + bottom toast)
- footer: brand block + blurb, 3 secondary link cols (Product, Company, Support), social icon buttons (`aria-label`), copyright

## DO / DONT
- do: wrap hero scene and fixed blobs in `overflow:hidden`; pair neumorphic icon holders with a visible border/ring; keep CSS-only isometric city restylable via `style.css` alone
- dont: never use `#ffffff`; never use SVG or images for the isometric city; never omit `@supports` solid fallback for `backdrop-filter`
