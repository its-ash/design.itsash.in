# THEME: VIGIL - A Quiet Memorial of Candlelight
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s digital glassmorphism; hushed, reverent, luminous; candles rendered as light (not objects) via pale lavender radial glows, subtle flame flicker, slow drifting blurred orbs; Light mode primary ("ink glass" over lavender mist), Dark mode equal completeness (frosted lavender panes over near-black plum)
- brand: "VIGIL", a quiet candlelight memorial platform; hushed, warm, reverent English copy (e.g. "Light a candle. Hold a name in memory."); zero external images anywhere

## TOKENS
- light: default primary presentation; `--bg-primary: #f1ecf2` (lavender mist, never `#ffffff`; `#fefefe` only where near-white required); `--bg-secondary: #e6dee7`; `--text-primary: #080609`; `--text-secondary: rgba(18,11,12,0.68)`; `--primary: #080609` (button ink); `--secondary: #c9bdc9`; `--glass-bg: rgba(254,254,254,0.38)`; `--glass-border: rgba(8,6,9,0.10)`; `--glass-blur: 18px`; `--glow` pale lavender flame-glow radial; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `.dark` and `@media (prefers-color-scheme: dark)` (init: `localStorage` -> `prefers-color-scheme` -> Light); `--bg-primary: #0a070c`; `--bg-secondary: #120b0c` (`#0d090f` depth layers); `--text-primary: #d8c8d8`; `--text-secondary: rgba(201,189,201,0.72)`; `--primary: #c9bdc9`; `--secondary: #c9bdc9`; `--glass-bg: rgba(201,189,201,0.07)`; `--glass-border: rgba(216,200,216,0.14)`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--glow-shadow` (candlelight); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`; Tailwind Play CDN configured with tokens + BEM glass/glow/state classes in `style.css` (zero hardcoded hex outside `:root`/`.dark`)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; irregular multi-step candle flicker (~3-5% opacity/scale amplitude); 2-4 slow drifting ambient blurred orbs (20-40s loops, low opacity); `IntersectionObserver` fade-up reveals; `prefers-reduced-motion: reduce` disables drift/flicker and reduces reveals to opacity fades

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` Cormorant Garamond (`--font-display`) + Inter (`--font-base`)
- scale: fluid `clamp()` typography; Cormorant Garamond for wordmark, hero `h1`, card titles, oversized step numerals, italic quotes
- icons: Google Material Symbols (Rounded) (`dark_mode`, `light_mode`, `hourglass_empty`, `check`, `expand_more`, `close`, social icons)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (ink/pale-lavender pairing per theme), `.btn--ghost` (glass), `.btn--danger` (e.g. "Extinguish", distinct in both themes); hover soft candle-glow shadow shift; `.is-loading` (`aria-busy="true"`, rotating `hourglass_empty` or CSS spinner)
- card: `.card` + `.glass` (`background: var(--glass-bg)`, `backdrop-filter: blur(var(--glass-blur))`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`); `@supports not (backdrop-filter: blur(1px))` solid fallback; hover `translateY(-2px)` + glow shift; `.card--empty` + shimmer skeleton
- other: `.input-group` flex column (explicit exception to `align-items: center`), `--glow` focus ring, preserves user input on failure; strict BEM throughout (`.card`, `.card__title`, `.card--featured`, `.card--empty`)

## SECTIONS
- header: sticky glass navbar (`--glass-bg`, blur); "VIGIL" in Cormorant Garamond, section anchors, theme toggle, primary CTA; mobile hamburger column (`aria-expanded`, closes on link click & `Esc`)
- hero: full-viewport (`min-height`); layered radial + linear gradients in palette; pure-CSS flickering pale-lavender candle-glow radial (no images); Cormorant Garamond `h1`, Inter subcopy, `.btn--primary` "Light a Candle", `.btn--ghost` "Learn More" (smooth-scrolls to How It Works), subtle scroll cue
- features: 3 glass cards (e.g. Light a Candle, Share a Memory, Keep the Vigil) with Material icon in frosted circle, serif title, copy, learn-more link; staggered reveal
- how_it_works: 3 steps (01/02/03) in oversized serif numerals (e.g. Dedicate -> Share -> Remember); horizontal flex row with CSS `::before` gradient connector lines on desktop, vertical timeline on mobile
- testimonials: 3 glass quote cards; serif italic quote, initials monogram in frosted circle (no photos), attribution + relationship line ("Daughter of Margaret")
- pricing: 3 tiers (e.g. Single Flame free, Vigil Keeper featured, Eternal Light); center tier elevated with border glow, slight desktop scale, "Most Cherished" badge, `.btn--primary`; others `.btn--ghost`; `check` icon feature lists
- faq: 4-6 questions as inline accessible `<button aria-expanded aria-controls>` + `role="region"` accordion (NOT a modal); CSS height/grid-rows transition; rotating `expand_more`
- cta: full-width glass banner with breathing candle glow; email `.input-group` with client-side validation; submit transitions Default -> Loading -> Success ("A candle has been lit.") or Error in `aria-live` region without clearing input on failure
- footer: brand + one-line mission, grouped secondary links (Product, Company, Support, Legal; `flex-start` column exception), Material icon social links with `aria-label`, copyright, optional back-to-top anchor

## DO / DONT
- do: render candles purely as CSS radial light/glow + flicker; use BEM consistently; retain user input on form error; use inline accordion for FAQ
- dont: include external images/photos, inline SVGs, emoji icons, `#ffffff` bg, a modal for FAQ, or hardcoded hex outside `:root`/`.dark`
