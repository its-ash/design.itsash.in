# THEME: Coastal Commerce
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Coastal Retail; clean, premium, airy seaside e-commerce; navy, driftwood beige, pale ocean blues; thin slate dividers, horizontal product cards, beach-evoking photography
- brand: Coastal Commerce; real English coastal-retail copy across all sections (headlines, features, quotes, tier names, FAQs, footer links; zero lorem ipsum)

## TOKENS
- light: `:root` default; `--primary: #263C59` (Deep Current); `--secondary: #AFC3D4` (Ocean Pearl); `--bg-primary: #E6DED4` (Driftwood Pale, never pure white; `#fefefe` only where near-white required); `--bg-secondary: #C8D9E6` (Seafoam Cloud); `--text-primary: #1B2735`; `--text-secondary: #6D89A6` (Coastal Slate); `--border-default: rgba(109,137,166,0.35)`; `--text-success`, `--text-error`, `--border-error`, `--border-success`; pair light bgs with `#1B2735`
- dark: `@media (prefers-color-scheme: dark)` AND `.dark` on `<html>`; `--bg-primary: #1B2735`; `--bg-secondary: #263C59`; `--text-primary: #E6DED4`; `--text-secondary: #AFC3D4`; border `rgba(109,137,166,0.35)`; pair dark bgs with `#E6DED4`/`#C8D9E6`
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 16px`; `--shadow-sm`; `--shadow-md: 0 14px 36px rgba(27,39,53,0.22)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; 1px Coastal Slate `rgba(109,137,166,0.35)` dividers between sections and list items
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; wrap motion in `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts: `--font-base`: Inter (body); `--font-heading`: Playfair Display or Poppins (headings)
- scale: fluid sizing via CSS variables
- icons: Google Material Symbols only; zero inline SVGs, local icon files, or emoji

## COMPONENT OVERRIDES
- btn: solid Deep Current `#263C59` with light text, hover brightness shift + shadow, `--primary` focus-visible ring, `.btn-danger` for destructive/decline actions; badges/tags use Driftwood Pale `#E6DED4` bg with dark text
- card: `border-radius: 12px`, `box-shadow: 0 14px 36px rgba(27,39,53,0.22)`, `border: 1px solid rgba(109,137,166,0.35)`, hover `translateY(-2px)` + shadow; product/testimonial cards horizontal (image left, content right) on desktop, stacked mobile
- other: Tailwind CDN with `@layer`/CSS-var bridge OR clean custom CSS using `.btn`, `.card`, `.section`, `.badge`, `.input-group`; `https://picsum.photos` coastal seeds (`beach`, `ocean`, `driftwood`) with CSS duotone/tint overlay

## SECTIONS
- header: sticky nav with theme toggle (`aria-pressed`, `aria-label="Toggle dark mode"`, `localStorage` + `prefers-color-scheme`)
- hero: signature gradient `linear-gradient(135deg, #E6DED4 0%, #C8D9E6 40%, #AFC3D4 100%)` (dark: `linear-gradient(135deg, #1B2735 0%, #263C59 40%, #6D89A6 100%)` + light text)
- features: 3 cards separated/framed with 1px Coastal Slate dividers
- how_it_works: 3 steps, 1-column collapse on mobile
- testimonials: horizontal cards (image left, content right on desktop; stacked mobile) with duotone coastal imagery
- pricing: 3 tiers; middle tier highlighted with Driftwood Pale "Most Popular" badge and signature gradient border or elevated shadow
- faq: `<details>`/`<summary>` or ARIA button accordion with `grid-template-rows` or max-height transition + rotating Material Symbol chevron
- cta: signature 135deg gradient background + newsletter `.input-group` (label, input, `aria-live` error container)
- footer: secondary links + 1px Coastal Slate dividers

## DO / DONT
- do: enforce light-bg/dark-text and dark-bg/light-text pairings in both themes; tint `picsum.photos` coastal imagery via CSS duotone overlay; wrap motion in `prefers-reduced-motion: no-preference`
- dont: use `#ffffff` as light base background; mix BEM and utility naming conventions; use inline SVGs or emoji icons
