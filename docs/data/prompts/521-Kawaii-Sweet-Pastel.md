# THEME: Kawaii / Sweet Pastel
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Japanese Kawaii culture; cute, playful, whimsical, rainbow gradients, fluffy clouds, sparkle embellishments, mascots, soft airbrushed, decorative, rounded everything (`20px+`), glossy highlights, high-key brightness
- brand: Invent ONE coherent kawaii product concept (e.g. cute habit-tracking or journaling app); real, thematic, playful English/ASCII copy; no lorem ipsum

## TOKENS
- light: default presentation (`Sweet Pastel`); `--primary: #FF9AA2` (Salmon), `--secondary: #9D84B6` (Lilac), `--bg-primary: #FFF6FA` (pink-tinted base; `#fefefe` only where near-white needed, never pure white), `--bg-secondary: #FFD1DC` (Soft Pink), `--text-primary: #5B4B6B` (dark plum), `--text-secondary: #8E7C9F`, `--text-success: #2F9E77` (deep mint), `--text-error: #D6455D` (deep rose), `--border-default: #F3D9E3`, `--border-error: #D6455D`, `--border-success: #2F9E77`; pastel section accents `--pastel-lavender: #E0BBE4`, `--pastel-blue: #C3E5F9`, `--pastel-lemon: #FFFACD`, `--pastel-mint: #B5EAD7`; `--gradient-rainbow: linear-gradient(90deg, #FF9AA2, #FFD1DC, #FFFACD, #B5EAD7, #C3E5F9, #E0BBE4)` (`background-size: 200%` + animated `background-position`)
- dark: `Kawaii Night` (`.dark` + `@media (prefers-color-scheme: dark)`); full switchable token set (despite partial spec); `--bg-primary: #2B2340` (deep plum), `--bg-secondary: #372E4F`, `--text-primary: #F7EFF9`, `--text-secondary: #C9BCDA`, `--primary: #FFAAB2`, `--secondary: #B79CD6`, adjusted borders/success/error, muted translucent pastel section tints; `localStorage` key `kawaii-theme`; body text >= 4.5:1 contrast in both modes
- shape: `--radius-sm: 12px`, `--radius-md: 20px`, `--radius-lg: 32px`, `--radius-pill: 999px`; pastel shadows `--shadow-sm: 0 4px 12px rgba(255,154,162,0.25)`, `--shadow-md: 0 8px 24px rgba(157,132,182,0.30)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`
- motion: `--transition-fast: 150ms`, `--transition-normal: 300ms`, `--ease-standard: ease`, `--ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1)`; reusable keyframes for twinkle sparkles (`clip-path` polygon or Material Symbols `::before`/`::after`), staggered bounce-in (hero + IntersectionObserver scroll-reveal), hover wobble (+/-2 deg, ~400ms, `--ease-bounce`), floating bob clouds/mascot, animated rainbow `background-position`; disable all animations (including JS scroll-reveal) under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Baloo 2` (`--font-display`, headings) + `Quicksand` (`--font-base`, body); rounded playful letterforms mandatory
- scale: H1 with one gradient-text accent word; generous spacing; pill badges
- icons: Google Material Symbols Rounded variant exclusively (`auto_awesome`, `cloud`, `filter_drama`, `cruelty_free`, `star`, `check_circle`, `error`, `celebration`, `expand_more`, `light_mode`, `dark_mode`, social icons); pure-CSS shapes (`::before`/`::after`, `clip-path`, `border-radius` blobs) allowed for clouds/sparkles; inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger` (distinct in both themes even if unused); pill radius, pastel gradient fill, `::before` white sheen glossy highlight; hover brightness + shadow growth + +/-2 deg wobble (~400ms `--ease-bounce`); focus ring via `--secondary`
- card: `--bg-secondary`, `--radius-lg` (`32px`), `--border-default`, `--shadow-sm`; hover `translateY(-2px)` + gentle wobble + `--shadow-md`
- other: newsletter input displays `check_circle` on valid, `error` on invalid, `celebration` Material Symbol on valid submit success via `aria-live="polite"`; no modal in this build

## SECTIONS
- header: sticky pastel translucent bg + backdrop blur; Material Symbol + wordmark logo, anchor links, theme toggle (`light_mode`/`dark_mode`); collapses to wrapped column on mobile
- hero: sparkle pill badge, `H1` with one gradient-text accent word, subheadline, primary CTA (scrolls to Pricing) + secondary ghost link, mascot composition (pure-CSS stacked blob clouds or `cloud`/`filter_drama` bobbing + large Material Symbol mascot e.g. `cruelty_free` inside glossy pastel circle), floating twinkle sparkles, staggered bounce-in entrance
- features: 3 cards (`.card--feature`), each with Material Symbol in pastel rounded square, title, 2-line description; alternating pastel accent colors per card
- how_it_works: 3 steps with numbered badges (`1`/`2`/`3`) in pastel circles, step icon, title, copy; horizontal row with dotted CSS connector line on desktop, vertical column on mobile
- testimonials: 3 quote cards with 5-star Material `star` rating (`aria-label="Rated 5 out of 5 stars"`), CSS initials avatar circle, name, role
- pricing: 3 tiers (Free / mid / premium); middle tier elevated (thicker border or scale) with animated `--gradient-rainbow` `Most Popular` badge (`.pricing__badge`); feature list with `check_circle` icons; primary CTA on popular tier, secondary/ghost on others; NO monthly/yearly toggle
- faq: 5-6 items (`<details>`/`<summary>` preferred or ARIA accordion) with rotating `expand_more` icon, CSS answer reveal, answers in `--text-secondary`
- cta: full-width panel with animated `--gradient-rainbow`, sparkle decorations, headline + subcopy, newsletter email form
- footer: logo recap, 3-4 link columns (Product / Company / Support / Social with Material Symbols), copyright; links wobble/underline on hover

## DO / DONT
- do: use BEM throughout (`.hero__title`, `.card--feature`, `.btn--primary`, `.pricing__badge`); keep light mode default with complete switchable `Kawaii Night` dark mode persisted via `kawaii-theme`; use pure-CSS shapes and Material Symbols Rounded for mascots/clouds/sparkles
- dont: add unrequested modals or a monthly/yearly pricing toggle; use inline SVGs or local icon files; use pure white `#ffffff` background
