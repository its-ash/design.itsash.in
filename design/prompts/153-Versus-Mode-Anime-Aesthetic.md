# THEME: Versus Mode Anime Aesthetic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dynamic, competitive, high-octane arcade fighting game "versus screen" era; cel-shaded comic illustration built purely in CSS
- brand: arcade fighting-game announcer voice in English; zero external image assets (only labeled 16:9 trailer demo frame in modal)

## TOKENS
- light: none (dark-only mode; omit light mode and theme toggle)
- dark: sole `:root` palette; `--bg-primary:#1a0f1f`; `--bg-secondary:#251533`; `--bg-elevated:#2f1c40`; `--text-primary:#ffffff`; `--text-secondary:#c9b8d8`; `--primary:#ffcc00` (gold); `--secondary:#00ccff` (P1 blue); `--p1:#00ccff`; `--p2:#ff0055`; `--energy:#00ff00`; `--text-success:#00ff00`; `--text-error:#ff0055`; `--border-default:rgba(255,204,0,0.35)`; `--border-accent:#ffcc00`; `--border-error:#ff0055`; `--border-success:#00ff00`; gold/blue/green fills pair with `#1a0f1f` text
- shape: `--radius-sm:0`; `--radius-md:0`; `--radius-lg:0` (jagged `clip-path:polygon(...)`, no rounding); structural `border:2px solid #ffcc00`; hard comic offset shadows `--shadow-sm:4px 4px 0 rgba(0,0,0,0.55)`, `--shadow-md:8px 8px 0 rgba(0,0,0,0.55)`, `--shadow-p1:6px 6px 0 #00ccff`, `--shadow-p2:6px 6px 0 #ff0055`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.34, 1.56, 0.64, 1)`; VS pulse, HUD health-bar fill on load, IntersectionObserver `.is-visible` reveals; disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Russo One` (display: headings, HUD, buttons, badges; `--font-display`) + `Chakra Petch` (body; `--font-base`)
- scale: fluid `clamp()` typography; reduce `skew(-10deg)` angles and `clip-path` complexity <=768px to prevent clipped text
- icons: Google Material Symbols (Outlined) only; `progress_activity` spinner, `close` button, check marks, stars, CSS avatar emblems

## COMPONENT OVERRIDES
- btn: skewed/corner-cut with `Russo One` label; `.btn--gold` (gold bg, `#1a0f1f` text), `.btn--p1` (`#00ccff` bg, `#1a0f1f` text), `.btn--p2` (`#ff0055` bg, bold `#ffffff` text), `.btn--ghost` (transparent, gold border), `.btn--danger` (P2 red); `:focus-visible` 3px gold outline + 3px offset; `.is-loading` uses `progress_activity` or CSS border spinner
- card: jagged `clip-path`, `--bg-secondary`, `--border-default` sharpening to `--border-accent`, hard offset shadow; `.card--skeleton` shimmer + `.card--empty` Material Symbol fallback
- other: hand-authored CSS organized in `@layer` (`tokens`, `base`, `layout`, `components`, `utilities`); `transform:skew(-10deg)` on badges, HUD, CTAs, display type (un-skew inner text for legibility); halftone dot texture (`radial-gradient`), speed lines (low-opacity `repeating-linear-gradient`), controlled elemental energy glows; trailer modal (`role="dialog"`, `aria-modal="true"`, opening/open/loading/success/error/closing CSS transitions, 16:9 labeled demo frame, focus trap, Esc/overlay close)

## SECTIONS
- header: integrated into hero fighting-game HUD strip
- hero: "VS Split Screen" full-viewport diagonal `clip-path` split over `#1a0f1f` (left P1 Blue `#00ccff`, right P2 Red `#ff0055`); center massive skewed `Russo One` gold "VS" emblem with hard shadow + pulse; two CSS-constructed fighter avatars (jagged `clip-path` frame, layered cel gradient fill, large Material Symbol glyph, nameplate, P1/P2 tag); top HUD strip (`aria-hidden="true"`): two skewed animated health bars, round-win pips, "99" timer; announcer headline/subheadline; CTAs "Enter the Arena" (gold) + "Watch Trailer" (ghost, P2 red accent, opens modal)
- features: 3 jagged `clip-path` cards with 2px gold borders, hard shadows, Material Symbol icon, title, copy; per-card border/icon accent: card 1 gold, card 2 P1 blue, card 3 P2 red
- how_it_works: 3-step combo chain; skewed gold badges "ROUND 1", "ROUND 2", "FINAL ROUND" connected by diagonal CSS lines; icon, title, description per step
- testimonials: fighter-select "player cards" with CSS avatar frame, gamer tag, rank badge (Energy Green `#00ff00`), quote, Material Symbol star rating
- pricing: 3 tiers ("Rookie", "Challenger", "Champion"); middle tier highlighted with gold border, skewed "MOST POPULAR" banner, slight scale-up; Material Symbol check lists + per-tier CTA
- faq: `<button aria-expanded>` accordion with skewed question badges and smooth CSS height transition
- cta: full-bleed jagged banner echoing P1 blue/P2 red split; "READY? FIGHT!" style headline; `.input-group` email form exercising all validation states + visible success state
- footer: multi-column secondary links, Material Symbol social icons, mini VS emblem, copyright

## DO / DONT
- do: enforce strict BEM naming; construct fighter avatars via CSS `clip-path` + gradients + Material Symbols; mark decorative HUD `aria-hidden="true"`
- dont: add light mode, theme toggle, rounded borders, blurred structural shadows, external images, or unrequested placeholders beyond the modal 16:9 trailer frame
