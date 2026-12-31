# THEME: Risograph Zine Aesthetic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: tactile, retro-intellectual, approachable; Indie-print era; witty, warm, print-nerdy tone; Tailwind CSS (`@layer components` / `@apply` mapped to tokens) + BEM (`block__element--modifier`) consistently
- brand: `MISPRINT CLUB` (risograph print studio & zine-making community); English copy

## TOKENS
- light: "Paper" (default, `color-scheme: light`); `--bg-primary: #FDFBF6` (never `#ffffff`); `--bg-secondary: #F7F1E4`; `--text-primary: #1C1C5E`; `--text-secondary: #4B4B8F`; `--primary: #E63E85` (display >=24px or >=18.66px bold, borders, decoration only); `--primary-deep: #C2186D` (filled buttons, AA-safe small accent text); `--secondary: #0078BF` (links, focus rings, misregistration pass); `--riso-yellow: #FFE800` (chips/highlights with `--text-primary`; never text on light); `--riso-mint: #00A95C`; `--text-success: #006B39`; `--text-error: #C0272D`; `--border-default: #1C1C5E` (2px ink); `--border-success: #006B39`; `--border-error: #C0272D`; `--shadow-ink: #0078BF`; `--shadow-ink-accent: #E63E85`; decorative layers `mix-blend-mode: multiply`
- dark: "Night Press" (`color-scheme: dark`, `.dark` + `prefers-color-scheme: dark`, `localStorage`); `--bg-primary: #14143A`; `--bg-secondary: #1D1D4A`; `--text-primary: #FDFBF6`; `--text-secondary: #C9C6F0`; `--primary: #FF6FA5`; `--primary-deep: #FF6FA5`; `--secondary: #4FC3FF`; `--riso-yellow: #FFE800`; `--riso-mint: #3DDC84`; `--text-success: #3DDC84`; `--text-error: #FF7A70`; `--border-default: #FDFBF6`; `--border-success: #3DDC84`; `--border-error: #FF7A70`; `--shadow-ink: #4FC3FF`; `--shadow-ink-accent: #FF6FA5`; decorative layers switch `mix-blend-mode: multiply` -> `screen`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 10px`; `--radius-stamp: 255px 15px 225px 15px / 15px 225px 15px 255px`; `--shadow-sm: 3px 3px 0 var(--shadow-ink)`; `--shadow-md: 6px 6px 0 var(--shadow-ink)` (hard offset misprint shadows, zero blur on component shadows); `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`; `--z-grain: 4000`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.22, 0.61, 0.36, 1)`; `--ease-stamp: cubic-bezier(0.34, 1.56, 0.64, 1)`; cards/badges rotate `-2deg` to `2deg` and straighten to `0deg` on hover/focus; disable ticker, rotations, shimmer under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Work Sans'` (400, 500, 700, 900); `--font-display: 'Archivo Black'` (400) for masthead/display headings with 2-3px offset Riso Blue `text-shadow` at 50-65% opacity
- scale: fluid `clamp()` sizing; zero horizontal overflow from 320px up
- icons: Google Material Symbols Rounded (`dark_mode`, `light_mode`, `menu`, `progress_activity`, `close`, `check`, `expand_more`); CSS-only riso shapes (`repeating-radial-gradient` halftone fields, ink-bleed stacked layers); exception: fixed full-viewport coarse grain overlay (`pointer-events: none`, `--z-grain`, 4-6% opacity) may use one `feTurbulence` SVG data-URI as CSS `background-image` in `style.css`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-ghost`, `.btn-danger` (riso red); bold Work Sans, 2px `--border-default`, hard offset shadow; hover shadow 3px->6px + `translate(-2px,-2px)`; focus 3px `--secondary` outline + 2px offset; active `scale(0.97)` + shadow collapse to `0`; loading `progress_activity`
- card: `--bg-secondary`, 2px `--border-default`, `--shadow-sm`, `--radius-stamp` or `--radius-md`, slight rotation; hover `translateY(-2px)`, rotation `0deg`, shadow grows; `:focus-within` `--secondary` border
- other: `.badge-stamp`, `.section`, `.container-zine`; ink bleed = blurred larger lower-opacity layer under crisp shape; `filter: contrast(120%) brightness(90%)` on decorative artwork layers only; modal (if used) scales/fades at `--z-modal`

## SECTIONS
- header: sticky paper bg, bottom ink border; `--font-display` wordmark `MISPRINT CLUB`; anchor nav (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; "Start Printing" `.btn-primary`; mobile `menu` disclosure
- hero: masthead composition; oversized misregistered Archivo Black H1, subcopy, `.btn-primary` + `.btn-secondary`; CSS-only riso artwork (overlapping circles, halftone fields, blobs in pink/blue/yellow with multiply/screen blend + bleed underlayers) + rotated stamp badge; optional ink ticker strip below (static/paused under reduced motion)
- features: 3 cards with alternating rotations; Material Symbol inside rotated riso ink chip (yellow, blue, pink), title, 2-3 lines copy
- how_it_works: 3 steps with oversized misregistered display numerals (`01`/`02`/`03`), dashed ink connector (horizontal desktop, vertical mobile)
- testimonials: 3 zine-clipping cards (`--radius-stamp`, CSS tape/stamp visuals), oversized quote glyph, quote, initials in ink circle + role
- pricing: 3 tiers (e.g. Single Sheet, Stapled Zine, Full Press Run); middle tier featured on `--riso-yellow` panel with rotated `BEST VALUE` stamp badge + larger shadow; `check` icons in `--riso-mint`; `.btn-primary` featured, `.btn-secondary` others
- faq: 5-6 questions (turnaround, paper stocks, ink colors, file prep, bulk pricing, shipping); rotating `expand_more` + height transition
- cta: full-bleed layered ink panel (pink + blue multiply/screen layers), display headline, email `.input-group`
- footer: `#1C1C5E` ink block with `#FDFBF6` text in light mode (inverted in dark); columns (About, Workshops, Stockists, Careers, Contact, Privacy, Terms); labeled Material Symbol social links; copyright

## DO / DONT
- do: switch `mix-blend-mode` from `multiply` (light) to `screen` (dark); keep component shadows hard-offset with zero blur; straighten rotated cards to `0deg` on hover/focus
- dont: never use `#E63E85` for small text or filled buttons on light paper (use `--primary-deep: #C2186D`); never use `#FFE800` as text on light bg; never apply `contrast(120%) brightness(90%)` to text containers; never use `#ffffff` or inline `<svg>` DOM markup
