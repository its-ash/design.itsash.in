# THEME: Maracatu Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: rhythmic, bold, cultural, energetic; era: Digital Afro-Brazilian Tradition; Pernambuco maracatu percussion, carnival drums, tribal geometric patterns, banners/flags, layered CSS fabric/leather textures
- brand: Maracatu Tech; English copy referencing maracatu authentically (alfaia drums, gongue, Pernambuco, carnival, African-Brazilian heritage) with accuracy and respect; no caricature, no lorem ipsum

## TOKENS
- light: `--bg-primary: #F7EFDD` (warm parchment/fabric, never pure white; `#fefefe` only where near-white required); `--primary: #C41E3A` (Intense Red); `--secondary: #DAA520` (Imperial Gold); `--text-primary: #0D0D0D` (Deep Black); `--text-secondary`: muted warm brown; `--text-success: #009B3A` (Flag Green); `--text-error: #FF4500` (Fire Orange); `--border-default: #DAA520`; `--border-error`; `--border-success`; `--accent-royal: #002FA7`; `--accent-purple: #6A0DAD`
- dark: signature aesthetic (`@media (prefers-color-scheme: dark)` and `.dark`); `--bg-primary: #0D0D0D` (Deep Black); `--bg-secondary: #1A1A1A`; `--text-primary: #FFFFFF` (on dark surfaces only); `--text-secondary`: muted gold/warm gray; `--border-default: #DAA520`; retains `--primary`, `--secondary`, `--accent-royal`, `--accent-purple`, `--text-success`, `--text-error`; white text only on dark bg (large/bold white text on Intense Red); gold on Deep Black for accents
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`; `--glow-gold: 0 0 20px rgba(218,165,32,0.3)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; ornamental `3px solid #DAA520` borders in both modes
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; drum-beat `@keyframes pulse` (`2s ease-in-out infinite`, scale + gold-glow); `prefers-reduced-motion: reduce` disables pulse, bounce, shimmer, transform animations while keeping instant state changes

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>` or `@import`: `--font-heading: 'Bebas Neue', 'Oswald', sans-serif`; `--font-base: 'Roboto', sans-serif`
- scale: fluid `clamp()` sizing; headings, nav links, buttons, labels use `text-transform: uppercase; letter-spacing: 0.15em;` with strong visual weight; body paragraphs stay sentence-case Roboto
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `menu`, `format_quote`, `star`, `check_circle`, `cancel`, `expand_more`); decorative pennant/banner shapes built with pure CSS `clip-path` or gradient triangles; no SVGs, local icons, external images, or emoji icons

## COMPONENT OVERRIDES
- btn: uppercase, `letter-spacing: 0.15em`; `.btn--primary` (`#C41E3A` fill, white text, `3px solid #DAA520` border); `.btn--secondary` (gold fill or gold outline); `.btn--danger` (`#FF4500`/red, distinct in both themes); hover brightness shift + `var(--glow-gold)`; gold focus ring
- card: `--bg-secondary` fill, `3px solid #DAA520` border, `--radius-md`; hover `translateY(-2px)` + gold glow shadow; focus-within highlights golden border; subtle fabric/leather texture via low-opacity layered CSS gradients
- other: Tailwind CSS (`@layer`/`@apply`) or clean custom CSS mapped to tokens + BEM (`.hero__title`, `.card--featured`, `.pricing__card`, `.faq__item`); rhythmic alternation of large/small blocks via flex-grow/flex-basis ratios (collapsing to 1 col on mobile); valid input uses Flag Green `#009B3A` border + check icon; pricing "Full details" modal (`role="dialog"`, `aria-modal="true"`, CSS transitions, focus trap, `Esc`/overlay close)

## SECTIONS
- header: sticky flex row (`align-items: center`), Bebas Neue wordmark, smooth-scroll nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`dark_mode`/`light_mode`), mobile hamburger (`menu`) opening flex-column dropdown at `--z-dropdown`, gold bottom border with repeating tribal pattern strip
- hero: full-viewport centered flex column; layered `repeating-linear-gradient` / `repeating-conic-gradient` tribal pattern over Deep Black -> Royal Blue -> Intense Red gradient; uppercase Bebas Neue H1, Roboto supporting sentence, primary + secondary CTAs; rhythmic focal badge or drum-inspired gold-bordered disc with `pulse 2s ease-in-out infinite`; CSS-only maracatu pennant/banner shapes; subtle animated scroll cue
- features: 3 cards in desktop flex row with rhythmic alternation (middle card larger and elevated with extra padding + gold glow), 1 col mobile; Material Symbol in gold-bordered circle, uppercase title, Roboto copy, golden border, hover lift + glow
- how_it_works: 3 steps in alternating large/small blocks; numbered gold circles (`01`/`02`/`03`) with staggered pulse delays (`0s`, `0.5s`, `1s` drum-beat rhythm); connecting divider via repeating gradient dash pattern; icon, uppercase title, description
- testimonials: quote cards in asymmetric flex layout alternating sizes; oversized gold `format_quote` icon; small uppercase name + role; CSS gradient circle initials avatars (no images); subtle CSS fabric/leather texture on card backgrounds
- pricing: 3 flex cards; middle tier featured with `3px solid #DAA520` border, `var(--glow-gold)`, slight scale/elevation, "Most Popular" badge (text + `star` icon); uppercase tier name, large Bebas Neue price, gold `check_circle` & muted `cancel` feature icons; featured `.btn--primary`, others `.btn--secondary`; "Full details" button opens tier modal
- faq: 5-6 item accordion; uppercase question button + `expand_more` rotating 180deg on open; CSS-animated panel; keyboard operable
- cta: Intense Red -> Royal Blue gradient band with tribal pattern overlay; ornamental `3px solid #DAA520` frame + glow; uppercase Bebas Neue headline; email `.input-group` + primary submit (loading -> success feedback) + `aria-live` confirmation
- footer: Deep Black `#0D0D0D` background in BOTH themes (dark surface paired with light text); gold top border with repeating tribal pattern strip; brand column, secondary link columns (Product, Company, Support), Material Symbol social icons (`aria-label`), copyright line

## DO / DONT
- do: keep cultural copy authentic and respectful to Pernambuco maracatu heritage; enforce light/dark contrast pairings; alternate large/small rhythmic blocks; build tribal patterns, fabric/leather textures, and banners with pure CSS gradients/`clip-path`
- dont: use `#FFFFFF` as light-mode page background; use inline `style="..."`, SVGs, external images, or emoji icons; rely on color alone for states; mix naming conventions outside BEM
