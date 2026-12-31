# THEME: Sparkles
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp editorial minimalism with ink-on-paper contrast, generous serif display paired with wide-tracked sans micro-copy, flanked geometric mascot accents, and a single vibrant green footer band
- brand: invent fictional brand name, product, English copy; forbid "Sparkles", its logo, trademarks, or product names

## TOKENS
- light: `--color-ink-black: #0a0a0a` (headlines, partner name); `--color-zinc-ink: #18181b` (universal ink: nav text, icons, filled btn bg, outline btn text); `--color-slate-700: #27272a` (dark input bg option); `--color-slate-600: #3f3f46` (outline btn/input borders); `--color-slate-500: #52525c` (subhead, body, badge label); `--color-zinc-500: #71717b`; `--color-zinc-300: #d4d4d8` (alt card border); `--color-zinc-200: #e5e5e5` (primary hairlines, borders); `--color-zinc-100: #f4f4f5` (highlighted pricing surface, alternating band tint); `--color-paper-white: #fafafa` (alternating band tint, badge bg, optional card/CTA tint); `--color-pure-white: #ffffff` (canvas per spec; `#fefefe` only where meta-rule requires near-white fallback); `--color-footer-green: #54b16c` (sole chromatic UI moment, footer band only)
- dark: define `.dark` and `@media (prefers-color-scheme: dark)` preserving light/dark contrast pairing
- shape: spacing `--spacing-8` to `--spacing-128` (8, 16, 24, 32, 40, 48, 64, 112, 128 px); max-width `~1200px`, section gaps `64-80px`, alternating `#f4f4f5`/`#fafafa` band tints; `--radius-sm: 10px` (btns, inputs, badges); `--radius-md: 10px`; `--radius-lg: 14px` (feature cards; never >14px or <10px on functional elements); `--shadow-subtle: rgba(0,0,0,0.05) 0px 1px 2px 0px` (only on filled buttons; cards flat/no shadow)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-gelica` (Google substitute: `'Lora'` or `'Source Serif Pro'`, weight 600); `--font-articulat-cf` (Google substitute: `'Inter'`, weights 400, 500, 600)
- scale: `--text-caption: 12px` (lh 1.5, ls 3.36px / 0.28em for badge, small labels, uppercase meta only); `--text-body-sm: 14px` (lh 1.56, ls 3.92px token); `--text-body: 16px` (lh 1.6, ls 4.48px token); `--text-subheading: 18px` (lh 1.5, ls 5.04px token); `--text-heading-sm: 20px` (lh 1.4, ls 5.6px token); `--text-heading: 36px` (lh 1.11); `--text-heading-lg: 48px` (lh 1.11); `--text-display: 60px` (lh 1.0)
- icons: Google Material Symbols/Icons (`#18181b` universal ink; Material Icon as Backed-by partner mark); no raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: Filled Ink Button (`#18181b` bg, `#ffffff` text, Articulat CF/Inter 16px/500, `10px` radius, padding 10px 20px, optional `--shadow-subtle` `0 1px 2px rgba(0,0,0,0.05)`); Ghost/Outlined Button (transparent bg, 1px `#3f3f46` or `#e5e5e5` border, `#18181b` text, 10px radius, 10px 20px padding)
- card: `#ffffff` or `#fafafa` bg, 1px `#e5e5e5` or `#d4d4d8` border, `10-14px` radius, `24-40px` padding, flat/no drop shadow; highlighted pricing card uses `#f4f4f5` tint
- other: Text Input (`#ffffff` or `#27272a` bg, 1px `#3f3f46` or `#e5e5e5` border, `10px` radius, 16px text, focus darkens border toward `#18181b`); Backed-by Badge Pill (`#fafafa` bg, 1px `#e5e5e5` border, `10px` radius, padding 8px 16px; label 12px/500 `#52525c`; partner name 12px/600 `#0a0a0a` ls 0.28em; Material Icon mark)

## SECTIONS
- header: `#ffffff` bg, 1px `#e5e5e5` bottom border, `32px` vertical padding; left wordmark Gelica 600 20px `#0a0a0a`; centered links Articulat CF 14px/500 `#18181b` 32px gap; right `#18181b` filled btn (10px radius) + theme toggle
- hero: centered stack (Backed-by badge pill -> Gelica 600 48-60px lh 1.0-1.11 `#0a0a0a` headline -> Articulat CF 16-18px/400 `#52525c` often parenthesized subhead -> filled btn) flanked by large CSS-drawn geometric mascot shapes with faces
- features: 3 outlined cards in row (stack mobile), `#ffffff` bg, 1px `#e5e5e5` border, `14px` radius, `32px` padding, Gelica 600 24px `#0a0a0a` heading, Articulat CF 16px/400 `#52525c` body, no shadow
- how_it_works: 3 responsive flex steps (number label, Gelica 600 title, Articulat CF description)
- testimonials: 2-3 flat outlined cards (quote, author name, role)
- pricing: 3 outlined tier cards; highlighted tier has `#f4f4f5` surface tint and `#18181b` filled button
- faq: accordion (Articulat CF 500 questions, 400 answers, `aria-expanded`)
- cta: centered serif headline + filled `#18181b` button on `#ffffff` or `#fafafa` tint
- footer: full-width `#54b16c` band (sole chromatic UI moment), centered `#ffffff` text in Articulat CF 16px/400, `80px` vertical padding, white secondary links

## DO / DONT
- do: use `#18181b` as universal ink and only filled button; apply 0.28em letter-spacing only on small labels, badge copy, and uppercase meta; use `#e5e5e5` hairlines and 10-14px radii; reserve Gelica 600 for heading moments >=36px with lh <=1.11; reserve `#54b16c` strictly for footer band
- dont: add brand/accent colors beyond `#54b16c`; use drop shadows beyond the single button `0 1px 2px rgba(0,0,0,0.05)` instance; use Gelica below 36px for display/section headings; apply 0.28em tracking to body text; use `#71717b` or `#52525c` for body headlines; round functional corners >14px or <10px; use gradients, glows, or color-tinted shadows
