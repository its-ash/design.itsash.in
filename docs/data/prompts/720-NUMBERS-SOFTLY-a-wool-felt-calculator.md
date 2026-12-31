# THEME: NUMBERS, SOFTLY - a wool felt calculator
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital CSS Neumorphism; pressed wool felt, extruded soft keycaps, warm cream surface, ambient radial glow, faint pure-CSS grain; always touchable and soft, never sharp or flat
- brand: wordmark "NUMBERS, SOFTLY"; web calculator landing page; tiers "Cotton" (free), "Wool" (pro), "Merino" (team); fictional testimonial names/roles

## TOKENS
- light: default first-visit theme; `--primary: #8b8680` (wool gray accents, focus rings, icon chips); `--secondary: #98938c` (gradients, dividers); `--text-primary: #3f3c38` (AA 4.5:1 darkened charcoal); `--text-secondary: #767170` (large text if AA verified); `--bg-primary: #efe8d8` (felt cream, gradient stop toward `#e4dbc9`); `--bg-secondary: #e6ddcc` (alternating bands, inset wells); `--border-default: #d8cfc0`; `--bg-blush: #d8cfc0`, `--bg-felt: #a49e96` (glow/gradient stops); `--text-success: #46694a`, `--text-error: #a1443a` (+ `--border-success`/`--border-error` variants); near-white `#fefefe` (never `#ffffff`); `--neu-light: rgba(254, 254, 254, 0.9)`, `--neu-dark: rgba(118, 113, 112, 0.35)`
- dark: `html.dark` overrides `@media (prefers-color-scheme: dark)`; `--bg-primary: #262220`, `--bg-secondary: #2d2825`, `--text-primary: #ece5d8`, `--text-secondary: #b3aca0`, `--border-default: #3d3630`; `--neu-light: rgba(255, 255, 255, 0.07)`, `--neu-dark: rgba(0, 0, 0, 0.55)`; retune success/error and clay-red `.btn--danger` for AA on charcoal
- shape: `--radius-sm: 10px`, `--radius-md: 18px`, `--radius-lg: 28px`, pill `999px` for primary CTAs; `--spacing-gap: clamp(1rem, 2.5vw, 1.5rem)`, `--spacing-section: clamp(4rem, 10vw, 7rem)`; `--z-dropdown: 10`, `--z-header: 40`, `--z-modal: 50`, `--z-toast: 60`; `--shadow-out-sm: -4px -4px 10px var(--neu-light), 4px 4px 10px var(--neu-dark)`; `--shadow-out-md: -8px -8px 18px var(--neu-light), 8px 8px 18px var(--neu-dark)`; `--shadow-out-lg: -12px -12px 28px var(--neu-light), 12px 12px 28px var(--neu-dark)`; `--shadow-in-sm: inset 3px 3px 7px var(--neu-dark), inset -3px -3px 7px var(--neu-light)`; `--shadow-in-md` (`5px 5px 12px` equivalents); plus `--shadow-sm`/`--shadow-md`
- motion: `--ease-standard: cubic-bezier(0.25, 0.8, 0.3, 1)`; `--transition-fast: 120ms`, `--transition-normal: 240ms`; keyframes under `prefers-reduced-motion: no-preference`: hero float, glow opacity pulse (`0.6` to `0.9`), staggered key press-flash (`nth-child` delays), scroll reveal fade-up, optional slow grain shift

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Quicksand` (500, 600, 700) for `--font-display`; `Nunito Sans` (400, 500, 600, 700) for `--font-base`; `font-variant-numeric: tabular-nums` on calculator readout
- scale: fluid `clamp()` sizing; footer text `>= 14px`; gradient-clipped headlines allowed only if AA contrast holds in both themes
- icons: Google Material Symbols Rounded only (`calculate`, `touch_app`, `visibility`, `lock`, `arrow_forward`, `star`, `check`, `close`, `expand_more`, `light_mode`, `dark_mode`, `add`, `remove`, `percent`, `backspace`, `equal`, `person`, `favorite`, `progress_activity`)

## COMPONENT OVERRIDES
- btn: neumorphic `--shadow-out-md` on `--bg-primary` family; pill radius + hover glow on `.btn--primary`; active sinks into felt (`--shadow-in-md`, `scale(0.97)`); focus ring `2px solid var(--primary)` with `3px` offset; `.is-loading` spins `progress_activity` or CSS ring; `.btn--danger` uses distinct clay-red treatment in both themes
- card: raised neumorphic panel (`--bg-primary` family, `--radius-lg`, `--spacing-gap` padding); hover `translateY(-2px)` + deeper shadow; `focus-within` border/glow highlight
- other: `.input` uses neumorphic inset pressed-well surface; background uses layered `linear-gradient(#efe8d8, #e4dbc9)` + fixed radial washes + pure-CSS grain (`repeating-radial-gradient`/`repeating-conic-gradient` at 2-3px scale on `body` or `body::after` at `opacity: 0.04-0.08`, `pointer-events: none`); radial glow layers (`#d8cfc0`/`#efe8d8`, `blur(40px+)`, `mix-blend-mode` multiply/overlay inside `isolation: isolate` wrappers); `.faq__item` rotates `expand_more` 180deg with single-open accordion behavior

## SECTIONS
- header: sticky bar; "NUMBERS, SOFTLY" wordmark + `calculate` inset chip; anchors (Features, How It Works, Testimonials, Pricing, FAQ); `light_mode`/`dark_mode` toggle
- hero: 2-col grid (copy | calculator) collapsing <768px; eyebrow, h1 "Numbers, softly.", 1-line value prop, "Start Calculating" (`arrow_forward`) + "See How It Works"; interactive functioning calculator mock (raised panel, inset `tabular-nums` `aria-live="polite"` readout, 4x5 CSS Grid keycaps `>=44px` with digits, `add`/`remove`/`close`/`percent`, `backspace`, `equal`, decimal, no `eval`); blurred radial glow behind + float + staggered key press-flash
- features: 3-col grid -> 1-col <768px; 3 `.card`s with inset icon chips: tactile felt keycaps (`touch_app`), focus-first minimal UI (`visibility`), local privacy (`lock`)
- how_it_works: 3-col grid -> stacked <768px; oversized inset number discs (`01`, `02`, `03`: Press, Read, Done) connected by pure-CSS soft dashed gradient line (hidden on mobile)
- testimonials: 3-col grid -> 1-col <768px; 3 cards with five `star` glyphs, quote, inset `person` avatar chip, fictional name + role; optional `.is-visible` scroll-reveal fade-up (visible without JS)
- pricing: 3-col grid -> 1-col <768px; "Cotton" (free, `.btn--ghost`), "Wool" (pro featured: `translateY(-6px)` >=768px, glow border + ambient glow, "Most Loved" badge with `favorite` + text, `.btn--primary`), "Merino" (team, `.btn--ghost`); 4-5 `check` rows per tier, CTAs anchor to Final CTA
- faq: 5-6 single-open items (offline use, keyboard support, dark mode, data privacy, platform availability)
- cta: large raised neumorphic panel; headline, 1-line subcopy, inset email input + "Get early access" button with local simulated validation, loading, and `aria-live="polite"` confirmation
- footer: subtle top hairline; brand + 1-line tagline, 3 link columns (Product, Company, Support), Material Symbol social icon buttons (`>=44px`), copyright year with static fallback

## DO / DONT
- do: keep every neumorphic element on the `--bg-primary` color family so dual-shadow extrusion reads cleanly; isolate blend/blur layers (`isolation: isolate`) so text and focus rings stay sharp; default to Light mode on first visit while keeping dark toggle functional
- dont: use `#ffffff`, sharp flat cards, `eval()` in calculator logic, image/SVG/data-URI grain textures, inline SVG icons, local icon fonts, or emoji
