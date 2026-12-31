# THEME: Neoclassicism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1760s-1830s Greco-Roman revival; strict symmetric composition, centered layouts, column/pediment structural framing (never floating decoration); cream/marble-white, muted gold, deep ink; refs: Pantheon Paris, Jacques-Louis David, Wedgwood Jasperware relief medallions
- brand: English copy; stately, restrained, carved-stone gravitas; coherent fictional brand; no lorem ipsum

## TOKENS
- light: `--color-bg:#f2ede0` (`--bg-primary`); `--color-surface:#faf7ef` (`--bg-secondary`); `--color-surface-2:#e3dbc7`; `--color-text:#1f2733` (`--text-primary`); `--color-text-muted:#5a5850` (`--text-secondary`); `--color-primary:#8a6d3b` (`--primary`); `--color-accent:#2f3b52` (`--secondary`); `--color-marble-vein:#c9c0a8` (`--border-default`); `--color-ink:#14181f`; `--text-success`/`--border-success`: muted laurel green (`#4a6741` light); `--text-error`/`--border-error`: deep oxblood red (`#8c3a2e` light); `--pediment-cap:linear-gradient(180deg, var(--color-surface-2) 0 3px, transparent 3px)`; `--fluted-divider:repeating-linear-gradient(90deg, var(--color-marble-vein) 0 1px, transparent 1px 10px)`; never `#ffffff` (use `#fefefe` if near-white needed)
- dark: authored "Ink & Marble" palette (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, `localStorage` key `theme`): `--color-bg:#14181f`; `--color-surface:#1f2733`; `--color-surface-2:#2a3444`; `--color-text:#f2ede0`; `--color-text-muted:#b5ae9d`; `--color-primary:#c9a86a`; `--color-accent:#93a7c7`; `--color-marble-vein:#3d4657`; `--color-ink:#e9e2cf`; tune success/error for dark AA; deepen shadows for dark grounds
- shape: `--radius-sm:0px`; `--radius-md:2px`; `--radius-lg:4px`; `--radius-pill:999px`; `--shadow-plinth:0 1px 0 #ffffff inset, 0 10px 22px rgba(31,39,51,0.14)` (`--shadow-md`); `--shadow-relief:0 1px 2px rgba(31,39,51,0.22)` (`--shadow-sm`); `--blur-none:0px`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px` (`--spacing-gap`), `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px` (section rhythm); `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables transforms, shimmer, chevron rotation, smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Cinzel` (`--font-display:'Cinzel', 'Trajan Pro', serif`, stands in for Trajan Pro) + `EB Garamond` (`--font-sans:'EB Garamond', 'Trajan Pro', 'Cinzel', 'Georgia', serif`); `--font-mono:ui-monospace, monospace`
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; headings/buttons uppercase Cinzel w/ `>=0.06em` letter-spacing; fluid `clamp()` display
- icons: Google Material Symbols (Outlined), used with restraint (feature medallions, validation, `expand_more` FAQ chevron, `dark_mode`/`light_mode`, close, `check`)

## COMPONENT OVERRIDES
- btn: extend `.btn`, `.btn--primary` (accent ground, surface text), `.btn--secondary` (surface ground, ink border), `.btn--danger` (oxblood `--text-error` ground, distinct in both themes); uppercase letterspaced; hover inset gold ring + relief shadow; `:focus-visible` `--color-accent` ring w/ 3px offset; active `scale(0.97)` no shadow; `.btn--loading` CSS border spinner (`currentColor`) or rotating Material icon; `.btn--success`/`.btn--error`
- card: extend `.card` (surface ground, `--pediment-cap`, marble-vein border, `--shadow-plinth`, centered text); equal-height card rows permitted `align-items:stretch`; hover `translateY(-2px)` + shadow shift; `:focus-within` `--color-accent` border; `.card--skeleton` shimmer; `.card--empty` Material icon + guidance
- other: `.nav`, `.input` (accent underline + soft `box-shadow` focus ring; valid `--border-success` underline + `check_circle`; invalid `--border-error` underline + error icon + red text), `.badge`; FAQ `<details>`/`<summary>` or button+region w/ small-caps uppercase question & `expand_more` 180deg rotation; optional dialog (`role="dialog"`, `aria-modal="true"`, `--z-modal`)

## SECTIONS
- header: sticky `.nav` (gold bottom border + marble-vein `::after`); Cinzel wordmark, centered section anchor links, theme toggle, mobile dropdown panel at `--z-dropdown`
- hero: centered flex column `~85vh` min-height; CSS-drawn pediment/entablature rule (borders/gradients only), subtle CSS marble-vein bg texture, eyebrow `.badge`, `clamp()` Cinzel `h1`, restrained EB Garamond lede, `.btn--primary` + `.btn--secondary`, `--fluted-divider` underneath
- features: 3 symmetric `.card`s in flex row (stack mobile); circular Jasperware-style relief medallion w/ Material Symbol, `h3`, body text
- how_it_works: 3 steps marked w/ Roman numerals `I` / `II` / `III` in medallions, connected by fluted divider line desktop, symmetric stack mobile
- testimonials: 3 symmetric quotes; oversized Cinzel quotation mark, centered quote, initials medallion (no photos), name, role
- pricing: 3 tiers; middle `.card--featured` elevated (`--color-surface-2` or accent border, "Recommended" `.badge`, stronger shadow, distinct in both themes), `check` icon feature lists, CTAs
- faq: 5-6 real Q&As in theme voice
- cta: pediment-framed centered panel w/ headline, supporting line, newsletter form (loading -> button success + inline `aria-live` confirmation)
- footer: `--fluted-divider` top rule, centered secondary link groups (Explore, Company, Legal; `href="#"` only for unspecified targets), small print underneath

## DO / DONT
- do: clean custom CSS extending `.nav`, `.btn`, `.card`, `.input`, `.badge`; BEM exclusively; validate every light & dark AA contrast pairing
- dont: floating non-structural ornament; emoji-as-icons, raw inline SVGs, local icon files, or photos; mixing Tailwind utility classes w/ BEM; `#ffffff` surface
