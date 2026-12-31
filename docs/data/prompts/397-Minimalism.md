# THEME: Minimalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: monochrome minimalism (`claude-artisan/minimal-organic`); Apple product pages, Dieter Rams, Google homepage aesthetic; extreme whitespace, zero decorative clutter
- brand: minimalist product brand; English real marketing copy only

## TOKENS
- light: `--color-bg: #ffffff`; `--color-surface: #ffffff`; `--color-surface-2: #fafafa`; `--color-text: #111111`; `--color-text-muted: #767676`; `--color-primary: #111111`; `--color-accent: #111111`; `--color-border: #e6e6e6`; `--hairline: 1px solid #e6e6e6`; semantic `--text-success`, `--text-error`, `--border-error`, `--border-success`; light surfaces pair with `#111111` text
- dark: `@media (prefers-color-scheme: dark)` + `html.dark`; `--color-bg: #111111`; `--color-surface: #161616`; `--color-surface-2: #1c1c1c`; `--color-text: #fefefe`; `--color-text-muted: #9a9a9a`; `--color-primary: #fefefe`; `--color-accent: #fefefe`; `--color-border: #2a2a2a`
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--radius-pill: 999px`; `--shadow-sm: 0 1px 2px rgba(0,0,0,0.04)`; `--shadow-md` subtle elevation; `--space-1: 8px` to `--space-24: 192px` (8/16/24/32/48/64/96/128/192); `--space-12` to `--space-24` section spacing; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast: 120ms`; `--transition-normal: 240ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `Inter` via Google Fonts `<link>`, bound to `--font-sans` and `--font-display`
- scale: `--text-xs` to `--text-5xl` (0.75rem to 4rem); display headlines `--text-4xl`/`--text-5xl` with `letter-spacing: -0.02em`; body copy muted `--text-lg`
- icons: Google Material Symbols (`material-symbols-outlined`); glyphs `dark_mode`/`light_mode` (theme toggle), `check`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `--color-primary` fill with `#ffffff` (light) / `#111111` (dark) text; `.btn--danger` visually distinct in both themes; hover `brightness(0.96)` + `translateY(-1px)`; active `scale(0.97)`
- card: `.card--feature`, pricing, and testimonial cards use `--color-surface`, `var(--hairline)` border, `var(--radius-md)`, `var(--shadow-sm)`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border highlight
- other: `.badge` highlights middle pricing tier; FAQ accordion transitions `max-height`/`grid-template-rows`, rotates `expand_more` 180deg, closes on `Esc`; forms for FAQ search and newsletter signup

## SECTIONS
- header: `.nav` with `dark_mode`/`light_mode` theme toggle; collapses below `768px`
- hero: `--text-4xl`/`--text-5xl` display headline (`-0.02em` tracking), muted `--text-lg` copy, generous whitespace; stacks vertically below `768px`
- features: 3 `.card--feature` cards; single column below `768px`
- how_it_works: 3 numbered steps
- testimonials: customer testimonial cards
- pricing: 3 tiers; middle tier highlighted with `.badge`; single column below `768px`
- faq: FAQ search input + keyboard-operable accordion with rotating `expand_more` and `Esc` close
- cta: Final CTA with newsletter signup form
- footer: secondary links + newsletter signup

## DO / DONT
- do: monochrome palette; hairline `1px` borders; extreme whitespace (`--space-12` to `--space-24` between sections); real English minimalist copy; Material Symbols icons only
- dont: decorative clutter; `#ffffff` text on dark surfaces (use `#fefefe`); inline SVGs or local icon files; lorem ipsum or unrequested placeholders
