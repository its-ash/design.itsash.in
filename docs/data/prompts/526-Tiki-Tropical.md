# THEME: Tiki / Tropical
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1930s-1960s Polynesian-pop revival; exotica lounge, escapist, kitschy, warm
- brand: English copy in tiki bar / exotica lounge voice (escapist, kitschy, warm); real copy for every section, zero lorem ipsum

## TOKENS
- light: `--color-bg:#f2d9a8` (`--bg-primary`); `--color-surface:#f8e6c4` (`--bg-secondary`); `--color-surface-strong:#eccb92`; `--color-border:#a9631f` (`--border-default`); `--color-text:#2e1a0f` (`--text-primary`); `--color-text-muted:#6b4526` (`--text-secondary`); `--color-primary:#e0631f`; `--color-accent:#1f7a6c` (`--text-success`, `--border-success`); `--color-hibiscus:#d92b52` (`--text-error`, `--border-error`); near-white replacement: `#fff3df` warm cream (never `#ffffff`); `--bamboo-stripe:repeating-linear-gradient(90deg, #a9631f 0 6px, #7a4515 6px 8px, #c17a30 8px 14px)`; `--sunset-fade:linear-gradient(180deg, #e0631f 0%, #d92b52 60%, #7a1f4a 100%)`
- dark: `@media (prefers-color-scheme: dark)` and `.dark`: warm dark-lounge palette (deep wood/charcoal bgs, cream text, sunset-orange & teal accents) preserving `--bamboo-stripe` and `--sunset-fade`; verify contrast in both modes
- shape: `--radius-sm:6px; --radius-md:12px; --radius-lg:20px; --radius-pill:999px`; `--shadow-sm:0 2px 6px rgba(46,26,15,0.18); --shadow-md:0 6px 18px rgba(46,26,15,0.24); --shadow-lg:0 14px 36px rgba(46,26,15,0.30)`; `--space-1:4px; --space-2:8px; --space-3:12px; --space-4:16px; --space-6:24px; --space-8:32px; --space-12:48px; --space-16:64px; --space-24:96px`; `--z-dropdown:1000; --z-modal:2000; --z-toast:3000`; custom CSS with BEM-flavored classes (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`)
- motion: `--ease-standard:cubic-bezier(0.2,0,0,1)`; `--transition-fast:150ms var(--ease-standard)`; `--transition-normal:250ms var(--ease-standard)`; wrap motion in `@media (prefers-reduced-motion: reduce)` disabling transforms & transitions

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Bungee','Baloo 2',cursive`; `--font-sans:'Poppins','Futura',system-ui,sans-serif`; `--font-mono:ui-monospace,monospace`; Google Fonts `<link>` for Poppins & Bungee
- scale: `--text-xs:0.75rem; --text-sm:0.875rem; --text-base:1rem; --text-lg:1.125rem; --text-xl:1.375rem; --text-2xl:1.75rem; --text-3xl:2.25rem; --text-4xl:3rem; --text-5xl:4rem`
- icons: Google Material Symbols (e.g. `local_bar`, `deck`, `wb_sunny`, `local_florist`, `help`)

## COMPONENT OVERRIDES
- btn: pill radius (`--radius-pill`), `--bamboo-stripe` top trim via `border-image` on `.btn--primary`; hover `translateY(-1px) rotate(-0.5deg)` + `--shadow-md`; `:focus-visible` teal `--color-accent` ring with offset; `.btn-danger` uses hibiscus `#d92b52`
- card: `--color-surface` bg, `--shadow-md`, `--bamboo-stripe` top border (`border-image`); hover `translateY(-2px)` + shadow elevation shift; CSS shimmer skeleton
- other: `.nav` carries `--bamboo-stripe` top border; `.input` focus `box-shadow:0 0 0 3px rgba(224,99,31,0.3)`, valid teal + check, invalid hibiscus + error icon/text; FAQ `<details>`/`<summary>` or ARIA button+region with rotating chevron; optional pricing details modal

## SECTIONS
- header: `.nav` with `--bamboo-stripe` top trim + visible Material Symbols theme toggle (`aria-pressed`, `aria-label`, `localStorage` + `prefers-color-scheme`)
- hero: `--sunset-fade` surface, `--font-display` headline, primary CTA
- features: 3 cards with Material Symbols icons and bamboo top trim
- how_it_works: 3 numbered steps
- testimonials: 3 quotes in bamboo-trimmed cards
- pricing: 3 tiers; middle tier visually elevated/highlighted with `.badge`
- faq: accessible animated accordion
- cta: full-width `--sunset-fade` band with newsletter input
- footer: secondary links, flex row collapsing to column on mobile

## DO / DONT
- do: run `--bamboo-stripe` via `border-image` along the top of every raised surface (`.nav`, `.card`, `.btn--primary`); use `#fff3df` warm cream instead of `#ffffff`; validate contrast in both light and dark modes
- dont: never use `#ffffff`; never use raw inline SVGs or local icon files
