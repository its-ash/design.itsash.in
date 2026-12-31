# THEME: 8-Bit Retro Terminal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Technical, Nostalgic, Cryptic; 1980s computing and arcade CRT terminal aesthetic; dark mode default.
- brand: English retro-terminal/arcade copy only ("INSERT COIN TO CONTINUE", "PLAYER 1 READY", "> SYSTEM ONLINE"); zero lorem ipsum.

## TOKENS
- dark: default theme; `--bg-primary: #050505`; `--text-primary: #2CFF56` (phosphor green); `--accent: #FFB200`; `--pixel-white: #FFFFFF`; `--coin-yellow: #FFD700`; `--heart-red: #FF0000`; CRT glow `0 0 8px rgba(44, 255, 86, 0.6)`; plus `--primary`, `--secondary`, `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`.
- light: paper terminal / beige CRT aesthetic (never pure white; `#fefefe` max where near-white is needed); off-white/beige surfaces paired with dark green/black text for strict contrast pairing.
- shape: `--radius-sm: 0` (sharp pixel edges preferred), `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`; chunky 4px borders (`border: 4px solid var(--text-primary)` / `--border-default`); offset solid pixel shadow (`box-shadow: 4px 4px 0 var(--accent)`); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS `@keyframes` blinking cursor (`▮` or `_`); fixed full-viewport 2px `repeating-linear-gradient` scanline overlay at low opacity + optional subtle flicker animation (disable blink/flicker under `prefers-reduced-motion`).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `"Press Start 2P"` bound to `--font-base` (headings/labels only); secondary readable Google Font (`"VT323"` or `"Share Tech Mono"`) for body copy; `image-rendering: pixelated` on all imagery.
- scale: crisp pixel heading hierarchy in `"Press Start 2P"` with CRT phosphor `text-shadow` glow (`0 0 8px rgba(44, 255, 86, 0.6)`) on primary text/headings; readable monospace body sizing in `"VT323"` / `"Share Tech Mono"`.
- icons: Google Material Symbols/Icons only (raw inline SVGs and local icon files forbidden), rendered with pixelated/boxy framing; decorative pixel hearts (`--heart-red`) and coins (`--coin-yellow`) as theme accents.

## COMPONENT OVERRIDES
- btn: chunky 4px borders, sharp 0px corners, offset solid pixel shadow (`box-shadow: 4px 4px 0 var(--accent)`), pressed state `scale(0.97)` or 2px translate mimicking pixel press, pixel-style focus ring; `.btn-danger` visually distinct with `--heart-red` in both themes.
- card: `.card` and `.terminal-frame` use `--bg-secondary`, chunky 4px `--border-default`/`--text-primary` borders, pixel shadow elevation, hover `translateY(-2px)` or shadow shift; terminal window title bar with `● ● ●` dots or `[ FILE: about.txt ]` labels.
- other: pixel-styled `LIGHT/DARK` theme toggle switch (`aria-pressed`, `aria-label`); decorative binary strings (`01001000 01101001`) via CSS-generated or repeated text spans; fixed full-viewport CRT scanline overlay; `.terminal-frame` utility class.

## SECTIONS
- header: includes visible pixel-styled `LIGHT/DARK` theme toggle switch (dark mode default).
- hero: ASCII/pixel-art logo/title inside `.terminal-frame`, blinking cursor (`▮` or `_`) tagline, primary CTA (`START GAME`) + secondary CTA, decorative binary string background.
- features: 3 `.terminal-frame` cards, each with a Material Icon, title, and description.
- how_it_works: 3 numbered steps styled as `LEVEL 1` / `LEVEL 2` / `LEVEL 3` with connecting pixel dividers.
- testimonials: 3 quotes styled as chat/console logs using pixel hearts (`--heart-red`) as "lives" ratings instead of stars.
- pricing: 3 `.terminal-frame` tier cards; middle tier highlighted as `MOST PLAYED` with `--accent`/`--coin-yellow` styling; each tier has a CTA button.
- faq: `<details>`/`<summary>` or ARIA-compliant accordion with CSS-transitioned open/close.
- cta: full-width `.terminal-frame`, blinking cursor, single prominent button.
- footer: secondary links (About, Docs, Support, Privacy, Terms), small `©` line, decorative `HIGH SCORE` element.

## DO / DONT
- do: default to dark phosphor green (`#2CFF56`) on `#050505`; disable scanline flicker and cursor blink under `prefers-reduced-motion`; apply `image-rendering: pixelated` to imagery; pair states with icons/text rather than color alone.
- dont: use pure white (`#FFFFFF` as page background) in light mode; use `"Press Start 2P"` for body copy; include raw inline SVGs or local icon files; use placeholder/lorem ipsum text.
