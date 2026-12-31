# THEME: Astryx Y2K
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Pop Y2K; 2026 Meta modernized retro-2000s revival (tasteful chrome/iridescent accents, no literal early-2000s skeuomorphism); periwinkle-purple UI, holographic iridescent accents, purple-to-pink gradients, playful Gen-Z app feel
- brand: `Astryx`; fictional playful Gen-Z app; English copy, playful Gen-Z Y2K-flavored tone that stays clear and professional

## TOKENS
- light: `:root` default (`color-scheme: light`); `--primary: #7B61FF` (Periwinkle); `--secondary: #9081FF` (Purple); `--pink: #F351C0` (Hot Pink brand extra; restrict to white-text fills, large display accents, or darkened variant); `--bg-primary: #F8F5FF`; `--bg-secondary: #FEFEFE` (never `#ffffff`); `--text-primary: #2D1B69`; `--text-secondary: #66519C`; `--text-success: #148F5B`; `--text-error: #D63A6C`; `--border-default: #E4DCFF`; palette-tuned `--border-success`, `--border-error`; `--grad-holo: linear-gradient(120deg, #7B61FF, #F351C0, #9081FF)` (subtle cyan/mint glints allowed); purple-tinted `--shadow-sm` / `--shadow-md` (e.g. `rgba(123, 97, 255, 0.15)`)
- dark: `.dark` class on `<html>` + `@media (prefers-color-scheme: dark)` fallback (`color-scheme: dark`; `localStorage` key `astryx-theme`; inline `<head>` boot snippet permitted & required to prevent flash); `--bg-primary: #150F30`; `--bg-secondary: #201845`; `--text-primary: #F4F1FF`; `--text-secondary: #B7A9E8`; `--border-default: #3A2D73`; lighten `--primary`/`--pink` for contrast
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--radius-pill: 999px`; `--spacing-gap: 1.5rem`; max-width container ~1120px; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`
- motion: `--transition-fast: 175ms`; `--transition-normal: 410ms`; `--ease-standard: cubic-bezier(0.24, 1, 0.4, 1)`; `all 410ms cubic-bezier(0.24, 1, 0.4, 1)` allowed only on small components, never large surfaces

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--display-font: 'Poppins', sans-serif` (400-800) for headings, wordmark, nav, buttons, labels, prices; `--font-base: 'Crimson Text', serif` (400, 600, italic) for body copy, descriptions, testimonial quotes
- scale: fluid `clamp()` sizing; gradient/clip-text on display headings only if contrast >= 4.5:1 in both themes, else solid `--text-primary` with gradient accent underline
- icons: Google Material Symbols Rounded (`light_mode`/`dark_mode`, `expand_more`, `check`, `progress`, plus feature/step/social glyphs)

## COMPONENT OVERRIDES
- btn: Poppins, pill radius (`--radius-pill`); primary = periwinkle or purple->pink gradient with optional subtle holo sheen sweep on hover; secondary = outlined/ghost periwinkle; `.btn-danger` defined and distinct in both themes
- card: `--bg-secondary`, `--border-default`, `--radius-md`/`--radius-lg`, `--shadow-sm`; `translateY(-2px)` on interactive cards (pricing, testimonials); featured pricing card has "Most Popular" badge + animated `--grad-holo` border (loop disabled under `prefers-reduced-motion`); static page, no skeleton or empty states
- other: `.input-group` async email submit loading 410-900ms -> success message in `aria-live="polite"`; FAQ custom `<button>` + `role="region"` accordion (`grid-template-rows` or `max-height`, `expand_more` 180deg rotation); no modals in scope

## SECTIONS
- header: Poppins wordmark "Astryx"; links to Features, How It Works, Pricing, FAQ; Material Symbol theme toggle; primary CTA; mobile menu dropdown (`--z-dropdown`, `aria-expanded`, Esc/link close, focus return)
- hero: Eyebrow badge, bold Poppins `h1`, Crimson Text subcopy, dual CTAs (primary + secondary), decorative blurred CSS holo orbs (`aria-hidden`, `pointer-events: none`), optional social-proof microcopy
- features: 3 cards with Material Symbol icon, title, description
- how_it_works: 3 numbered steps (`01`/`02`/`03`) in connected flex layout, icon, title, text
- testimonials: 3 quote cards with italic Crimson Text quote, CSS initials circle avatar (no external images), name + role, hover lift
- pricing: 3 tiers; middle tier featured with "Most Popular" badge, holo gradient border, strongest CTA; each has name, Poppins price, `check` icon checklist, CTA
- faq: 4-6 accessible button+region accordion items
- cta: Headline, subcopy, `.input-group` email capture with loading -> `aria-live` confirmation
- footer: Brand blurb, 3 link columns (Product, Company, Support), Material Symbol social icons, current-year copyright, subtle holo divider

## DO / DONT
- do: Include the single permitted inline `<head>` theme-boot snippet reading `localStorage` (`astryx-theme`)/`prefers-color-scheme`; Flexbox layouts (`align-items: center` default, `flex-start` for feature checklists)
- dont: Do NOT add unrequested modals; do NOT fabricate fake skeleton/empty states; do NOT use `#ffffff` or `#F351C0` as body text on light backgrounds; do NOT apply `all 410ms` transitions to large surfaces
