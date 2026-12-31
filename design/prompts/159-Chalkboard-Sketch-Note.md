# THEME: Chalkboard Sketch-Note
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Classic Classroom era; Educational, Approachable, Structured; blackboard aesthetic, white hand-drawn chalk sketch on dark matte slate, doodle icons, ribbon banners, schematic arrows, grainy chalk dust
- brand: original English educational copy across all sections; no lorem ipsum

## TOKENS
- dark: primary/default presentation (dark-first); `--primary: #F4D03F` (chalk yellow accent); `--secondary: #FFCC80` (pastel); `--bg-primary: #263238` (slate board); `--bg-secondary: #37474F` (raised panel); `--text-primary: #F5F5F5` (chalk white); `--text-secondary: #B0BEC5`; `--text-success: #A5D6A7`; `--text-error: #EF9A9A`; `--border-default: #546E7A` (eraser grey); `--border-error`; `--border-success`
- light: mandatory "paper/notebook" variant; `#fefefe` paper background, `#263238` chalk-ink text, `#F4D03F` accent preserved with darkened contrast pairing (`#263238` text on all light/pastel surfaces)
- shape: `--radius-sm: 2px`; `--radius-md: 6px`; `--radius-lg: 12px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`; wood-frame border `10px solid #5D4037` on main board container; dashed borders `2px dashed var(--border-default)`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Kalam', sans-serif` (Google Fonts); optional second Google Font (e.g., `Patrick Hand` or `Caveat`) for headings
- scale: fluid sizing; pastel marker underline highlights on headings via `background: linear-gradient(...)`
- icons: Google Material Symbols (doodle/educational metaphors); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: primary CTA styled as hand-drawn chalk-outline button; secondary CTA as filled pastel (`#263238` dark text); chalk-style focus ring using `--primary`; `.btn-danger` distinct in both themes
- card: `--bg-secondary` panel on slate board, `2px dashed var(--border-default)` chalk borders, subtle grain, alternating slight tilt (`transform: rotate(-0.5deg)`)
- other: slate texture `background-color: #263238` + grain overlay `background-image: url('https://www.transparenttextures.com/patterns/black-scales.png')` framed by `10px solid #5D4037` wood border; inputs styled as hand-drawn chalk underline fields with chalk outline focus ring; schematic arrows; ribbon banners

## SECTIONS
- header: sticky nav + theme toggle (dark slate board <-> light notebook paper)
- hero: chalkboard headline with pastel marker stroke highlight, subhead, chalk-outline primary CTA + pastel secondary CTA
- features: 3 tilted/dashed chalk `.card`s with Material Symbol doodle icons
- how_it_works: 3 steps linked by schematic chalk arrows
- testimonials: chalk quote cards with author names and roles
- pricing: 3 tiers; recommended tier highlighted with hand-drawn "Most Popular" ribbon banner and `--primary` accent border
- faq: keyboard-operable button accordion (`aria-expanded`, `aria-controls`) with CSS transitions
- cta: newsletter/signup capture with chalk-underline input + validation feedback
- footer: secondary links on board surface

## DO / DONT
- do: pair `#263238` dark text on all light/pastel surfaces (pastel buttons, ribbons, light notebook mode); achieve chalk, wood-frame, and marker effects via CSS
- dont: inline SVGs, local icon files, lorem ipsum, light text on pastel or `#F4D03F` surfaces
