# THEME: SIGNAL LOST - channel 47
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary cyberpunk broadcast; dead-channel TV static, CRT scanlines, chromatic glitch, ~90% monochrome gray scale punctured by ~10% signal red `#c23b22`; sharp corners, notched `clip-path`s; industrial gray light default (dark night-watch mandatory)
- brand: "SIGNAL LOST - channel 47" / Channel 47 Relay Cooperative, underground broadcast relay; urgent technical analog-horror copy in English; zero lorem ipsum; fictional names/handles only

## TOKENS
- light: `--primary:#050505`; `--secondary:#c23b22` (signal red accents/focus/featured); `--bg-primary:#e8e8e8` (industrial gray, never pure white); `--bg-secondary:#fefefe` (`#ffffff` banned); `--text-primary:#050505`; `--text-secondary:#5a5a5a`; `--text-success:#1b5e20`; `--text-error:#b3261e` (small light-bg error text); `--border-default:#c8c8c8`; `--border-error:#c23b22`; `--border-success:#1b5e20`; `#7a7a7a` reserved for large `>=24px` decorative mono labels only; `--glitch-a:#c23b22`; `--glitch-b:#2dd4bf`; `--shadow-accent:0 0 24px rgba(194,59,34,0.35)`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem,10vw,7.5rem)`; `--z-dropdown:60`; `--z-grain:90`; `--z-modal:100`; `--z-toast:110`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` fallback, key `signal47-theme`; `--primary:#e8e8e8` (inverted primary btn); `--secondary:#c23b22`; `--bg-primary:#0a0a0a`; `--bg-secondary:#141414`; `--text-primary:#e8e8e8`; `--text-secondary:#9a9a9a`; `--text-success:#69db7c`; `--text-error:#ff6f56` (small red text on dark); `--border-default:#2e2e2e`; `--border-error:#ff6f56`; `--border-success:#69db7c`; borders replace heavy drop shadows in dark
- shape: `--radius-sm:2px`; `--radius-md:4px`; `--radius-lg:8px` (sharp cyberpunk, never `16px+`); `--shadow-sm` / `--shadow-md`; notched `clip-path` corners on featured card and primary CTA
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; keyframes: glitch (`>=90%` static, brief chromatic split), static noise `background-position`, shimmer, spinner, scroll reveal (`.js` gate on `<html>`); `<=3` flashes/sec; reduced motion disables glitch flicker, static motion, blinking cursors, and shows reveals instantly

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Chakra Petch'` (500, 600, 700, uppercase tight tracking); `--font-base:'Space Grotesk'` (400, 500, 600); `--font-mono:'IBM Plex Mono'` (400, 500, broadcast metadata: eyebrows, status, step numbers, prices, footer sign-off); clean custom CSS only (zero framework CDNs)
- scale: CRT frame `aspect-ratio:4/3`; avatars `aspect-ratio:1/1`; mobile-first breakpoints `768px`, `1024px`
- icons: Google Material Symbols (Outlined); signature glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `sensors_off`, `filter_alt`, `graphic_eq`, `bolt`, `tune`, `podcasts`, `check`, `expand_more`, `progress`, `error`, `rss_feed`, `alternate_email`; zero inline SVG icons (sole exception: SVG `feTurbulence` data-URI `background-image` texture for `body::after` grain)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg + contrasting text), `.btn--ghost` (1px `--border-default`), `.btn--accent` (`--secondary` red), `.btn-danger` distinct in both modes; hover `brightness(1.06)` + `--shadow-accent` or border shift; focus `box-shadow` ring via `--secondary` + 2px offset
- card: flex col, `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + border shift to `--secondary`; `.card--skeleton` + `.empty-state`
- other: **Flexbox Only (zero CSS Grid anywhere)**, `align-items:center` default (exceptions: `.input-group` stretch, step rows `flex-start`, card bodies stretch); `body::after` fixed `feTurbulence` grain (`mix-blend-mode:overlay`, `opacity<=0.06` light / `<=0.09` dark, `--z-grain`); `body::before` fixed CRT `repeating-linear-gradient` scanlines; `mix-blend-mode` in `>=2` places (grain + scanlines/CRT/logo `difference` hover); CSS `filter` in `>=2` places (btn brightness, avatar `grayscale(1)`->0, CRT `contrast(1.1)`)

## SECTIONS
- header: sticky flex row (`--bg-primary`, bottom hairline); `SIGNAL LOST` + mono `//CH·47`, anchor nav, CSS-toggled `dark_mode`/`light_mode`, compact `.btn--accent` "Get Access"; mobile `menu`/`close` drawer (`Esc` closes)
- hero: `~90vh` flex col centered; mono eyebrow `CH·47 // BROADCAST INTERRUPTED`; H1 `SIGNAL LOST` with `data-text` for `::before`/`::after` `clip-path` + `translate(+-2px)` + `--glitch-a`/`--glitch-b` split; subhead; `.btn--accent` "Restore the Signal" + `.btn--ghost` "See How It Works"; blinking-cursor mono status `REACQUIRING FEED... STAND BY`; CSS CRT frame (`aspect-ratio:4/3`, bezel, animated static `background-position` gradient, scanlines, `sensors_off`, `NO SIGNAL - CH 47`)
- features: 3 `.card`s (`filter_alt`, `graphic_eq`, `bolt`): Ghost Frequency Filter, Static Uplink, Zero-Latency Relay
- how_it_works: 3 steps (`01`/`02`/`03` mono oversized numerals, `tune`/`graphic_eq`/`podcasts`, `TUNE`/`AMPLIFY`/`BROADCAST`) connected by flex horizontal track -> vertical mobile
- testimonials: 3 `.card`s; quote, CSS monogram avatars (`aspect-ratio:1/1`, mono initials, `grayscale(1)` -> color hover), fictional names/handles (e.g. `Mara V. - Pirate Radio Operator · @nightwave_47`)
- pricing: 3 `.card`s: `STATIC` ($0), `SIGNAL` ($9/mo, featured: 1px red border, `--shadow-accent`, notched `clip-path`, `BEST SIGNAL` badge, slight scale `>=1024px`, `.btn--accent`), `BROADCAST` ($29/mo); `check` lists
- faq: 5 native `<details class="faq__item">`/`<summary>` items with `expand_more` rotating 180deg on `[open]` (no JS needed)
- cta: glitch H2 `RESTORE THE SIGNAL`, supporting line, email capture (`you@darkrelay.net`, `Reacquire Feed`, `.is-loading` -> `.is-success` `SIGNAL ACQUIRED - welcome to the broadcast.` in `aria-live`)
- footer: 3 link groups (Product, Relay, Legal), social icons (`rss_feed`, `podcasts`, `alternate_email`), copyright `© 2025 Channel 47 Relay Cooperative. All frequencies reserved.`, mono sign-off `// END OF TRANSMISSION - CH·47`

## DO / DONT
- do: restrict `#c23b22` to ~10% visual weight; keep `>=90%` of glitch animation static and `<=3` flashes/sec; use `data-text` attribute for glitch pseudo-elements
- dont: never use CSS Grid; never use rainbow neon, glassmorphism card soup, purple-blue cyberpunk cliches, `#ffffff`, `16px+` rounded corners, or heavy drop shadows in dark mode; never use `#7a7a7a` below 24px
