# THEME: Sakura / Japanese Floral
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Sakura / Japanese Floral infographic landing page; cherry blossoms, falling petals, seasonal Japanese aesthetics; organic flowing layout (asymmetric spacing, offset margins, decorative flourishes); elegant, feminine, refined, watercolor-like, spring mood
- brand: Invent a fitting sakura/hanami-themed brand name and write all copy in English (translate any non-English guidance into English); no local image files

## TOKENS
- light: default "Blush" mode; `--primary: #E91E63` (Rose); `--secondary: #5B3A70` (Deep Purple); `--bg-primary: #FFF8F3` (Soft Blush, never pure white; `#fefefe` only where near-white unavoidable); `--bg-secondary: #FDECF2` (watercolor wash elevated surfaces); `--text-primary: #5B3A70`; `--text-secondary: #8A6B9E` (muted plum); `--text-success: #3E7C5B` (muted spring green); `--text-error: #E83D58` (Coral); `--border-default: rgba(91, 58, 112, 0.18)`; `--border-error: #E83D58`; `--border-success: #3E7C5B`; decorative `--accent-pink: #F06292`, `--accent-magenta: #EC407A`, `--accent-coral: #E83D58`, `--petal-light: #FFB3D9`, `--petal-peach: #FCCACB`
- dark: mandatory "Moonlit Sakura" despite source "partial" (`@media (prefers-color-scheme: dark)` + `.dark`); `--bg-primary: #241A2E`; `--bg-secondary: #2E2238` (deep plum night); `--text-primary: #FFF8F3`; `--text-secondary: #D9C3E0`; petals in `--petal-light`/`--accent-pink` clearly visible against dark ground; header toggle (`aria-pressed`, `aria-label`) + `localStorage`
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px` (soft, petal-like); `--shadow-sm`, `--shadow-md` diffuse watercolor-soft shadows e.g. `0 8px 24px rgba(91, 58, 112, 0.10)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`, `--z-petals` (`pointer-events: none`, never blocks UI); Tailwind CSS or `@layer`/`@apply` custom CSS + BEM
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; CSS animations (JS only toggles classes): `petal-fall` (`translateY` + `rotate` + slight horizontal drift, 12-18 petals max, `aria-hidden`, `pointer-events: none`, randomized via CSS `animation-delay`/`duration`), watercolor fade-in (IntersectionObserver `.is-visible` opacity/blur/translate + `mix-blend-mode: multiply` watercolor wash behind hero/CTA), branch sway (`rotate` +/-2-3deg slow), spring bloom reveals (scale/opacity bloom keyframes on load + hover); `prefers-reduced-motion` disables petal-fall, sway, bloom

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`/`@import`: elegant serif for headings e.g. `Cormorant Garamond` or `Playfair Display` (heading / `--font-base` tokens), clean humanist sans for body e.g. `Noto Sans` or `Karla`, optional `Noto Serif JP` for decorative Japanese glyph accents (e.g. `桜`)
- scale: serif headings, generous whitespace, fluid responsive sizing
- icons: Google Material Symbols for all functional UI icons (no inline SVGs/local files for icons); EXCEPTION: decorative botanical illustrations (cherry blossom flowers, petals, branches, watercolor washes) permitted as inline SVGs with `aria-hidden="true"` and `focusable="false"`

## COMPONENT OVERRIDES
- btn: `.btn-primary` (Rose fill `#E91E63`), `.btn-secondary` (Deep Purple `#5B3A70` outline), `.btn-danger` (Coral `#E83D58`, distinct in both themes); hover brightness/shadow shift with delicate `--transition-normal`
- card: `--bg-secondary`, `--border-default`, `--shadow-sm`, `--radius-md`/`--radius-lg`; hover `translateY(-2px)` + elevation shift; feature card hover triggers CSS-only "spring bloom reveal" (decorative sakura flower scales open)
- other: input focus = rose outline ring; FAQ triggers rotate Material `expand_more`; optional "Choose plan" confirmation modal

## SECTIONS
- header: sticky; serif brand wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), dark-mode toggle, primary CTA; keyboard-accessible mobile hamburger (Material Symbol) at `--z-dropdown`
- hero: `--bg-primary` with `mix-blend-mode: multiply` watercolor wash overlay, swaying decorative sakura branch SVG, ambient falling-petal layer (12-18 petals), serif headline + subcopy, `.btn-primary` + `.btn-secondary`, spring-bloom entrance animation, centered flex (`align-items: center`)
- features: 3 infographic-style cards; Material Symbol in petal-shaped/rounded badge, serif title, short copy; staggered watercolor fade-in on scroll; hover bloom + lift
- how_it_works: 3 numbered steps (`01`/`02`/`03`) connected by flowing decorative branch/vine line (SVG or CSS), icon + title + description; vertical adaptation on mobile
- testimonials: 3 equal-height flex quote cards (`stretch` allowed) on `--bg-secondary`; decorative quote Material Symbol, quote, monogram avatar circles (petal-palette fills with `--text-primary` initials, no external images), name + role
- pricing: 3 tiers; middle tier featured (`.card--featured`: elevated, scaled, "Most Popular" petal badge, stronger shadow); name, price, Material check feature list, CTA (`.btn-primary` featured, `.btn-secondary` others); hover lift; `--border-default` separation
- faq: 5-6 accordion items, serif questions, generous whitespace, CSS transitions + rotating `expand_more`
- cta: full-width watercolor-wash band, serif headline, short copy, newsletter `.input-group` + `.btn-primary` submit (loading/success/error + `aria-live`)
- footer: brand block with small sakura SVG mark, 4 secondary link columns (Product, Company, Support, Legal), Material Symbol social icons with `aria-label`, copyright, subtle top border

## DO / DONT
- do: restrict inline SVGs strictly to decorative botanical illustrations (`aria-hidden="true"`, `focusable="false"`); cap falling petals at 12-18 on `--z-petals` with `pointer-events: none`; write all copy in English
- dont: never use `#ffffff` page background; never use inline SVGs for functional icons; never block interactive UI with petals; no non-English copy or lorem ipsum
