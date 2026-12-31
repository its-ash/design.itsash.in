# THEME: Raw / Default HTML
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: HTML brutalism (1991-present, 2016+ revival; motherfuckingwebsite.com / bettermotherfuckingwebsite.com ethos); literal default browser stylesheet with Times New Roman body, underlined `#0000ee` links, `#551a8b` visited links, 2px outset/inset bevel borders, 0px radius everywhere, no shadows, `<hr>` section dividers, single centered `max-width:650px` column (`padding-inline:var(--space-4)`)
- brand: one coherent fictional product matching speed/honesty/zero-bloat ethos (e.g. no-nonsense static website builder) carried across all 8 sections; plain bold brand text in nav; English real copy; `href="#"` allowed only for footer legal/misc links with real labels

## TOKENS
- light: `:root` + `:root.light` re-assertion; authentic `#ffffff` bg allowed (explicit theme exception to `#fefefe` rule); canonical tokens `--color-bg`, `--color-surface`, `--color-surface-strong`, `--color-border`, `--color-text`, `--color-text-muted`, `--color-primary:#0000ee`, `--color-accent`, `--color-visited:#551a8b`, `--color-success:#007700`, `--color-error:#cc0000` (text + borders); `--bevel-outset`, `--bevel-inset`; `.btn` hover `#e5e5e5`
- dark: `@media (prefers-color-scheme: dark)` + `:root.dark`; `--color-bg:#000000`, `--color-surface:#000000`, `--color-surface-strong:#1a1a1a`, `--color-border:#ffffff`, `--color-text:#fefefe`, `--color-text-muted:#aaaaaa`, `--color-primary:#7777ff`, `--color-accent:#aa77dd`, `--color-visited:#aa77dd`, `--color-success:#00cc66`, `--color-error:#ff5555`; bevels `2px outset/inset #808080`; `.btn` bg `#333333` text `#fefefe` (hover `#444444`); `.input` bg `#111111` text `#fefefe`; `.badge` `#ffff00` bg with `#000000` text in both modes
- shape: all `--radius-*` = `0px`; all `--shadow-*` = `none` (elevation via `--bevel-outset`/`--bevel-inset` only); canonical `--space-*` scale; no `--z-dropdown/modal/toast` tokens
- motion: deliberately static; `--ease-standard:linear`; no `--transition-fast/normal` tokens; instant theme toggle; keep `prefers-reduced-motion` guard

## TYPOGRAPHY & ICONS
- fonts: NO webfonts (Google Fonts forbidden); system stacks only: `--font-display` Times New Roman (body copy + display), `--font-sans` Arial/Helvetica (nav, buttons, inputs, badges), `--font-mono` monospace
- scale: canonical `--text-*` scale
- icons: NO icon fonts and NO inline SVGs; plain text glyphs only (`*`, `>`, `#`, `[x]`) or none

## COMPONENT OVERRIDES
- btn: hand-authored pure CSS (no Tailwind), BEM-lite (`.nav`, `.btn`, `.btn--primary`, `.card`, `.card--featured`, `.card--skeleton`, `.card--empty`, `.input`, `.badge`, `.steps`, `.btn-danger`); `--bevel-outset` default, min 44x44px touch target; hover bg `#e5e5e5` (dark `#444444`); focus `outline:1px dotted` current border color, `outline-offset:2px`; active flips to `--bevel-inset`; `.is-loading` sets `disabled`, flips to inset bevel, mutes text, swaps label to "Please wait..." with NO animated spinner; `.is-success`/`.is-error` text ("OK." / "Error.") using `--color-success`/`--color-error`; `.btn-danger` red border + red text in both modes
- card: `background:var(--color-surface)`, `1px solid var(--color-border)`, `0px` radius, no shadow, `padding:var(--space-4)`; hover shifts bg to `var(--color-surface-strong)` (no transform/shadow); focus-within border `2px solid var(--color-border)`; `.card--skeleton` static `--color-surface-strong` + inset bevel + muted "Loading..." (no shimmer); `.card--empty` plain text ("Nothing here yet."), no icon
- other: strict single-column top-to-bottom stack at every breakpoint (flex permitted only for `.nav` wrap, button internals, `.badge`, CTA rows, form rows); FAQ uses native `<details>`/`<summary>` (`cursor:pointer` + dotted focus ring, zero JS); no modals/popups/overlays; `.badge` `#ffff00` bg + black text

## SECTIONS
- header: skip link then `<header>` with `.nav`: plain bold brand text, anchor links (Features, How It Works, Pricing, FAQ), theme toggle `.btn` last (`localStorage` key `theme`, visible text "Theme: light" / "Theme: dark")
- hero: `<h1>` product name + plain-spoken tagline, `<p>` subheading, flex CTA row: `.btn--primary` "Start now" (`#pricing`) + underlined text link "See how it works" (`#how-it-works`)
- features: 3 vertically stacked `.card`s, bold title + 1 honest sentence each; `<hr>` separator
- how_it_works: `<ol class="steps">` with 3 `<li>` `.card`s ("Step 1." label, title, description)
- testimonials: 3 `<blockquote>` + `<cite>` inside `.card`s
- pricing: 3 stacked `.card`s (`<h3>` tier, price, `<ul>` features, `.btn`); middle tier `.card--featured` (`--color-surface-strong`) + `.badge` "MOST POPULAR" + `.btn--primary`
- faq: 4-6 native `<details>`/`<summary>` pairs, zero JS
- cta: `<h2>`, `<p>`, `novalidate` email form + `.btn--primary` submit; JS validates and writes `aria-live="polite"` "Error: enter a valid email address." or "OK. You're on the list."
- footer: secondary links (About, Contact, Privacy, Terms), copyright, small muted text; `<hr>` between all major sections

## DO / DONT
- do: keep `#ffffff` light bg, `#0000ee` links, `#551a8b` visited links, 0px radius, `none` shadows, `<hr>` dividers, `max-width:650px` single-column flow, native `<details>/<summary>`, and `script.js` scoped strictly to theme toggle + CTA form validation
- dont: load webfonts, icon fonts, Tailwind, or inline SVGs; add multi-column grids, transforms, shimmers, spinners, transitions, JS accordions, or modals
