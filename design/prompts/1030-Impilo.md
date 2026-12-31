# THEME: Impilo
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Clinical midnight-violet health-tech aesthetic; deep iris surfaces strictly within the violet family (zero neutral grays or pure black), surgical cyan/mint data signals, aggressive negative display tracking, and crisp dotted-outline single-word emphasis
- brand: Fictional health-tech brand, product, and English copy; NEVER use "Impilo", its logo, trademarks, or product names

## TOKENS
- light: `--color-cloud-white: #ffffff` (primary text/buttons on dark); `--color-pearl: #f4f4f6` (soft icon strokes, dividers, light-section bg; `#fefefe` if near-white needed); `--color-ash: #d8d8e3` (muted text on light sections, secondary borders); `--color-fog: #9494a9` (hairline dividers, disabled borders); hard color cut between dark (`#16165c`) and light (`#f4f4f6`) sections, zero gradients
- dark: `--color-deep-iris: #16165c` (page canvas, hero, primary surface; never an accent); `--color-iris-shadow: #232269` (1 level up: elevated cards); `--color-iris-glow: #403cd5` (highlighted metric blocks, featured pricing, footer, mid panels); `--color-iris-pulse: #5350cc` (filled primary buttons & active/pressed states only); `--color-iris-border: #4846c6` (card hairlines on dark); `--color-iris-veil: #524fe1` (border accent, hairlines); `--color-lilac-mist: #b1a6f6` (1-2px line-art stroke & decorative SVG ONLY, never text/fills); `--color-clinical-cyan: #00b1ff` (data, links, chart strokes, dotted word box ONLY, never large solid fills); `--color-cyan-soft: #59b4ff` (secondary cyan); `--color-mint-vital: #00ffaa` (positive health signals ONLY, never errors/warnings); `--color-teal-signal: #2ee9ff` (key data callouts); `.dark` + `prefers-color-scheme: dark` + `localStorage` toggle
- shape: `--radius-sm: 7px` (icons, dotted word box); `--radius-md: 16px` (inputs); `--radius-lg: 24px` (cards); `--radius-pill: 9999px` (buttons, tags, tabs); `--radius-card-elevated: 32px`; `--shadow-cta: 0 0 20px rgba(60, 57, 185, 0.4)`; `--spacing-gap: 8px`; max-width 1200px (dark sections full-bleed), section gap 80px, card padding 24px; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard` respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Manrope', sans-serif` (Google Fonts substitute for Gilroy); ONLY weights 500 (body, links, buttons, cards) and 600 (all headings/display); never weights 400 or 700, never a second typeface; preserve tight negative display tracking
- scale: caption 12px (lh 1.44, ls 0.24px); body-sm 14px (lh 1.44, ls 0.28px); body/card copy 17px (w500); subheading 18px (lh 1.44, ls -0.54px); heading-sm 24px (lh 1.44, ls -0.72px); heading 46px (lh 1.00, ls -1.84px); heading-lg 54px (lh 1.00, ls -2.16px); heading-xl 66px (lh 1.00, ls -2.64px); display 92px (lh 0.92, ls -6.9px / -0.075em); display-xl 124px (lh 0.92, ls -9.3px)
- icons: Google Material Symbols only; 7px radius icon containers; left-hero decorative line-art medical devices (stethoscope, monitor, laptop) in 1-2px `#b1a6f6` stroke with no fills; no local icon files

## COMPONENT OVERRIDES
- btn: 9999px pill radius; primary filled `#5350cc` (`--color-iris-pulse`) with `#ffffff` text and `--shadow-cta`; ghost pill with `#f4f4f6` text & border (16px 24px padding)
- card: `#232269` (`--color-iris-shadow`) bg, 24px radius, 1px `#4846c6` hairline, 24px padding; featured pricing uses `#403cd5` (`--color-iris-glow`) bg; never white card on dark canvas
- other: Word Highlight Box: 1px dashed `#00b1ff` border, 7px radius around single most important word per headline (max 1 per page)

## SECTIONS
- header: transparent 80px nav bar; logo left, centered `#ffffff` 17px w500 links with dropdown arrows, right pill "Request Demo" button (`#5350cc` fill, `#ffffff` text, `--shadow-cta`); includes theme toggle
- hero: full-bleed `#16165c`; left third: `#b1a6f6` 1-2px stroke-only line-art medical devices; right two-thirds: 92px Manrope w600 `#ffffff` headline (`-6.9px` tracking, 0.92 leading) with 1 dashed `#00b1ff` boxed word; 17px w500 `#f4f4f6` subtext; ghost `#f4f4f6` pill CTA; dashboard card overlapping bottom edge
- features: 3 dark canvas cards on `#16165c`; `#232269` bg, 24px radius, 1px `#4846c6`, 24px padding; 7px-radius icon box (`#b1a6f6`), 24px w600 `#ffffff` heading, 17px w500 `#f4f4f6` body
- how_it_works: 3 steps; 46-66px w600 `#00b1ff` step numbers, 24px w600 `#ffffff` title, 17px w500 `#f4f4f6` copy; horizontal desktop, vertical mobile
- testimonials: `#232269` cards, 24px radius; 17px w500 `#ffffff` quote, w600 `#ffffff` author, 14px `#f4f4f6` role, optional Material Symbols avatar
- pricing: 3 tiers (`#232269` base, `#403cd5` highlighted tier) with 1px `#4846c6` border, 24px radius; 66px w600 `#00b1ff` price; `#00ffaa` Mint Vital check icons; primary pill on highlighted, ghost pill on others
- faq: accordion; 18px w600 `#ffffff` questions, 17px w500 `#f4f4f6` answers, Material Symbols chevron
- cta: full-width `#16165c` band; 66px w600 `#ffffff` headline (optional dotted-outline emphasis word), 17px `#f4f4f6` subtext, `#5350cc` pill CTA
- footer: `#403cd5` Iris Glow bg, grouped secondary links in 14px w500 `#ffffff`; optional compliance badge pair in `#f4f4f6` Pearl light inversion band above footer with hard color cut (no gradients)

## DO / DONT
- do: keep all dark surfaces strictly in the violet family (`#16165c`, `#232269`, `#403cd5`, `#5350cc`); set all buttons/tags to 9999px radius; apply `-0.075em` (`-6.9px` at 92px) display tracking; restrict `#00b1ff` and `#00ffaa` to data/signal roles; use hard `#f4f4f6` color cuts between dark/light bands
- dont: never use neutral grays or pure black; never use Manrope weights 400 or 700 or a second typeface; never use `#00b1ff` as a large solid fill; never use `#00ffaa` for errors/warnings; never use `#b1a6f6` for text or fills; avoid sharp corners (<7px icons, <16px inputs, <24px cards); never use white cards on dark canvas or gradient transitions between dark/light sections
