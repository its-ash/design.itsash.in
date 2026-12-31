# THEME: Nile Postgres
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark-first serverless database aesthetic; Deep Void canvas, flat hairline-bordered Carbon surfaces, Signal Cyan pills, pastel feature tiles, sunset gradient signature accents.
- brand: Fictional brand, product, and English copy only; never use real brand name "Nile", its logo, trademarks, or product names.

## TOKENS
- dark: Default mood; `--bg-primary:#0e0e0e` (Deep Void); `--bg-secondary:#1c1c1c` (Carbon); `--bg-tertiary:#2b2b2b` (Graphite); `--text-primary:#ffffff` (Snow); `--text-secondary:#d3d3d3` (Ash); `--text-muted:#a1a1aa` (Slate Mist); `--border-default:#2f3336` (Charcoal Edge); `--border-emphasis:#3f3f3f` (Smoke); `--primary:#6fe2ff` (Signal Cyan, filled actions only); `--secondary:#ffba6a` (Amber tile); `--tile-amber:#ffba6a`; `--tile-lavender:#d8d3ff`; `--tile-cyan:#6fe2ff`; `--sunset-gradient:linear-gradient(90deg, #f4c587 9%, #d6d3e9 52%, #99d2ec 94%)`; `--text-success:#b5cea8`; `--text-error:#f48771`; syntax colors `#9cdcfe` keywords, `#dcdcaa` strings/functions, `#b5cea8` numbers, `#4fc1ff` types, `#d4d4d4` default.
- light: Complete `:root` light override keeping identical token structure; near-white surface `#fefefe` (never pure `#ffffff` bg) paired with dark text; enforce dark-on-light / light-on-dark contrast pairing.
- shape: `--radius-sm:6px`; `--radius-md:10px`; `--radius-lg:16px` (small cards); `--radius-xl:20px` (cards); `--radius-pill:9999px` (all interactive elements); product icon tile `24px`; `--shadow-sm:none`; `--shadow-md:none` (flat surfaces + 1px hairline borders, zero shadows); `--spacing-gap:8px` base (`--space-8`..`--space-192` 8px scale); max-width 1200px, section gap 80-96px, card padding 24px.
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`.

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Aeonik','Inter',sans-serif` (Google Fonts: Inter 400/500/600/700); `--font-mono:'ui-monospace','JetBrains Mono',monospace` (JetBrains Mono 400, code blocks only).
- scale: `--text-caption:12px`; `--text-body-sm:14px`; `--text-body:16px` (weight 400 `#ffffff`, secondary `#d3d3d3`); `--text-subheading:18px`; `--text-heading-sm:20px`; `--text-heading-lg:32px`; `--text-heading-xl:40px`; `--text-heading-2xl:48px`; `--text-display:64px`; `--text-display-lg:96px`; display 64-96px uses `-0.01em` tracking.
- icons: Google Material Symbols only; geometric stroke-based, `#ffffff` or `#d3d3d3`, 16-20px, 1.5-2px stroke; no lifestyle photography or abstract decoration.

## COMPONENT OVERRIDES
- btn: All buttons, nav pills, and announcement tags use `9999px` radius; primary filled CTA uses `#6fe2ff` Signal Cyan exclusively; ghost outline button uses hairline border.
- card: Flat `--bg-secondary` (`#1c1c1c`), 1px `--border-default` (`#2f3336`), no shadows, 20px radius (16px small), 24px padding; `.card-feature` uses solid pastel fills (`--tile-amber`, `--tile-lavender`, `--tile-cyan`) with `#0e0e0e` text; `.card-code` dark terminal card with 14px monospace VS Code colors.
- other: Product icon tile `200x200` dark square, `24px` radius, 1px `#3f3f3f` border, geometric Material Symbol anchor; info statement banner full-width `--sunset-gradient`, `20px` radius, `40-48px` padding, logo + summary in `#0e0e0e`.

## SECTIONS
- header: Fictional brand left, centered nav links, ghost outline button + `#6fe2ff` pill CTA + theme toggle right.
- hero: Left-aligned text stack; `9999px` announcement pill, 64-96px headline (`-0.01em` tracking) with one word highlighted in a dashed-border `--sunset-gradient` box, one-sentence subhead, `#6fe2ff` pill CTA.
- features: 3-col grid (stacks on mobile) of solid Amber/Lavender/Cyan tiles (`20px` radius, `24px` padding, `#0e0e0e` text, 18-20px/600 heading, 15px/400 body, "Learn more ->" link); pair naturally with `.card-code` terminal card and product icon tile.
- how_it_works: 3 steps (numbered badge, title, short description), flex row/col stacking on mobile.
- testimonials: "What People Are Saying" heading + horizontally scrolling `.card-testimonial` row (`#1c1c1c` bg, 1px `#2f3336` border, `20px` radius, `20px` padding): 40px circular avatar, name 14px/600 `#ffffff`, role 13px `#d3d3d3`, quote 14px/400 `#ffffff` lh 1.5, "View on X" ghost link + close X Material Symbol.
- pricing: 3 tiers (name, price, feature list, CTA) with surface stack + hairline borders, zero shadows; recommended tier highlighted via `#6fe2ff` border or badge.
- faq: Accessible `<details>`/`<summary>` or ARIA accordion, 5-7 questions, smooth open/close transitions.
- cta: Centered headline, subhead, `#6fe2ff` pill CTA, optional `--sunset-gradient` accent + optional info statement banner.
- footer: `#0e0e0e` canvas, 1px `#2f3336` top border, brand, multi-col secondary links, Material Symbols social icons, copyright.

## DO / DONT
- do: `9999px` pill radius on all interactive elements; `#6fe2ff` solely for primary actions; solid pastel tiles with `#0e0e0e` text; `--sunset-gradient` only for signature moments (full container fill or clipped text); 16px/400 `#ffffff` body, `#d3d3d3` secondary; 24px card padding, 20px radius; 80-96px section gaps; 64-96px display (`-0.01em` tracking); 8px spacing scale.
- dont: No chromatic colors for body text/borders/icons; no box-shadows or drop-shadows; no gradients on buttons/icons/ordinary text; never break pill shape; never use `#000000` (use `#0e0e0e`/`#1c1c1c`); no accent colors beyond cyan/amber/lavender + neutrals; no body text below 14px; paragraph copy weight 400 only; no non-8px spacing; no lifestyle photos; no "Nile" brand/logo/trademarks.
