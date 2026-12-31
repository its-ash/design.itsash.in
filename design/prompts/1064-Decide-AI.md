# THEME: Decide AI (Midnight Intelligence)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: midnight intelligence command center; near-black canvas, oversized editorial display type, single mint-green accent, extreme typographic contrast, flat tonal elevation
- brand: fictional AI product; invent brand, product, copy, testimonials, pricing, FAQ; forbid "Decide AI", its logo, trademarks, or product names

## TOKENS
- light: product/feature cards invert to `#fefefe`/`#ffffff` with `#030303` text and `1px` `#e5e7eb` hairline; contrast pairing enforced
- dark: default theme; `--color-deep-obsidian: #030303` (`--bg-primary`); `--color-pure-black: #000000`; `--color-frost: #ffffff` (`--text-primary`); `--color-silver-haze: #e5e7eb` (`--border-default`, rules, inactive bars, inline tags); `--color-mint-signal: #73ffb9` (`--primary`, bars/icons/arrows/rare punctuation only); semantic `--secondary`, `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- shape: `--radius-sm: 0px` (cards, never 1-8px); `--radius-md: 8.64px`; `--radius-lg: 9999px` (pill buttons); `--shadow-sm: none`, `--shadow-md: none` (flat, zero shadows); spacing `--spacing-4` (4px) to `--spacing-112` (112px), `--spacing-gap`; max-width `1200px` centered; section gaps `80-120px`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`, `--transition-normal: 250ms`, `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; infinite horizontal scroll marquee

## TYPOGRAPHY & ICONS
- fonts: single typeface `--font-base: 'Inter'` (substitute for PP Neue Montreal with tight tracking), weights 400/500/700; OpenType `"ss01" on` where available
- scale: caption `13px` (inline tags `13px`/500 uppercase `#e5e7eb` no bg); body `16-17px` (lh `1.5-1.62`, min `14px`, left-aligned `60-70ch` measure); subheading `22px` (lh `1.38`; hero subhead `18-22px` `#e5e7eb`); heading-sm `30px` (`-0.96px` tracking); heading `46px` (`-1.47px`); heading-lg `54px` (`-1.73px`); display `110px` (`-3.96px`, lh `1.0`); display-xl `220px` (`-7.92px`, lh `1.0`); marquee `200-400px` weight 400
- icons: Google Material Symbols; signature `✦` glyph (logo prefix & marquee separator); circular outline geometric icons `48-64px` (`1-1.5px` stroke, no fill); arrow glyphs `#73ffb9` or `#ffffff`

## COMPONENT OVERRIDES
- btn: `9999px` pill radius, `6px 20px` padding, `14px` weight 500, `#ffffff` text, transparent or `#030303` bg, underline on hover; no filled chromatic CTA; arrow links `14-16px` weight 500 `#ffffff` underlined + `#73ffb9`/`#ffffff` arrow glyph
- card: `0px` sharp radius (never 1-8px), zero box-shadows; product cards invert to `#fefefe`/`#ffffff` with `#030303` text and `1px` `#e5e7eb` border
- other: Step Indicator Bars (`3-4px` w x `40-60px` h; active `#73ffb9`, inactive `#e5e7eb`/transparent; `13-14px` uppercase label above); Inline Tags (`13px` 500 uppercase `#e5e7eb`, no bg)

## SECTIONS
- header: minimal top nav; left logo (`✦` + `16-18px` weight 700 `#ffffff` wordmark); right links + pill buttons
- hero: step indicator bars above `110-220px` display H1; `18-22px` weight 400 `#e5e7eb` subhead (`60-70ch`) separated by `12-20px` gap and `1px` `#e5e7eb` rule
- features: 3-col product card grid (light `#fefefe`/`#ffffff` cards on `#030303` canvas)
- how_it_works: 3 steps with vertical step indicator bars
- testimonials: quotes on `#030303` dark canvas
- pricing: 3 tiers
- faq: accordion Q&A
- cta: display headline + pill button / arrow link
- footer: secondary links + `✦` logo mark
- extra: Marquee Band (full-bleed `200-400px` weight 400 `#ffffff` text on `#030303`/`#000000`, infinite horizontal scroll, `✦` separator)

## DO / DONT
- do: create tonal contrast via `#030303` canvas vs `#fefefe`/`#ffffff` product cards; left-align body copy (`60-70ch`); ration `#73ffb9` to bars, icons, arrow glyphs, and rare punctuation
- dont: `#73ffb9` full button backgrounds or large surfaces; filled chromatic CTAs; box-shadows anywhere; card radii 1-8px; centered body text; body text below `14px`
