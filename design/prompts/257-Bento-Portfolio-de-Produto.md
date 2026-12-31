# THEME: Bento Product Portfolio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalism & Swiss; visual, organized, modern, intuitive, detailed, curated, professional; 2026+ UCD; rigorous grid discipline, generous whitespace, restrained color, zero decorative noise; light grey + medium blue accents
- brand: Senior product designer portfolio; English copy only; real specific names, roles, companies, tier prices, FAQs, steps; seeded images (`https://picsum.photos/seed/<name>/800/500`)

## TOKENS
- light: `--bg-primary: #F0F2F5` (Light Grey, never pure white); `--bg-secondary: #fefefe` (substitutes `#FFFFFF`); `--text-primary: #333333`; `--text-secondary: #6C757D`; `--primary: #6495ED` (Medium Blue); `--secondary: #98FB98` (Mint Green, tags/success accents only, never light-bg text); `--accent-mint: #98FB98`; `--accent-peach: #FFDAB9`; `--accent-lavender: #E6E6FA` (all pastels pair with `--text-primary`); `--text-success: #1F7A4D`; `--text-error: #C0392B`; `--border-default: #E2E5EA`; `--border-error: #C0392B`; `--border-success: #1F7A4D`
- dark: mandatory override of source exclusion; `.dark` & `prefers-color-scheme: dark`; `--bg-primary: #17191D`; `--bg-secondary: #21252B`; `--text-primary: #F0F2F5`; `--text-secondary: #A6AEB8`; `--primary: #7FA8F0`; `--secondary: #98FB98`; `--accent-mint: #24463C`; `--accent-peach: #4A382A`; `--accent-lavender: #3A3653` (dark desaturated surfaces + light text; original pastels allowed on small icons/tags); `--text-success: #7FD9A4`; `--text-error: #F08A7A`; `--border-default: #343941`; `--border-error: #F08A7A`; `--border-success: #7FD9A4`; `--shadow-sm: 0 2px 6px rgba(0,0,0,0.4)`; `--shadow-md: 0 10px 30px rgba(0,0,0,0.5)`
- shape: `--radius-sm: 6px`; `--radius-md: 10px`; `--radius-lg: 16px`; `--shadow-sm: 0 2px 6px rgba(0,0,0,0.04)`; `--shadow-md: 0 10px 30px rgba(0,0,0,0.08)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`; container max-width ~1200px; breakpoints ~640/768/1024px
- motion: `--transition-fast: 150ms ease-in-out`; `--transition-normal: 300ms ease-in-out`; `--ease-standard: ease-in-out`; transition specific properties (`transform`, `box-shadow`, `background-color`, `color`, `border-color`) instead of `all`; reduced-motion disables transforms & shimmer

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter', sans-serif` (Google Fonts 400/500/600/700)
- scale: fluid `clamp()`; large tight-tracking H1; section H2s; small uppercase letter-spaced eyebrows; strict h1-h3 hierarchy
- icons: Google Material Symbols (Rounded or Outlined); theme (`dark_mode`/`light_mode`), process (`search`, `edit`/`design_services`, `rocket_launch`), footer (`mail`, `alternate_email`, `public`), checks, FAQ chevrons, quotes, hamburger, button arrows

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`; Inter 600; `.is-loading` uses CSS border spinner or animated Google Icon
- card: `.bento-project-card` (`--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`); `.project-thumbnail` (16/10 aspect ratio, `object-fit: cover`, rounded top corners, `overflow: hidden`, CSS shimmer skeleton cleared via `load` listener); `.preview-hover` (hover/`:focus-within`: thumbnail `scale(1.05)`, gradient overlay + "View Project" + arrow fades in, `translateY(-2px)` + `--shadow-md`); `.card` base for feature/step/testimonial/pricing
- other: Tailwind Play CDN acceptable mapped to CSS variables; flat hyphenated naming only (`.hero-grid`, `.feature-card`, `.step-card`, `.pricing-card`, `.faq-item`, `.footer-link`, `.input-group`); Bento grids use CSS Grid (collapse 1-col mobile); no modal required (optional project preview dialog); JS scope strictly theme toggle persistence, mobile menu, FAQ accordion, thumbnail skeleton `load`, CTA email validation/feedback

## SECTIONS
- header: sticky; text logo mark; anchors (Features, Process, Testimonials, Pricing, FAQ); theme toggle; mobile hamburger -> keyboard slide-down panel (`aria-expanded`); `scroll-margin-top` anchor offset
- hero: eyebrow, large H1, subheadline, primary CTA + secondary link; CSS Grid Bento mosaic (`.hero-grid`) of 4-5 `.bento-project-card` tiles with asymmetric spans (e.g. one 2x2, others 1x1/1x2); mobile stacks text above 1-col mosaic
- features: eyebrow + H2 + description; 3 Bento cards (1 wide + 2 standard, or equal thirds); Material Symbol inside pastel rounded square rotating mint/peach/lavender tints, title, concise description
- how_it_works: 3 numbered steps (`01`/`02`/`03`) with process icons (`search` -> `edit`/`design_services` -> `rocket_launch`), subtle horizontal connector line on desktop, stacked on mobile
- testimonials: 3 quote cards with quote icon, quote, author name, role/company, circular avatar (seeded image or CSS initials)
- pricing: 3 tiers (e.g. Essential / Professional / Studio); middle tier elevated (`--primary` border, "Most Popular" badge, stronger shadow, primary CTA vs secondary/outline); Material Symbol check lists
- faq: 5-6 item accordion; first item open by default; rotating chevron; smooth CSS height transition
- cta: full-width Bento panel, headline, supporting line, email `.input-group` + submit; if bg is `--primary` (`#6495ED`), all text must be `#1B2A4A` (>=4.5:1), never white or `#333333`
- footer: brand blurb; link columns (Work, Company, Resources); social links as text or Material Symbols (`mail`, `alternate_email`, `public`); copyright; back-to-top link

## DO / DONT
- do: implement full light/dark tokens despite source excluding dark mode; enforce `#1B2A4A` text on `#6495ED` CTA panel; include `.bento-project-card`, `.project-thumbnail`, `.preview-hover` verbatim
- dont: use `#ffffff` anywhere; use `--secondary` mint green as text on light backgrounds; use `transition: all`; add unrequested JS behaviors or BEM/mixed class naming
