# THEME: Suprematism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Kazimir Malevich 1913-1920s geometric abstraction; circles, rectangles, crosses, and tilted planes floating in space; limited 4-color palette (black, red, blue, ochre); feeling over representation; hard flat edges, zero rounding (circles only curve), zero shadows; signature `--tilt-plane: 8deg` solid rectangle floating behind/beside elements
- brand: invent 1 coherent geometric/creative fictional product in English; real final copy across all sections; no lorem ipsum

## TOKENS
- light: `--bg-primary: #f7f7f5`; `--bg-secondary: #ffffff` (explicit theme-declared white surface exception; undeclared near-white must use `#fefefe`); `--bg-surface-strong: #efefec`; `--primary: #d21f1f` (red); `--secondary: #1c4fa0` (blue); `--color-black: #16161a`; `--color-ochre: #e0a415`; `--text-primary: #16161a`; `--text-secondary: #55555c`; `--text-success: #1c4fa0`; `--text-error: #d21f1f`; `--border-default: #16161a`; `--border-success: #1c4fa0`; `--border-error: #d21f1f`; `--focus-ring: var(--secondary)`; migrate canonical `--color-*` names to mandatory tokens
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; `--bg-primary: #131316`; `--bg-secondary: #1d1d22`; `--bg-surface-strong: #26262d`; `--text-primary: #f7f7f5`; `--text-secondary: #a8a8b0`; `--border-default: #f7f7f5` (2px black borders invert to off-white); `--text-error: #ff7575`; `--border-error: #ff7575`; `--text-success: #8ab0f0`; `--border-success: #8ab0f0`; `--focus-ring: #8ab0f0`; keep `--primary`, `--secondary`, `--color-ochre` unchanged on large planes and filled buttons, use lightened variants for small text, icons, and thin borders
- shape: `--radius-sm: 0px`; `--radius-md: 0px`; `--radius-lg: 0px`; `--radius-pill: 999px`; `--shadow-sm: none`; `--shadow-md: none`; `--spacing-gap: 1rem`; `--tilt-plane: 8deg`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; 2px solid `--border-default` borders
- motion: `--transition-fast: 150ms var(--ease-standard)`; `--transition-normal: 300ms var(--ease-standard)`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; staggered 6-8s translate/rotate float keyframes on hero shapes; `prefers-reduced-motion: reduce` disables float keyframes, rotations, and transitions

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Jost` (400, 500, 700) as geometric Futura stand-in; `--font-base: 'Jost', 'Futura', 'Helvetica Neue', system-ui, sans-serif`; `--font-display: 'Jost', 'Futura', 'Helvetica Neue', sans-serif`
- scale: uppercase display `<h1>` with tight leading and fluid `clamp()` sizing; bold uppercase Jost on `.btn`
- icons: Google Material Symbols Outlined; required glyphs `menu`, `close`, `dark_mode`, `light_mode`, `arrow_forward`, `check`, `expand_more`, `error`, `check_circle`, `progress`

## COMPONENT OVERRIDES
- btn: 2px solid `--border-default`, `--radius-md` (0px), no shadow, bold uppercase Jost; `.btn--primary` (red ground, white text), `.btn--secondary` (surface ground, black border), `.btn--danger` (distinct in both themes); hover `transform: rotate(-1.5deg)`; active `scale(0.97)` resetting hover rotation to `0deg`; `:focus-visible` `outline: 3px solid var(--focus-ring); outline-offset: 2px`; loading fixes width and rotates a CSS tilted square or `progress` icon
- card: 2px solid `--border-default`, 0px radius, no shadow, `--bg-secondary`; `.card::after` ochre tilted bar floating off lower-left corner; hover `translateY(-2px)` (optional `rotate(-0.5deg)`); focus-within border shifts to `var(--secondary)`
- other: Tailwind or clean CSS extending canonical `.btn`, `.card`, `.input`, `.badge`, `.nav` via BEM exclusively; `.input` focus uses `border: var(--secondary)` + `box-shadow: 0 0 0 3px color-mix(in srgb, var(--secondary) 25%, transparent)`; blue/red semantics must pair with `check`/`error` icons + text; toast fixed bottom `--z-toast` with `check_circle`; no modal required

## SECTIONS
- header: sticky `.nav` with 2px border, surface ground, `::before` red tilted square; CSS geometric mark (black square + small red circle, `aria-hidden`) + wordmark; links, theme toggle, compact `.btn--primary`; `<=768px` collapses behind `menu` button opening absolute dropdown (`--z-dropdown`, surface ground, 2px border, `Esc` close)
- hero: 2-col flex; left: `.badge` kicker, uppercase `clamp()` `<h1>`, subcopy, `.btn--primary` + `.btn--secondary`; right: empty `aria-hidden` pure-CSS shape divs (`.geo-square`, `.geo-circle`) forming large tilted black square (Malevich homage), red rectangle, blue bar/cross, ochre plane, single circle; 6-8s staggered float, `pointer-events: none`, parent `overflow: clip`
- features: header (kicker, `<h2>`, intro) + 3 `.card`s in wrapping flex row; Material icon inside alternating black-square / red-circle geometric tile; `<h3>`, copy, ochre `::after` bar
- how_it_works: 3 steps in flex row; numeral inside square rotated `+-8deg` (`--tilt-plane`): step 1 black, step 2 red, step 3 blue; optional decorative thin black connecting line on desktop
- testimonials: 3 `.card`s with `<blockquote>`, circular initials avatar (only permitted curve; black/red/blue grounds, white initials), name + role
- pricing: 3 tiers; middle `.card--featured` has red tilted plane behind via `::before` (rotated `--tilt-plane`, `z-index: -1`) + `.badge` "Most Popular" (`--radius-pill`, blue ground, white text); large display price, `check` list, CTA (`.btn--primary` featured, `.btn` others)
- faq: 5-6 item accordion; `<h3><button class="faq__trigger">`, `expand_more` rotating `180deg`, `grid-template-rows: 0fr -> 1fr` (or `max-height`) over `var(--transition-normal)`
- cta: full-width band flanked (never underlaid) by 2-3 large clipped tilted planes (black/red/ochre); `<h2>`, supporting line, email capture form; 600-900ms simulated submit -> `.btn--success` + auto-dismiss toast
- footer: inverted ground (light: `--color-black` ground + `--bg-primary` text; dark: `--bg-surface-strong` ground + `--text-primary` text, distinct from page bg); geometric mark + 1-line desc, 4 link columns (Product, Company, Resources, Legal), 44px Material icon social buttons, copyright; hover underline offset or `--primary` shift

## DO / DONT
- do: keep `#ffffff` for light `--bg-secondary`; clip all tilted/floating geometry via parent `overflow: clip` and `body { overflow-x: hidden }`; extend supplied canonical `.btn`/`.card`/`.input`/`.badge`/`.nav` baseline
- dont: add rounded corners (except circles and `.badge` pills), shadows, modals, or overlap text/buttons with decorative planes
