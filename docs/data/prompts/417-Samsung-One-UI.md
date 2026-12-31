# THEME: Samsung One UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: flat, calm, spacious Android skin (2018-present); oversized rounded content zones, bottom-weighted one-handed reachability, soft neutral surfaces, generous whitespace, pill buttons, calm blue highlights used sparingly
- brand: coherent fictional calm Android productivity app in English; realistic specific marketing copy; no lorem ipsum, no external image assets (pure CSS mockups and initials avatars)

## TOKENS
- light: `--color-bg:#f5f6f8` (`--bg-primary`); `--color-surface:#ffffff` (`--bg-secondary`); `--color-surface-strong:#eef1f6`; `--color-border:#e1e5ec` (`--border-default`); `--color-text:#1c1c1e` (`--text-primary`); `--color-text-muted:#6b7079` (`--text-secondary`); `--color-primary:#1259e3` (`--primary`); `--color-accent:#0091ff` (`--secondary`); `--color-on-primary:#fefefe` (never hardcode `#ffffff` for on-color text); `--text-success:#1e8e3e`; `--text-error:#d93025`; `--border-success:#1e8e3e`; `--border-error:#d93025`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` fallback (`localStorage` key e.g. `oneui-theme`, applied before first paint); `--color-bg:#0c0d10`; `--color-surface:#17181c`; `--color-surface-strong:#22242a`; `--color-border:#2b2e35`; `--color-text:#f4f5f7`; `--color-text-muted:#a8adb8`; `--color-primary:#7aa5ff`; `--color-accent:#4cc2ff`; `--color-on-primary:#0c0d10`; `--text-success:#5bb974`; `--text-error:#ff8a80`; `--border-success:#5bb974`; `--border-error:#ff8a80`; lean on surface elevation + borders rather than dark shadows
- shape: `--radius-sm:14px`; `--radius-md:20px`; `--radius-lg:28px`; `--radius-pill:999px`; `--reach-zone-radius:32px`; `--bottom-safe-pad:28px`; `--shadow-sm:0 1px 3px rgba(28,28,30,0.06)`; `--shadow-md:0 6px 18px rgba(28,28,30,0.08)`; `--shadow-lg:0 16px 36px rgba(28,28,30,0.1)`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px` (`--spacing-gap`), `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--ease-standard:cubic-bezier(0.25, 0.1, 0.25, 1)`; `--transition-fast:150ms`; `--transition-normal:250ms`; `prefers-reduced-motion` disables transforms and shimmer

## TYPOGRAPHY & ICONS
- fonts: `--font-sans` and `--font-display: 'SamsungOne', 'Inter', -apple-system, system-ui, sans-serif`; load `Inter` via Google Fonts `<link>` (retain `'SamsungOne'` first for native Samsung devices)
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; fluid `clamp()` sizing; breakpoints around 640/768/1024px
- icons: Google Material Symbols only (`light_mode`, `dark_mode`, `star`, `check`, `expand_more`); no inline SVGs, local files, or emoji icons

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`; `--radius-pill`, weight 600; hover `translateY(-1px)` + `--shadow-md`; focus `2px` `--color-primary` outline, `2px` offset; active `scale(.98)`; loading CSS-only border/conic-gradient spinner without dimension shift; light primary `#fefefe` text, dark primary `#0c0d10` text via `--color-on-primary`; distinct `.btn-danger` if added
- card: `--color-surface` bg, `--reach-zone-radius`, `--shadow-md`, `--space-6` padding
- other: `.input` focused state uses primary border + `3px` ring; custom CSS only extending base spec classes (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`) with BEM only (`.card__title`, `.pricing-card--featured`); all rule values via `var(--...)` (no magic numbers)

## SECTIONS
- header: sticky rounded `.nav` (`--shadow-sm`) with text logo + Material Symbol, section anchors, theme toggle, `.btn--primary` CTA; on mobile (`<= 768px`) becomes a fixed bottom thumb-zone dock with `--reach-zone-radius` corners and `--bottom-safe-pad`; skip link
- hero: large `--reach-zone-radius` zone, `--text-4xl/5xl` `clamp()` headline, muted subheadline, `.btn--primary` + `.btn--secondary`, `.badge`, pure-CSS device/preview mockup; bottom-weighted alignment on mobile
- features: 3 `.card`s, each with Material Symbol in rounded tinted square, title, concise copy (3 cols -> 1 col)
- how_it_works: 3 numbered steps (`01`/`02`/`03`) with icons and short descriptions; visually connected on desktop, stacked on mobile
- testimonials: 3 quote cards with CSS initials avatars, quote, name, role, Material Symbol `star` ratings
- pricing: 3 `.card`s; middle `.pricing-card--featured` uses `--color-primary` treatment, `"Most popular"` `.badge`, `.btn--primary`; `check` icon feature lists
- faq: 5-6 accordion items inside rounded zone; CSS `grid-template-rows: 0fr -> 1fr`, `expand_more` rotation, non-color border/bg shift; no modal required
- cta: large rounded zone with email `.input-group`; submit validates -> CSS spinner loading -> `check` icon success + `aria-live`
- footer: muted text-link columns (Product, Company, Support, Legal; footer link cols may align `flex-start`), copyright, `--bottom-safe-pad` spacing; text links only

## DO / DONT
- do: apply `--reach-zone-radius` consistently to nav, section zones, cards, and inputs; prevent horizontal overflow via `clamp()` and fluid sizing
- dont: use `overflow-x: hidden` as an overflow crutch, `#ffffff` for `--color-on-primary`, external images, brand/social SVGs, magic numbers, or unnecessary modals
