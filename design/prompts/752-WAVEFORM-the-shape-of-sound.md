# THEME: WAVEFORM - The Shape of Sound
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary audio/music tech; warm cream canvas, near-black warm ink, vivid signal blue carrying all glow/gradient accents, neumorphic surfaces, animated CSS-only waveform over faint oscilloscope grid
- brand: WAVEFORM, fictional audio/music product; confident modern audio-tech English copy; zero CSS frameworks/CDNs beyond Google Fonts (hand-authored CSS with `@layer tokens, base, layout, components, utilities`, CSS Grid macro + Flexbox internals, BEM only); **no top navigation bar** (exactly 8 sections in order + fixed bottom-right theme toggle only)

## TOKENS
- light: default presentation (`waveform-theme` in `localStorage`, fallback `prefers-color-scheme`); `--primary: #1c47c8`; `--primary-hover: #1a40b4`; `--secondary: #6b675c`; `--bg-primary: #f3eee2` (warm cream, never `#ffffff`; use `#fefefe` whenever near-white needed); `--bg-secondary: #eae3d2`; `--text-primary: #26241f`; `--text-secondary: #6b675c`; `--text-success: #2e7d4f`; `--text-error: #b3261e`; `--border-default: #26241f2e` (`rgba(38,36,31,0.18)`); `--border-error: #b3261e`; `--border-success: #2e7d4f`; `--glow-primary: 0 0 24px rgba(28,71,200,0.35)`; `--shadow-sm: 0 2px 8px rgba(38,36,31,0.10)`; `--shadow-md: 0 12px 28px rgba(38,36,31,0.16)`; `--shadow-neu: -8px -8px 18px rgba(254,254,254,0.85), 10px 10px 22px rgba(38,36,31,0.14)`; `--shadow-neu-inset: inset 4px 4px 10px rgba(38,36,31,0.12), inset -4px -4px 10px rgba(254,254,254,0.8)`
- dark: `.dark` + `@media (prefers-color-scheme: dark) { :root:not(.light) }`; `--bg-primary: #1f1d18`; `--bg-secondary: #26241f`; `--text-primary: #f3eee2`; `--text-secondary: #9d9789`; `--primary: #7c9bf7`; `--primary-hover: #8ea9f9`; `--border-default: rgba(243,238,226,0.16)`; `--text-success: #57c58a`; `--border-success: #57c58a`; `--text-error: #ff8a80`; `--border-error: #ff8a80`; `--glow-primary: 0 0 28px rgba(124,155,247,0.45)`; `--shadow-neu: -8px -8px 18px rgba(0,0,0,0.6), 8px 8px 18px rgba(243,238,226,0.06)` + inverted `--shadow-neu-inset`; primary button text in dark mode uses `--bg-primary`
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--spacing-gap: 1.5rem`; `--spacing-section: clamp(4rem, 8vw, 7rem)`; `--container-max: 1140px`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 200`; `aspect-ratio` on hero visual panel and avatar discs
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion: reduce` disables waveform animation (keeps static waveform), hover transforms, smooth scrolling, and shimmer

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`): `--font-display: 'Space Grotesk'`; `--font-base: 'Inter'`; `--font-mono: 'JetBrains Mono'` (step numbers, prices, decorative dB marks)
- scale: fluid `clamp()` type and spacing (320px+); shared section header pattern: mono uppercase kicker, `h2`, one-line lede
- icons: Google Material Symbols (Rounded) ligature spans; glyphs: `graphic_eq`, `waves`, `equalizer`, `auto_graph`, `mic`, `headphones`, `play_arrow`, `check`, `close`, `format_quote`, `arrow_forward`, `mail`, `star`, `expand_more`, `light_mode`, `dark_mode`

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary` (`--primary` bg, `#fefefe` text light / `--bg-primary` text dark, `--glow-primary`); `.btn--secondary`; `.btn--ghost`; `.btn--danger` optional (no destructive action in build)
- card: `.card` neumorphic `--bg-secondary`, `--radius-lg`, `--shadow-neu`; hover `translateY(-2px)` + shadow/glow shift; `.card--skeleton` shimmer + `.card--empty` (Material icon + guidance); `.card--featured` middle pricing tier elevated `translateY(-6px)` desktop, gradient/glow ring, absolute "Most popular" pill in `--primary`
- other: fixed circular neumorphic theme toggle bottom-right (44x44px min, `--z-dropdown`, `light_mode`/`dark_mode`); `.accordion` (`grid-template-rows: 0fr -> 1fr` or styled `<details>/<summary>`, rotating `expand_more`); **no modal** (do not add)

## SECTIONS
- header: none (forbidden by spec; fixed bottom-right theme toggle only)
- hero: `#hero`, 2-col CSS Grid (copy | visual -> 1-col mobile); copy: eyebrow chip (`graphic_eq`), `h1` with gradient-clipped accent word (`background-clip: text`), subhead, `.btn--primary` "Start free" -> `#cta` + `.btn--ghost` "See how it works" -> `#how-it-works`. Visual: `aspect-ratio: 4/3` neumorphic frame, oscilloscope grid (`repeating-linear-gradient` x2 with `--border-default` + radial blue glow), 24-32 `.waveform__bar` in centered flex row, symmetric audio envelope heights + staggered `scaleY` pulse delays via `:nth-child()` or BEM modifiers ONLY, `--primary` vertical gradient + `--glow-primary`, `aria-hidden="true"`
- features: `#features`, Grid `repeat(3, 1fr)` -> `1fr` (<~880px); 3 neumorphic `.card`s: circular neumorphic Material icon disc, `h3`, 2-3 lines copy (live waveform visualization, precision mastering/analysis, seamless playback/export); hover lift + icon-disc glow
- how_it_works: `#how-it-works`, Grid `repeat(3, 1fr)` -> `1fr`; `--font-mono` gradient numerals `01 / 02 / 03`, gradient connector line (horizontal desktop, vertical mobile), icons (`mic` -> `auto_graph` -> `play_arrow`/`headphones`), `h3`, concise copy (capture -> shape/master -> play)
- testimonials: `#testimonials`, Grid of 3 quote cards: `format_quote`, authored quote, flex author row with `aspect-ratio: 1/1` `border-radius: 50%` blue-gradient initials avatar, fictional realistic name & role; if `star` ratings shown, `aria-hidden` icons + sr-only "Rated 5 out of 5"
- pricing: `#pricing`, Grid `repeat(3, 1fr)` -> `1fr`; middle `.card--featured` elevated `translateY(-6px)` with glow ring and "Most popular" badge; name, `--font-display` price + mono period, `check` checklist, `.btn--primary` (featured) / `.btn--ghost` (others) -> `#cta`
- faq: `#faq`, `.accordion` with 5-6 authored Q&As (exports, browser support, cancellation, support channels)
- cta: `#cta`, full-width deep blue gradient band (`--primary` -> darker blue) + glow accents, cream headline/copy; inset neumorphic cream card housing `.input-group` email capture (loading -> success/error, `aria-live="polite"`) + secondary link "View pricing" -> `#pricing`
- footer: 4-col CSS Grid -> stacked mobile: brand ("WAVEFORM" in Space Grotesk, tagline, optional mini static waveform) + 3 `<nav aria-label="Footer">` link groups (Product, Company, Support); bottom bar (flex space-between): copyright, legal links, 44px Material Symbol social buttons (`aria-label`)

## DO / DONT
- do: build exactly the 8 sections in order; use `#fefefe` instead of `#ffffff`; generate all waveform bar height/delay variations via `:nth-child()` or BEM modifiers; keep featured pricing tier and Final CTA clearly distinct in dark mode
- dont: add a top navigation bar, add a modal, use `#ffffff` anywhere, use Tailwind/Bootstrap/any CSS framework, use inline `style="..."` on waveform bars or elsewhere, or use `href="#"` when an in-page section anchor exists
