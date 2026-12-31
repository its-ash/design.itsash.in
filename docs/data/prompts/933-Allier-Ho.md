# THEME: Allier Ho
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimal editorial creative-portfolio system; compact micro-typography (10px element gaps, 12px labels) with wide 100px section breathing room; flat borderless imagery
- brand: fictional creative studio (e.g., "NOVA ATELIER"), invented projects, testimonials, pricing, FAQ; never use "Allier Ho" or any real trademark/logo/product name

## TOKENS
- light: `--color-warm-paper:#fcfcfc` (`--bg-primary`, sole canvas, never `#ffffff` or cooler grays; `#fefefe` only where near-white needed); `--color-deep-ink:#000000` (`--text-primary`/`--text-error`/`--border-error`); `--color-press-black:#1c1c1c` (`--border-default`); `--color-charcoal-trace:#262626` (`--text-secondary`); `--color-ash:#a8a8a8` (`--bg-secondary`/tags); `--color-dusty-mauve:#6c5f7d` (`--primary`, sole chromatic surface fill); `--color-pale-sage:#cee6cc` (`--secondary`/`--text-success`/`--border-success`)
- dark: `.dark` and `@media (prefers-color-scheme: dark)` switch bg to `#1c1c1c`/`#262626`, text to `#fcfcfc`/warm light, dusty mauve and pale sage contrast-adjusted
- shape: `--radius-sm:0px`; `--radius-md:0px` (cards, panels, images strictly 0px); `--radius-lg:200px` (buttons/tags only); `--shadow-sm:none`; `--shadow-md:none`; `--spacing-gap:10px`; scale 4,6,8,10,18,20,40,60,100,120px; section gaps 100px, element gaps 10px; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:200`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:ease`; respect `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-crimson-pro` (weight 300 ONLY for 44-50px display headlines, never 400+); `--font-azeret-mono` (weight 400, bound to `--font-base`, body copy); `--font-system-sans-serif` (Inter substitute, reserved for nav/labels only)
- scale: `--text-caption:12px`; `--text-body:18px`; `--text-heading:44px`; `--text-display:50px`; display ls ~-1.5px, lh 1.15
- icons: Google Material Symbols only; no inline SVGs

## COMPONENT OVERRIDES
- btn: Pill Text Button: 200px radius, 10px 18px padding, transparent bg, 1px `#000000` border, 12px system-sans black text, no fill/shadow
- card: Project Showcase Card: full-bleed edge-to-edge image, 0px radius, no border/shadow, 20px top padding for caption (12px Azeret Mono uppercase black title + 10px gap + 12px system-sans `#a8a8a8` category tag)
- other: strict BEM naming (`.hero__panel`, `.btn--pill`); modal usable for FAQ expansion or pricing detail

## SECTIONS
- header: full-width minimal row, 20px vertical padding, `#fcfcfc` bg, no border/fill/shadow; brand wordmark left 12px system-sans uppercase; 3 links right (WORK, ABOUT, PLAYGROUND) 12px system-sans 40px gap + theme toggle
- hero: full-bleed borderless radius-free 3D sculptural render; Dusty Mauve `#6c5f7d` rectangular panel overlapping right third with Crimson Pro 44px 300 white headline (lh 1.15, ls -1.5px) + pill outline "LEARN MORE" button; left margin vertical service list (SERVICE, ART DIRECTION, BRANDING, CONCEPT IDEATION/DEVELOPMENT, INTERACTION DESIGN) in 12px Azeret Mono uppercase `#6c5f7d`, 10px row gap, no bullets/dividers
- features: centered Crimson Pro 44px 300 heading ("See the latest & greatest", second clause italic) + centered "VIEW ALL WORK" pill button at 40px gap; 3 Project Showcase Cards in a row (collapse on mobile)
- how_it_works: 3 numbered steps (12px Azeret Mono step label, Crimson Pro heading, body text); 100px section gap, 10px element gap
- testimonials: 2-3 flat quote blocks with Azeret Mono author name and role, no cards/shadows
- pricing: 3 columns with Crimson Pro tier name, price, Azeret Mono feature list, pill outline CTA; middle tier highlighted with Dusty Mauve `#6c5f7d` panel
- faq: accessible CSS-driven accordion (`aria-expanded`) or modal
- cta: centered Crimson Pro headline + pill button + validated newsletter/email form
- footer: `#fcfcfc` bg, 12px system-sans links (Privacy, Terms, Contact, Social), bottom-left page indicator ("1")

## DO / DONT
- do: keep Crimson Pro strictly weight 300 at 44-50px (ls -1.5px); use `#fcfcfc` as sole light canvas; use `#6c5f7d` as sole chromatic surface fill and `#cee6cc` for secondary accent border/tint; keep imagery edge-to-edge borderless
- dont: never use Crimson Pro 400+; never apply radius to cards/panels/images; never use `#ffffff`, cooler grays, shadows, glows, or elevation
