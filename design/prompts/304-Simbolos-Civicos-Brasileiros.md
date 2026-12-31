# THEME: Brazilian Civic Symbols
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Informative, symbolic, engaging, modern civic education platform ("Cidadania Digital 2026+"); inspired by Aloisio Magalhaes' graphic identity: abstract geometric symbols, clean impactful sans-serif type, clear infographics/data visualizations, highlight-on-hover micro-interactions, section concept "reveal" transitions.
- brand: Civic education on Brazilian civic symbols (flag, national anthem, coat of arms, national seal), digital citizenship, community engagement; translate Portuguese source concepts into real English copy; keep CSS vars, classes, and filenames in English/ASCII.

## TOKENS
- light: `--primary:#009739` (Flag Green); `--secondary:#FFD700` (Gold Yellow); `--accent:#002776` (Sky Blue); `#FF8C00` (Vibrant Orange supporting highlight); `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary:#F0F0F0`; `--text-primary:#000000`; `--text-secondary:#333333`; `--text-success:#009739`; `--text-error:#E4002B`; `--border-default:#d4d4d4`; `--border-success:#009739`; `--border-error:#E4002B`.
- dark: mandatory full dark token set under `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`/`<body>` (overrides source light-only spec); contrast-verified pairings in both modes.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast:0.2s`, `--transition-normal:0.4s ease-in-out`, `--ease-standard`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Montserrat` (`--font-heading`, impactful headings) + `Inter` (`--font-base`, body).
- scale: clean impactful sans-serif hierarchy; fluid sizing.
- icons: Google Material Symbols only.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger` (visually distinct in both modes).
- card: `--bg-secondary` surface, subtle borders, `--shadow-sm`; hover `translateY(-2px)` + shadow shift for important information highlight.
- other: Tailwind CSS (CDN/compiled) or clean custom CSS (`@layer`/`@apply`) mapped to `.btn`, `.card`, `.input-group`; `.infographic-element` & `.symbolic-graphic` classes for CSS-built abstract geometric shapes (circles, triangles, arcs in flag colors `#009739`, `#FFD700`, `#002776`, `#FF8C00`; no images needed); concept reveal `.section--reveal` -> `.section--visible` via IntersectionObserver.

## SECTIONS
- header: nav w/ visible theme toggle (`aria-pressed`, `aria-label`).
- hero: Aloisio Magalhaes inspired geometric `.symbolic-graphic` / `.infographic-element` composition, Montserrat headline, civic education intro.
- features: 3 cards highlighting Brazilian civic symbols & infographics w/ hover highlight lift.
- how_it_works: 3 steps.
- testimonials: 3 realistic quotes w/ names & roles.
- pricing: 3 tiers (e.g. Free "Cidadao", Pro "Educador", Institutional) w/ highlighted featured tier.
- faq: 5-6 questions; CSS `max-height`/opacity transition, rotating Material Symbol chevron.
- cta: newsletter/signup `.input-group` w/ `aria-live="polite"`.
- footer: primary links + secondary columns (About, Resources, Legal), Material Symbol social icons, copyright.

## DO / DONT
- do: implement dark mode despite source light-only note; verify contrast in both modes; keep all copy English and code ASCII/English.
- dont: no `#ffffff` page backgrounds (use `#fefefe`), no inline SVG or local icon files, no lorem ipsum.
