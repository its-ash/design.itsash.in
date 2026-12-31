# THEME: Podscan.fm
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Data-first flat media-intelligence SaaS; crisp `#ffffff` canvas, `1px #e5e7eb` hairline borders, `#18181b` onyx ink, `#059669` emerald signal, negative-tracked Inter Tight headings, zero gradients, zero blur, zero decorative imagery
- brand: Fictional brand, product, and English copy; never use "Podscan", its logo, trademarks, or product names; strict BEM naming; Tailwind CSS CDN + `@layer`/`@apply`

## TOKENS
- light: `--primary:#059669` (emerald signal); `--secondary:#18181b` (onyx ink); `--bg-primary:#ffffff`; `--bg-secondary:#f4f4f5`; `--text-primary:#18181b`; `--text-secondary:#52525b`; `--text-muted:#71717a`; `--text-tertiary:#a1a1aa`; `--text-success:#16a34a`; `--text-error:#b91c1c`; `--border-default:#e5e7eb`; `--border-silver:#d4d4d8`; `--border-success:#059669`; accents `--accent-violet:#9333ea`, `--accent-indigo:#4f46e5`, `--accent-pink:#ec4899`, `--accent-cobalt:#2563eb`, `--accent-teal:#14b8a6`, `--accent-marigold:#eab308`; washes `--wash-mint:#ecfdf5`, `--wash-sky:#eff6ff`, `--wash-lilac:#f3e8ff`, `--wash-sprout:#d1fae5`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` tokens (theme is light-default, dark tokens provided for toggle)
- shape: `--radius-sm:8px` (buttons); `--radius-md:12px` (cards, inputs); `--radius-lg:16px` (max cap on cards/inputs); `--radius-pill:9999px` (pills, badges, nav CTA); shadows `--shadow-subtle`, `--shadow-md`, `--shadow-xl`, `--shadow-green-hover`, `--shadow-xl-2` (subtle only for hover/floating/sticky nav `0px 1px 3px rgba(0,0,0,0.1)`); max-width `1200px` centered, `32px` gutters; section gaps `64px`; card padding `24px`; `--spacing-gap:16px` (`--spacing-4` to `--spacing-216`)
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:ease`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Inter Tight'` (Google Fonts, weights `400`, `600`, `700`); `--font-base` system sans stack; `--font-mono` monospace stack; negative letter-spacing `-0.4px` to `-0.66px` across all text
- scale: hero headline `60px` w700 `-0.66px` / `1.0` (`720px` max-width); section heading `36px` w700; subhead `18px` w400 `#52525b` / `1.5` (`560px` max-width); card title `18px` w600; body/list `14-16px`; micro/timestamp `12px` `#71717a`
- icons: Google Material Symbols only; categorical `24px` icons in `40px` circular/square tinted disks (`#059669` green=monitoring, `#9333ea` violet=discovery, `#2563eb` blue=API, `#ec4899` pink=audience); green check marks in pricing; `16px` `#71717a` search glyph

## COMPONENT OVERRIDES
- btn: Primary Green (`#059669` fill, `#ffffff` text, `8px` radius); Black Onyx (`#18181b` fill, `#ffffff` text); Violet Tier (`#9333ea` fill, `#ffffff` text); Ghost (`#ffffff` fill, `1px` ash border); Nav pill (`#18181b` fill, `9999px` radius)
- card: `#ffffff` bg, `1px solid #e5e7eb`, `12px` radius (`8px` on compact use-case cards), `20-24px` padding (`32px` pricing); hover `translateY(-2px)` + shadow shift
- other: Washes (`#ecfdf5`, `#eff6ff`, `#f3e8ff`) only as ~`100px` callout blocks behind positive/info/premium messaging; sentiment pills (`9999px` radius, `2px 10px` padding, `12px` w500)

## SECTIONS
- header: sticky `64px` height, `#ffffff` bg, `1px` bottom border `#e5e7eb`, `32px` horizontal padding, sticky shadow `0px 1px 3px rgba(0,0,0,0.1)`; left pill logo badge (`#18181b` fill, `#ffffff` text, `6px 14px` padding, `9999px` radius); nav items `14px` w500 `#52525b` (hover `#18181b`); right pill "Try Free" `#18181b` button + theme toggle
- hero: centered stack: `60px` Inter Tight w700 headline (`-0.66px`, `1.0`), `18px` `#52525b` subhead (`1.5`), Primary Green + Ghost CTAs side by side, `14px` `#71717a` trust line, 3-item horizontal stat row (emerald icon + bold value + muted descriptor)
- features: 3-column grid (`16px` gaps) of `#ffffff` use-case cards (`1px #e5e7eb`, `8px` radius, `20px` padding, left `24px` emerald icon in soft square, `14px` w600 `#18181b` label, `13px` `#71717a` descriptor)
- how_it_works: 3 steps (numbered emerald circle, `18px` w600 title, `14px` `#52525b` description); horizontal desktop, stacked mobile
- testimonials: 2-3 `#ffffff` cards (`1px #e5e7eb`, `12px` radius, `24px` padding); `16px` `#18181b` quote, `40px` circle avatar, `14px` w600 author, `12px` `#71717a` role
- pricing: 3 `#ffffff` cards (`12px` radius, `32px` padding, `1px #e5e7eb`); top-left `24px` category icon in `40px` tinted square; `18px` w600 tier; `36px` w700 price + `14px` `#71717a` `/mo`; `14px` green-check list; middle Professional card gets `2px solid #059669` border + overlapping top emerald "Most Popular" pill; CTAs green (Starter) / black (Pro) / violet (Enterprise)
- faq: accordion (`1px #e5e7eb` dividers, `16px` w600 `#18181b` question, `14px` `#52525b` answer)
- cta: centered `#ecfdf5` mint wash block; `36px` `#18181b` heading, `16px` `#52525b` subtext, Primary Green CTA
- footer: `#ffffff` bg, `1px` top `#e5e7eb` border; `#18181b` pill logo wordmark (`9999px` radius); 4 columns of `14px` `#52525b` (hover `#18181b`) links; `12px` `#71717a` copyright
- extra: Live Intelligence Feed Card (in Hero or Features: `#ffffff`, `12px` radius, `1px #e5e7eb`, `16px` padding; "Live Intelligence" active tab with `2px #059669` underline + 2 inactive `14px` w500 `#52525b` tabs; `56px` rows with `1px #f4f4f5` dividers, `32px` square avatar, 2-line `14px` w400 `#18181b` mention, `12px` `#71717a` timestamp, right sentiment pill: Neutral `#f4f4f5`/`#52525b`, Positive `#d1fae5`/`#16a34a`, Negative light rose/`#b91c1c`); Database Search Bar (centered ~`800px` wide card: `12px` radius, `1px #e5e7eb`, `4px 4px 4px 16px` padding, `16px` `#71717a` search icon, flush `16px` `#18181b` input with `#a1a1aa` placeholder, trailing `36px` square `#18181b` submit button with `#ffffff` `14px` w600 "Search ->")

## DO / DONT
- do: enforce `1px #e5e7eb` borders everywhere; apply negative letter-spacing (`-0.4px` to `-0.66px`); use `8px` buttons, `12px` cards/inputs, `9999px` pills/badges; reserve shadows for subtle hover/floating/sticky nav; color-code `40px` categorical icon disks
- dont: no gradients, no blur, no decorative imagery; never exceed `16px` radius on cards/inputs; no large wash backgrounds outside ~`100px` callouts
