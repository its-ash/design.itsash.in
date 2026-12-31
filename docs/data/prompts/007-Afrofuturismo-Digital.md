# THEME: Afrofuturismo Digital
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Afrofuturismo Digital; Bold, Cultural, Futuristic; ancestral-tech (cosmic + tribal), radial symmetry, holographic masks, metallic gold accents, cosmic star fields, Kente geometric grids
- brand: English copy; real thematic content; zero lorem ipsum; zero external assets (`kente-pattern.svg` forbidden, recreate purely in CSS)

## TOKENS
- light: secondary light mode required; warm Sand-tinted near-white (`#F5EFE2` or `#fefefe`, never pure white) backgrounds paired with dark text; `--primary: #6A0DAD` (Royal Purple); `--secondary: #E6A817` (Sahara Gold); `--border-default: #E6A817`; `--accent-terracotta: #C1440E`; `--accent-teal: #014D4E`; `--accent-violet: #8F00FF`; `--accent-sand: #C2B280`; Obsidian Black `#0D0D0D`; semantic `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- dark: default aesthetic; Obsidian Black `#0D0D0D` backgrounds, `--text-primary: #FFBF00` (Warm Amber), Sand-tinted card backgrounds in testimonials; Royal Purple dominant brand, Sahara Gold accents/borders/headings
- shape: `--radius-sm/md/lg`; `--shadow-sm/md`; default glow shadow `0 0 20px rgba(106,13,173,0.5)`; `border: 2px solid #E6A817` on cards and key components; `text-shadow: 0 0 8px rgba(230,168,23,0.4)` on headings; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `@keyframes rhythm-pulse` (`1.5s ease-in-out infinite` pulsating glow on hero glow orbs, decorative rings, CTA glow, middle pricing tier)

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Josefin Sans', sans-serif` via Google Fonts; optional secondary display font (`'Space Grotesk'` or `'Cinzel'`); Tailwind Play CDN or clean custom CSS `@layer`/`@apply` mapped to variables (`.btn`, `.card`, `.input-group`)
- scale: headings styled with metallic gold gradient borders or `0 0 8px rgba(230,168,23,0.4)` text glow
- icons: Google Material Symbols only (navbar logo, feature icons, `check` in pricing, FAQ expand icon, footer socials)

## COMPONENT OVERRIDES
- btn: `.btn-primary` gold-bordered, `.btn-secondary`, `.btn-danger` (distinct in both themes for any footer destructive link); gold focus ring; `rhythm-pulse` glow on hero primary & final CTA
- card: `--bg-secondary`, `border: 2px solid #E6A817`, subtle purple glow shadow, hover `translateY(-2px)` + elevation shift, `:focus-within` gold border highlight
- other: pure-CSS Kente grid & geometric tribal patterns via repeating linear gradients + `background-blend-mode: soft-light`; cosmic star fields via CSS radial-gradient dots; concentric CSS rings for radial symmetry

## SECTIONS
- header: navbar with logo (text + Material Symbol), nav links, theme toggle (`aria-pressed`, `aria-label`) + `aria-live` region for toggle confirmation
- hero: radial-symmetric cosmic composition (concentric CSS rings, radial gradients), display headline, subheadline, `.btn-primary` gold-bordered + `.btn-secondary`, `rhythm-pulse` glow, kente-pattern background band
- features: 3 cards with Material Symbol and section-level accent rotation (Terracotta `#C1440E`, Deep Teal `#014D4E`, Electric Violet `#8F00FF`)
- how_it_works: 3 numbered steps (flex row -> column on mobile), connected by gold gradient line on desktop
- testimonials: 3 quote cards with initials-circle avatar placeholder, Sand-tinted backgrounds in dark mode
- pricing: 3 tiers; middle tier visually elevated (gold border, "Most Popular" badge, `rhythm-pulse` glow), `check` icon feature lists, CTA buttons
- faq: native `<details>`/`<summary>`, animated Material Symbol chevron, gold focus rings, CSS-only toggle
- cta: full-width cosmic section, large headline, single primary button with `rhythm-pulse` glow
- footer: brand block, secondary link columns, Material Symbols social icons, copyright line

## DO / DONT
- do: default to dark Obsidian + Warm Amber aesthetic while providing full light-mode switching; recreate `kente-pattern.svg`, star fields, and concentric motifs purely in CSS
- dont: reference external `kente-pattern.svg`, external images, or pure `#ffffff` light backgrounds; use inline SVGs
