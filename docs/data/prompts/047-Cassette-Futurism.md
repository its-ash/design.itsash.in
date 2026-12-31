# THEME: Cassette Futurism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1970s-80s retrofuture; analog-digital nostalgia (CRT screens, VHS tracking, tape decks, CLI terminals, lo-fi hardware)
- brand: English in-theme copy using terminal prompts and tape-deck metaphors ("PRESS PLAY", "SIGNAL LOCKED", "TRACK 02", "END OF TAPE"); real product content, zero lorem ipsum; canonical dark default "Night Broadcast" + switchable light variant "Daylight Analog"

## TOKENS
- dark: "Night Broadcast" (`:root` default); `--primary:#33FF00` (CRT Green); `--secondary:#FFB000` (Phosphor Amber); `--bg-primary:#1B2838` (Deep Navy); `--bg-secondary:#333333` (Charcoal); `--text-primary:#E8E0D0` (Off-White); `--text-secondary:#999999` (Static Grey); `--text-success:#33FF00`; `--text-error:#FF5C5C`; `--border-default:#FFB000`; `--border-error:#CC0000`; `--border-success:#33FF00`; `--accent-red:#CC0000` (Tape Red: LED dots, REC, danger fills + light text); `--glow-green:rgba(51,255,0,0.3)`; `--glow-amber:rgba(255,176,0,0.3)`
- light: "Daylight Analog" (`.light` + `@media (prefers-color-scheme: light)` fallback); `--primary:#1B2838` (Deep Navy); `--secondary:#B87700` (darkened amber); `--bg-primary:#E8E0D0` (Off-White, never `#ffffff`); `--bg-secondary:#D2B48C` (Warm Beige); `--text-primary:#333333` (Charcoal); `--text-secondary:#5C5348` (darkened warm grey); `--text-success:#1E7A1E`; `--text-error:#A30000`; `--border-default:#333333`; `--border-error:#CC0000`; `--border-success:#1E7A1E`; near-zero glow
- shape: `--radius-sm:0px`, `--radius-md:2px`, `--radius-lg:4px` (sharp pixel corners); `3px solid` chunky borders; optional notched pixel corners via box-shadow step offsets or `clip-path` on hero/CTA panels; `--shadow-sm`/`--shadow-md` glow-based (e.g. `0 0 15px var(--glow-green)`); `--spacing-gap:1rem`; `--z-dropdown:1000`, `--z-scanline:9000`, `--z-modal:10000`, `--z-toast:11000`
- motion: `--transition-fast:120ms`, `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--ease-stepped:steps(5, end)` (terminal reveals); tape reel `rotate 4s linear infinite`; VU needle `±20deg` `3s ease-in-out infinite alternate`; scanline roll bar ~8s; VHS heading glitch 300ms (`translateX` jitter + `clip-path` slice + red/cyan chromatic text-shadow split) max once per ~8s on one element

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`; `'Press Start 2P'` (`--font-display`, headings); `'VT323'` (`--font-terminal`, terminal/LED/meter text, large sizes only); `'IBM Plex Mono'` 400/500/600 (`--font-base`, body copy `>=16px`)
- scale: fluid `clamp()` sizing; phosphor glow `text-shadow: 0 0 5px var(--primary)` on terminal text and amber glow on display headings (<=2px or none in light mode, never below AA)
- icons: Google Material Symbols Outlined via `<link>`; curated set `play_arrow`, `pause`, `close`, `check_circle`, `remove`, `star`, `tune`, `equalizer`, `memory`, `storage`, `terminal`, `bolt`, `album`, `mail`, `arrow_upward`, `replay`, `skip_previous`, `add`; tape reels (`repeating-conic-gradient` spokes + hub pseudo-element), VU tick scales (`repeating-conic-gradient`), LED dots, dot-matrix grids (`radial-gradient`) built in pure CSS divs/pseudo-elements only

## COMPONENT OVERRIDES
- btn: `3px solid var(--border-default)`; hover glow `0 0 15px var(--glow-amber)` + `brightness(1.1)`; focus ring `3px solid var(--secondary)` offset `3px`; active `scale(0.97)`; loading spinner styled as spinning tape reel or rotating `replay` icon; transient "SIGNAL LOCKED" / "TRACKING ERROR" feedback; `.btn--danger` uses Tape Red + Off-White (dark) / deep red + white (light)
- card: `var(--bg-secondary)`, `3px solid var(--border-default)`, sharp pixel corners; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border shifts to `var(--border-success)`
- other: `.modal` backdrop `rgba(0,0,0,0.75)` with scanline texture, sits at `--z-modal` above `--z-scanline`; `.input-group` amber focus ring + `check_circle` valid icon; global CRT scanline overlay on `body::after` (`repeating-linear-gradient` 2px/4px at `rgba(0,0,0,0.15)` dark, `rgba(51,51,51,0.08)` light, `pointer-events:none`, `z-index:var(--z-scanline)`)

## SECTIONS
- header: skip link "SKIP TO CONTENT"; top status bar with VT323 brand mark, LED cluster ("PWR ● ON", "SIG ● OK" dot+text pairs), hardware LED+ON/OFF theme toggle (`cf-theme` in `localStorage`, `aria-label="Switch theme"`), compact CTA
- hero: CRT screen container (`filter: brightness(1.1) contrast(1.2)` + inset radial vignette on container only); JS typewriter boot sequence (`> BOOT OK`, `> TAPE LOADED`, `> SIGNAL LOCKED`, blinking block cursor, sr-only full transcript); H1 in `Press Start 2P`; dual CTAs (`.btn--primary` "PRESS PLAY - GET STARTED", `.btn--ghost` "READ THE MANUAL" scroll to Features); tape-deck visual with 2 spinning reels, 2 VU meters (+ "PEAK" label), LED dot-matrix readout ("CH-04 · STEREO · 00:00:00"), PLAY/PAUSE reel toggle (`aria-pressed`), scroll cue
- features: "SIGNAL FEATURES"; 3 `.card` items in flex row (stack `<768px`) with pixel-bordered Material icon chip, `<h3>`, real copy
- how_it_works: "OPERATING INSTRUCTIONS"; 3 steps "TRACK 01/02/03" in LED dot-matrix style connected by a tape-path line (horizontal desktop, vertical mobile)
- testimonials: "USER LOGS"; 3 cassette J-card panels with quote, Material `star` icons + "5/5" text, name/role, "SIDE A · TRACK 0X" strip
- pricing: "SELECT YOUR SIGNAL"; 3 deck-plate panels; middle tier flagged "RECOMMENDED" (amber LED + visible label + stronger glow + `scale(1.02)` desktop); large VT323 prices; `check_circle` vs `remove` feature rows; CTAs open plan-confirmation modal
- faq: "FREQUENTLY ASKED QUERIES"; 5-6 Q&As in `<details>`/`<summary>` with chunky borders, Material `add` marker rotating to × on `[open]`, slide/fade reveal
- cta: "INSERT TAPE TO CONTINUE"; full-width pixel-notched panel with decorative reels, email `.input-group` + `.btn--primary`, `aria-live="polite"` feedback ("SIGNAL LOCKED - CHECK YOUR INBOX" / "TRACKING ERROR - VERIFY ADDRESS")
- footer: "END OF TAPE - REWIND" motif, decorative reel, brand blurb, 3 link columns (Product/Company/Support), Material social icons (`aria-label`), LED dot-matrix copyright, back-to-top button

## DO / DONT
- do: keep `prefers-reduced-motion` disabling roll bar, reel spin, VHS glitch, typewriter (instant lines + static cursor), LED blink (steady on), and smooth scroll while keeping static scanlines; pair every LED/status dot with visible text ("REC", "PEAK", "5/5"); keep modals/toasts above `--z-scanline`
- dont: never put `#33FF00` or `#FFB000` text on light bg, `#CC0000` body text on `#1B2838`, or `#ffffff` as light bg; never use inline SVGs, local icons, or SVG reels/VUs/LEDs; never apply `filter` to `body`; never add 0.1s infinite CRT flicker (photosensitivity hazard)
