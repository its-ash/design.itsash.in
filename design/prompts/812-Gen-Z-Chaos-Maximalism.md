# THEME: Gen Z Chaos / Maximalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2023+ Internet Core, chaotic, maximalist, expressive, stickers, raw, mixed media, loud, ironic internet culture; light mode = cut-paper zine collage, dark mode = neon-on-black internet core
- brand: hyper-online ironic English voice (headline energy: "BE NORMAL ABOUT THE INTERNET (CHALLENGE: FAILED)"); zero external image assets (simulate GIF energy via pure-CSS loops: pulsing gradients, blinking stickers, spinning starbursts, `background-clip:text` gradient-shift)

## TOKENS
- light: `--bg-primary:#fefefe` or warm zine-paper off-white (never `#ffffff`); `--bg-secondary`; `--text-primary:#0A0A0A`; `--text-secondary`; `--primary`; `--secondary`; `--neon-magenta:#FF00FF`; `--neon-green:#00FF00`; `--neon-yellow:#FFFF00`; `--neon-blue:#0000FF`; `--text-success`; `--text-error`; `--border-default`; `--border-error`; `--border-success`; fill/text pairing: near-black text (>=4.5:1) on `--neon-yellow`, `--neon-green`, `--neon-magenta` fills; `#fefefe` text on `--neon-blue` fills (never black on blue); on light bg, neon hues restricted to fills, borders, stickers, and large display type (magenta only >=3:1), never body copy
- dark: `@media (prefers-color-scheme:dark)` and `.dark` (`localStorage` persistence): `--bg-primary:#0A0A0A` or darker; `--text-primary:#fefefe` or neon-tinted light; neon accents stay saturated; magenta/green/yellow text allowed on dark; `--neon-blue` never used as body text on dark (fills/borders/glows only, or lightened blue for display); body copy always uses `--text-primary` / `--text-secondary`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--spacing-gap`; hard offset "sticker" shadows `--shadow-sm` / `--shadow-md` (e.g. `4px 4px 0 var(--text-primary)`); fixed rotation utilities `.rotate-1`..`.rotate-4` (e.g. -6deg, 3deg, -2deg, 5deg); `--z-dropdown`, `--z-modal`, `--z-toast`; `overflow-x:clip` on `html`/`body` and `position:relative; overflow:hidden` on scattering parents
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; marquee CSS `translateX` loop (`aria-hidden="true"` track); jitter keyframes (`+-1px`, `+-0.5deg`) on decorative stickers and logo only; `prefers-reduced-motion:reduce` disables jitter, renders marquees static, disables sticker drag, minimizes transitions

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Bungee` -> `--font-display` (display/headings); `Space Grotesk` -> `--font-base` (body)
- scale: fluid `clamp()` sizing on `<h1>` and display elements
- icons: Google Material Symbols only (`progress_activity` rotating for loading, `check`, `warning`/error, stars, checks, social); stickers built from Material Symbols, typographic badges ("NEW!", "100%", "certified unhinged"), sparing emoji copy, CSS `clip-path` starbursts, thick borders, layered gradients

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger` (hot error color, thick border); loud sticker styling (thick border, hard offset shadow); rotation <=2deg without compromising 44x44px target or label readability; active `scale(0.97)`; high-contrast focus ring visible over busy backgrounds in both themes
- card: `.card` + `--feature`, `--step`, `--quote`, `--pricing`, `--skeleton` (shimmer keyframes), `--empty`; `--bg-secondary`, thick `--border-default`, hard offset shadow; hover `translateY(-2px)` + elevated "peel" shadow; overlapping `aria-hidden` corner stickers must never cover/clip text or controls
- other: `.sticker` (`aria-hidden="true"`, `pointer-events:none`, fixed rotations; optional pointer drag in `script.js` disabled under reduced motion); `.marquee` (single-line CSS track on solid backplate); `.input-group`, `.field`, `.field--valid`, `.field--error`; FAQ `<button aria-expanded>` + `role="region"` (`grid-template-rows:0fr -> 1fr` CSS transition); optional easter-egg "chaos mode" modal (`--z-modal`); noise/glitch via layered CSS gradients, `repeating-linear-gradient` scanlines, RGB-split `text-shadow` offsets

## SECTIONS
- header: display-font wordmark, anchor nav links, sticker-styled theme toggle (`aria-pressed`, `aria-label`); z-index above all scatter, below `--z-modal`
- hero: huge `clamp()` `<h1>` in `--font-display` with CSS gradient or RGB-split glitch treatment, ironic copy, `.btn--primary` neon fill + `.btn--secondary` outline, 1-2 rotated (`+-2deg`) marquee strips on solid backplates, 5-8 contained `aria-hidden` scattered stickers, layered CSS gradient + `mix-blend-mode` blobs behind solid text backplates
- features: `<h2>` + intro, 3 `.card--feature` cards with Material Symbol sticker badge, bold title, short copy, alternating rotations (-1.5deg, 1deg, -2deg)
- how_it_works: 3 `.card--step` items with oversized neon numerals `01`/`02`/`03` in `--font-display`, one-line copy, dashed border or rotated marquee divider
- testimonials: 3 chat-bubble / fake-screenshot `.card--quote` items (`@username`, quote, Material Symbol star rating) with varied rotations and neon fills (enforcing contrast pairing), optional slow marquee row of short reaction tags
- pricing: 3 `.card--pricing` tiers; middle tier loudest (neon border/fill, slight scale/rotation, sticker badge e.g. "THE MAIN CHARACTER", `.btn--primary`); outer tiers `.btn--secondary`; name, price, Material Symbol check list
- faq: 5-6 on-voice accordion items (`<button aria-expanded>` + `role="region"`)
- cta: full-bleed loud block, display headline, short copy, email `.input-group` + `.btn--primary` (loading -> simulated success/error in `aria-live`)
- footer: secondary links (About, Contact, Privacy, Terms), Material Symbol social links (`aria-label`), small print, on-voice sign-off

## DO / DONT
- do: place all text blocks on solid backplates (`--bg-primary` / `--bg-secondary`) above `mix-blend-mode:multiply/screen` and `filter:saturate(150%)` decorative layers; keep scatter below functional UI z-index; simulate GIF/glitch energy purely in CSS
- dont: use invalid `transform:rotate(random)`; place neon text on same-family backgrounds or black text on electric blue; use SVG `<filter>` glitch or external GIF/image assets; allow scatter to cause horizontal overflow or cover nav/focus/forms
