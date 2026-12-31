# THEME: Psychedelic Art (1965-1971)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1960s acid-poster psychedelia (Wes Wilson / Fillmore concert poster tradition); vibrating complementary hues, melting organic blob radii, kaleidoscopic swirl, warped hand-drawn poster typography
- brand: original English copy in 1960s psychedelic-poster voice (mind-expanding, far-out, turn on/tune in energy) while staying clear and professional

## TOKENS
- light: default; `--bg-primary`/`--color-vibrate-a: #ff5f9e`; `--bg-secondary: #ffe14d`; `--color-surface-strong: #ff8a3d`; `--border-default`/`--text-primary: #1a0b2e`; `--text-secondary: #4b2c63`; `--primary`/`--color-vibrate-b: #00c2a8`; `--secondary`/`--color-accent: #6a1fd0`; plus `--text-success`, `--text-error`, `--border-error`, `--border-success`; light text on dark surfaces uses `#fff4e0` (never `#ffffff`)
- dark: `.dark` & `@media (prefers-color-scheme: dark)`; deepen swirl bg toward `#1a0b2e`/`#4b2c63` bases; brighten `--color-vibrate-a/b` and `--color-primary`/`--color-accent` to vibrate against dark; flip text tokens to `#fff4e0` family while keeping vibrating complementary aesthetic
- shape: melting asymmetric radii `--radius-sm: 12px`, `--radius-md: 40% 60% 55% 45% / 50% 40% 60% 50%`, `--radius-lg: 60% 40% 30% 70% / 60% 30% 70% 40%`, `--radius-pill: 999px`; vibrating outline-ring shadows `--shadow-sm`/`--shadow-md`/`--shadow-lg`; `--spacing-gap`; `--z-dropdown: 10`, `--z-modal: 100`, `--z-toast: 200`
- motion: `--transition-fast: 0.15s`; `--transition-normal: 0.3s`; `--ease-standard: cubic-bezier(0.65, 0, 0.35, 1)`; `prefers-reduced-motion` disables swirl animations, transforms, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` `Baloo 2` (`--font-display`, stand-in for warped hand-drawn Cooper Black) & `Inter` or `Poppins` (`--font-base`)
- scale: large warped display headline; fluid sizing across breakpoints (~480px, ~768px, ~1024px)
- icons: Google Material Symbols only; inline SVGs & local icon files forbidden

## COMPONENT OVERRIDES
- btn: pill radius (`--radius-pill`), vibrating outline-ring shadow; hover `transform: scale(1.05) rotate(-2deg)` + shadow shift; `:focus-visible` 3px `--color-accent` outline with `outline-offset: 4px`; `.btn--primary`, `.btn`, `.btn--danger`
- card: `--color-surface-strong` bg, melting asymmetric `--radius-md`, vibrating ring shadow, dark text (`#1a0b2e` in light); solid surface bgs behind text where color vibration harms readability
- other: custom CSS + BEM (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`, `.hero__title`, `.features__grid`, `.pricing__card--featured`); `.input` focus ring via `--shadow-md`; `localStorage` theme persistence

## SECTIONS
- header: `.nav` with visible theme toggle (`aria-pressed`, `aria-label`)
- hero: kaleidoscopic `--swirl-bg` (`background-attachment: fixed`), large warped `Baloo 2` headline with CSS-only melting effect (complementary vibrating `text-shadow` or slow `rotate`/`skew` keyframe on decorative elements), `.btn--primary` + `.btn`
- features: 3 `.card`s in responsive flex row
- how_it_works: 3 numbered steps in flex row (column on mobile), Material Symbol icon, `.badge` step number, title, description, connected by swirling/dotted CSS line on desktop
- testimonials: 3 cards with quote, name, Material Symbol avatar placeholder
- pricing: 3 tier cards; middle tier featured (larger, `--color-accent` badge, stronger shadow)
- faq: `<details>`/`<summary>` or ARIA accordion with rotating Material Symbol chevron; optional "Contact us" `.modal`
- cta: full-width intense vibrating complementary bg, primary CTA + `.input` email newsletter signup (or triggers confirmation modal)
- footer: About, Contact, Privacy, Terms, Social links in flex row (column on mobile), contrast-checked muted text

## DO / DONT
- do: place solid surface backgrounds behind text whenever vibrating pairs would hurt readability; validate contrast in both light & dark modes
- dont: use `#ffffff` (use `#fff4e0` for light text); use inline SVGs or local icon files; mix BEM with other conventions
