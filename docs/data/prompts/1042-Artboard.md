# THEME: Artboard
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Gallery-minimalist creative showcase; midnight-ink `#0d1400` on `#ffffff` paper canvas, flat solid pastel category washes (peach, sky, mint), `#aaff00` Lime Voltage micro-highlights only, compressed headlines paired with wide-tracked uppercase micro-labels
- brand: Fictional brand, product, and English copy; never use "Artboard", its logo, trademarks, or product names; strict BEM naming

## TOKENS
- light: `--color-midnight-ink:#0d1400` (`--primary`, `--text-primary`); `--color-lime-voltage:#aaff00`; `--color-paper-white:#ffffff` (`--bg-primary` page canvas); `--color-olive-stone:#838976` (`--secondary`, `--text-secondary`); `--color-soft-mist:#e6e7e4` (`--bg-secondary`, `--border-default`); `--color-peach-wash:#ffe4c3`; `--color-sky-wash:#cbedff`; `--color-mint-wash:#caf3aa` (`--text-success`, `--border-success`); `--text-error:#b00020` (`--border-error`); use `#fefefe` for auxiliary near-white surfaces
- dark: `@media (prefers-color-scheme: dark)` + `.dark` tokens maintaining dark-bg/light-text contrast pairing
- shape: `--radius-sm:8px`, `--radius-md:8px` (buttons, badges, nav, mockup tiles); `--radius-lg:12px` (cards, icon containers; only `8px` and `12px` radii allowed); `--shadow-sm:none`, `--shadow-md:none` (no elevation shadows); max-width `1200px` centered; `--spacing-gap:8px`; scale `4/8/12/16/20/24/40/48/100px`; section gaps `64px` (no visible dividers)
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Vend Sans', 'Inter', system-ui, sans-serif` (Google Fonts Inter as Vend Sans substitute, weights `400`, `600`, `700`) for display, headings, and labels; `--font-base:'Inter', system-ui, sans-serif` (`system-ui` weights `400`, `700` at `16px`, `0.031em` tracking for body copy)
- scale: caption `11px`/1.2/`0.5px` (`+0.045em` uppercase tags at `11-13px`); body `16px`/1.5/`0.5px` (`0.031em`); subheading `19px`/1.5/`-0.44px` (`-0.023em` on card labels); heading `43px`/1.2/`-0.99px`; display `61px`/1.2/`-2.01px`
- icons: Google Material Symbols/Icons only; hero feature strip uses `12px`-radius outlined `1.5px`-stroke icons in `#0d1400`

## COMPONENT OVERRIDES
- btn: Outlined Action default (`1px solid #0d1400`, `#ffffff` fill, `#0d1400` text `13px` w600 `+0.045em`, `8px` radius, `8px 19px` padding, no shadow, border-only hover); Filled Dark (`#0d1400` bg, `#ffffff` text, `8px` radius, `8px 19px` padding, single most important CTA per screen); Category Filter Pill (`8px` radius, `1px solid #0d1400`, `#ffffff` fill, `11px` w600 uppercase `+0.045em`, active `#0d1400`/`#ffffff`, horizontal scroll row `4px` gap)
- card: Category Feature Card (`#ffffff` bg, `12px` radius, `1px solid #e6e7e4` hairline, no shadow, `12px` padding, 2x2 grid of `8px`-radius image-only mockup tiles with `4px` gap + `19px` w400 `-0.023em` label below); Category Accent Card (`#ffe4c3`/`#cbedff`/`#caf3aa` solid wash, `12px` radius, `24px+` padding, `19px` w400 `#0d1400` label + 2x2 mockup tile grid `8px` gap)
- other: Badge/Tag (`8px` radius, `1px solid #838976` or `#0d1400`, `#ffffff` fill, `11px` w600 `+0.045em`, `4px 8px` padding); Tailwind CSS CDN + `@layer`/`@apply`

## SECTIONS
- header: single `#ffffff` top nav bar (no sidebar, no mega-menu); `8px` interactive radius, `20px` horizontal nav item padding, `11px` row gap; left logo lockup, center-left nav links, right outlined "Unlock"/"Login" buttons (`11px 19px` padding, `13px` w600 `+0.045em`) + theme toggle
- hero: centered stack on `#ffffff`, `64px` vertical padding, no split/sidebar; top Icon+Label Feature Strip (Online Editor, Video Mockups, AI Generators, Figma Plugin: `12px`-radius outlined `#0d1400` icons, `12px` icon-to-text gap, ~`32px` item gap, `11px` w600 uppercase labels); `61px` w600 `#0d1400` headline (`-2.01px` tracking); `19px` subhead (`-0.44px` tracking); single filled-dark CTA
- features: 3-column grid of Category Feature & Pastel Accent cards (`2x2` tight-cropped product/device/apparel/packaging/print/tote/laptop photo tiles on solid backgrounds, alternating `#ffffff` and pastel washes)
- how_it_works: 3 steps on achromatic white canvas with `1px` `#e6e7e4` hairline borders and `64px` section gaps
- testimonials: 3-column card layout with `#e6e7e4` hairline borders and `#838976` attribution
- pricing: 3 tiers with outlined default buttons, single filled-dark CTA on primary tier, `#aaff00` highlight tag only
- faq: `#0d1400` / `#838976` accordion rows with `1px` `#e6e7e4` borders
- cta: centered stack with single filled-dark CTA
- footer: secondary links on `#ffffff` canvas with `#0d1400` / `#838976` ink
- extra: Client Logo Strip directly below hero (`#838976` monochrome logos, centered, `48px` vertical padding, ~`32px` uniform height, `48-64px` horizontal gap) + single-row horizontal mockup showcase with large color-coded cards; gallery imagery dominates text

## DO / DONT
- do: compress headlines (`-2.01px` at `61px`, `-0.99px` at `43px`); apply `+0.045em` uppercase tracking on `11-13px` tags; use ONLY `8px` and `12px` radii; use `#aaff00` solely for active states, selected indicators, and highlight tags; isolate category color in peach/sky/mint washes
- dont: no filled colorful buttons; no wide label tracking on body text; no drop shadows or card elevation; no `#aaff00` as page background or large fill; never mix `#0d1400` with pure `#000000`; no third border-radius value; no gradient fills, illustrations, abstract graphics, or 3D renders; stop and ask before adding markup if editing
