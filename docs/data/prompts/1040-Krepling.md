# THEME: Krepling
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Quiet white atelier SaaS; near-monochrome black-on-white canvas with single violet accent (`#b154f9`), generous whitespace, flat shadowless surfaces, rounded geometry, pastel 3D atmosphere objects
- brand: Fictional SaaS brand, product, and English copy; never use "Krepling" or any real trademark; no lorem-ipsum where real copy is implied

## TOKENS
- light: `--color-bolt-violet:#b154f9` (`--primary`); `--color-ink-black:#000000` (`--text-primary`); `--color-paper-white:#ffffff`; `--color-mist-gray:#f1f1f1` (`--secondary`, `--bg-secondary`); `--bg-primary:#fefefe`; `--color-charcoal:#171717`; `--color-steel-gray:#6c6b6b` (`--text-secondary`); `--color-fog-gray:#b3b3b3` (`--border-default`); `--text-success:#2e7d32` (`--border-success`); `--text-error:#c62828` (`--border-error`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` invert pairing: `--bg-primary:#171717`; `--bg-secondary:#2a2a2a`; `--text-primary:#ffffff`
- shape: `--radius-sm:8px` (buttons/cards/small containers); `--radius-md:14px` (large containers/panels); `--radius-lg:30px` (hero-scale only); `--shadow-sm:none`; `--shadow-md:none`; max-width `1200px` centered; `--spacing-gap:8px`; scale `4/8/12/16/20/32/48/80/96/128/192/240px`; section gap `80px`; card padding `20px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (Google Fonts); weight `400` exclusively (never `600`/`700`); hierarchy via size and tracking only
- scale: `--text-caption:16px`/1.3/0.01em; `--text-body:18px`/1.3/0.01em; `--text-subheading:24px`/1.2/0.01em; `--text-heading-sm:32px`/1.2/0; `--text-heading:48px`/1.2/-0.01em; `--text-heading-lg:64px`/1.1/-0.01em; `--text-display:80px`/1.1/-0.01em
- icons: Google Material Symbols only; `32-40px` rounded square tile with small black icon per feature card; check icons in pricing; right-aligned `#000000` chevron in FAQ

## COMPONENT OVERRIDES
- btn: filled violet (`#b154f9` bg, `#ffffff` text, `8px` radius, `14px 20px` padding); outlined violet (`#ffffff` bg, `1.5px solid #b154f9`, `#b154f9` text, `8px` radius, `14px 20px` padding); ghost text link ("Log in")
- card: `#ffffff` or `#f1f1f1` bg, `1px solid #b3b3b3`, `8px` radius, `20px` padding, no drop shadow; hover `translateY(-2px)` via border/color shift only
- other: BEM naming; `align-items:center` default on flex containers

## SECTIONS
- header: `#ffffff` bg, `1px` bottom border `rgba(0,0,0,0.1)`, ~`21px` vertical padding; left wordmark; center links (Features, Pricing, Company, Resources) at `16px`; right "Log in" ghost link + outlined violet "Get started" button + theme toggle
- hero: centered `1200px` max-width; left-aligned `64-80px` w400 `#000000` headline (`1.1` leading, `-0.01em` tracking); `18-24px` `#000000` subtext right-aligned or beside CTA; filled violet "Request a demo" CTA below subtext; upper-right floating pastel 3D decorative objects (coral/lavender/yellow cubes and spheres; gradients allowed only inside decorative placeholder divs)
- features: 3 cards (`#ffffff` or `#f1f1f1`, `1px #b3b3b3`, `8px` radius, `20px` padding, no shadow); `32-40px` rounded square icon tile; `24px` title, `16px` `#6c6b6b` body
- how_it_works: 3 steps (number, `24px` title, `16px` `#6c6b6b` description) linked by simple line or numbered badges; no shadows
- testimonials: 2-3 quote cards (`#ffffff`, `1px #b3b3b3`, `8px` radius, `20px` padding); `18px` `#000000` quote, `16px` `#6c6b6b` author
- pricing: 3 tier cards (`#ffffff`, `1px #b3b3b3`, `8px` radius, `20px` padding); middle tier highlighted with `1.5px solid #b154f9` border; display-size price; Material Symbols check list; filled violet CTA on middle tier, outlined violet on others
- faq: centered ~`800px` max-width accordion column; full-width row, `1px solid #000000` bottom border, `20px` vertical padding; `16px` w400 `#000000` question + right `#000000` chevron; expanded `16px` `#6c6b6b` answer; CSS expand/collapse transition
- cta: centered block on `#f1f1f1` or `#ffffff` bg; `48-64px` display headline, `18px` subtext, filled violet CTA
- footer: single dark inversion on page (`#171717` bg, `#ffffff` text/links); multi-column link grid; generous vertical padding

## DO / DONT
- do: reserve `#b154f9` exclusively for filled/outlined CTAs and active tab/link states; build hierarchy via size and tracking; use `8px` radius (buttons/cards/small), `14px` (panels), `30px` (hero-scale only); convey elevation via `1px` borders or `#f1f1f1` tint; let 3D decorative objects carry all color; keep `#fefefe`/white canvas (`1200px` max-width, `80px` section gaps) and invert to `#171717` only in footer
- dont: no second brand color; no weight `600`/`700`; no drop shadows on cards/buttons/modals; no `4px`/`12px` radius on cards/buttons; no body text below `16px` or line-height above `1.3`; no UI text in decorative hues; no alternating dark/light section bands
