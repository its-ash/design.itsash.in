# THEME: Retro-Comic Action Blueprint
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Golden Age superhero comics; energetic, heroic, nostalgic; thick black ink outlines, Ben-Day halftone dots, speech bubbles, explosive starbursts, vintage newsprint panels, loud onomatopoeia badges ("POW!", "BOOM!", "ZAP!"), bright primary colors; English comic copy.
- brand: Golden Age superhero comic voice throughout; real English copy (placeholders only where genuinely unspecified).

## TOKENS
- light: "Golden Age" (enforced default on first visit, overriding source light-only limitation while keeping dark toggleable); `--primary: #FF3333` (Action Red); `--secondary: #0099FF` (Comic Blue); `--bg-primary: #FFDD00` (Comic Yellow, never white); `--bg-secondary: #FEFEFE` (Newsprint White, never `#ffffff`); `--ink: #000000`; `--text-primary: #000000`; `--text-secondary: #1A1A1A`; `--text-success: #007A33`; `--text-error: #CC0000`; `--border-default: #000000`; `--border-error: #CC0000`; `--border-success: #007A33`; `--accent-yellow: #FFDD00`; `--halftone-dot: #000000`; `--halftone-size: 10px`.
- dark: "Midnight Ink" (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, `localStorage` key `theme`, light default on first visit); `--primary: #FF4D4D`; `--secondary: #33AAFF`; `--bg-primary: #12121C`; `--bg-secondary: #1E1E2A`; `--ink: #FFDD00` (outlines & hard shadows become yellow); `--text-primary: #FEFEFE`; `--text-secondary: #CFCFDD`; `--text-success: #4ADE80`; `--text-error: #FF6B6B`; `--border-default: #FFDD00`; `--border-error: #FF6B6B`; `--border-success: #4ADE80`; `--halftone-dot: rgba(255, 221, 0, 0.35)`.
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm: 3px 3px 0 0 var(--ink)`; `--shadow-md: 5px 5px 0 0 var(--ink)`; 4px solid `--ink` borders (3px on inputs, 6px option on featured card); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`.
- motion: `--transition-fast: 120ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (punchy "pow" overshoot).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts with `preconnect`; `--font-display: 'Bangers', 'Comic Neue', cursive` (headings, prices, buttons, action words; `letter-spacing: 0.03em-0.06em`); `--font-base: 'Comic Neue', 'Trebuchet MS', cursive` (body, answers, labels).
- scale: fluid `clamp()` sizing; hero H1 `clamp(3rem, 8vw, 7rem)`; white text on `--primary`/`--secondary` only at bold Bangers >= 1.25rem (smaller text on those fills uses black ink).
- icons: Google Material Symbols (Outlined) only, using `font-variation-settings` fill for filled `star` icons; glyphs: `light_mode`, `dark_mode`, `warning`, `progress`, `check_circle`, `error`, `close`, `arrow_forward`, `star`, `expand_more`.

## COMPONENT OVERRIDES
- btn: Bangers uppercase, 4px solid `--ink`, `--radius-md`, `--shadow-md`; `.btn--primary` (red, white text >= 1.25rem), `.btn--secondary` (comic blue), `.btn--ink` (black bg, yellow text), `.btn--danger` (red fill + `warning` icon + bold ink border); hover `translate(-2px, -2px)` + `7px 7px 0 var(--ink)`; focus `outline: 3px dashed var(--secondary); outline-offset: 3px`; active `scale(0.97)` + `2px 2px 0 var(--ink)`.
- card: `--bg-secondary`, 4px solid `--border-default`, `--shadow-md`, `--radius-md`, optional `.ben-day` corner accent; hover `translateY(-2px)` + `7px 7px 0 var(--ink)`; `:focus-within` border `--secondary`; `.skeleton` shimmer; `.card--empty` with Material icon inside `.burst`; `.card--featured` (red fill or 6px border + red header band, tilted `.burst` "MOST WANTED!", desktop `scale(1.03)`).
- other: Tailwind CDN for structural flex/gap/padding utilities only + BEM classes in `style.css`: `.ben-day` (radial halftone), `.speech-bubble` (`--radius-lg`, 4px ink border, `::after` CSS tail), `.burst` (12-point `clip-path` starburst + `::before` `inset: -5px` ink outline, `.burst--primary`/`--secondary`/`--yellow`, `.tilt--left`/`--right` `+-2deg`), `.action-word` (`text-shadow: 3px 3px 0 var(--ink)`), `.newsprint` (low-opacity CSS `repeating-linear-gradient`). `.input-group` uses 3px `--ink` border, `--bg-secondary`, `3px solid var(--secondary)` focus outline. `.modal` pops `0.9 -> 1` + fade over `rgba(0,0,0,0.6)` backdrop.

## SECTIONS
- header: No sticky nav bar; fixed top-right `.theme-toggle` button (`light_mode`/`dark_mode`).
- hero: `min-height: 90vh` centered flex column, `.ben-day` over `--bg-primary`; Bangers H1 (`clamp(3rem, 8vw, 7rem)`) with keyword in `.burst`/`.action-word`; `.speech-bubble` Comic Neue subheadline; `.btn--primary` ("Start Your Mission") + `.btn--secondary` ("See How It Works"); floating tilted "POW!"/"BOOM!" `.burst` badges.
- features: Bangers title + tilted kicker badge; 3 `.card` panels (`flex: 1 1 280px`) with Material icon inside `.burst`, Bangers title, Comic Neue copy.
- how_it_works: 3 `.card` panels headed by huge 1/2/3 numerals in `.burst`; connected by `4px dashed var(--ink)` line or `arrow_forward` icon (vertical or hidden on mobile).
- testimonials: 3 `.speech-bubble` quotes with filled `--primary` `star` ratings, italic Comic Neue quote, CSS circular initials avatar (thick ink border + colored bg + Bangers initials), name + role.
- pricing: 3 `.card` panels; middle `.card--featured` with "MOST WANTED!" tilted `.burst` and `.btn--ink` (others `.btn--secondary`); huge Bangers prices; `--text-success` `check_circle` feature lists; any destructive action uses `.btn--danger`.
- faq: `.faq__item` `.card` accordion (`<button class="faq__question">` in Bangers + 180deg rotating `expand_more`, `max-height`/`opacity` CSS transition).
- cta: Full-width `--primary` red (or yellow with heavy `.ben-day`), giant Bangers headline inside/behind `.burst`, inline `.input-group` + `.btn` (stacks on mobile); success sets `.btn--success` + `aria-live` "Welcome to the league, hero!".
- footer: `#000000` bg in light mode with `--accent-yellow`/`#FEFEFE` text (switches to `--bg-secondary` in dark mode); About, Contact, Privacy, Terms link groups, Material Symbol social icons, copyright; dashed focus rings + hover underline offsets.

## DO / DONT
- do: Build burst ink outlines, speech-bubble tails, halftone dots, and newsprint texture purely in CSS (`::before`/`::after` + gradients); make light mode default on first visit.
- dont: Never use pure `#ffffff` for `--bg-primary` or `#FEFEFE` surfaces; never place small white text on `--primary`/`--secondary`; no extra DOM nodes for tails/burst outlines; no inline SVGs or external images.
