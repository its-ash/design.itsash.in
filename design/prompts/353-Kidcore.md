# THEME: Kidcore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful & Youth (90s kids' TV / Lisa Frank-adjacent); primary-color rainbows, floating stars, smileys, toy/cartoon sticker motifs, chunky bubbly type, hard-offset outlines, bouncy springs
- brand: "StickerPop" (playful web app turning doodles into die-cut sticker packs); original playful, joyful, exclamation-friendly English copy; no lorem ipsum

## TOKENS
- light: `--bg-primary: #fffdf0`; `--bg-secondary: #fefefe` (adjusted from `#ffffff`); `--bg-surface-strong: #fff6cf`; `--text-primary: #1a1a1a`; `--text-secondary: #55524a`; `--primary: #ff5757`; `--secondary: #3dd9eb`; `--text-success: #2e7d46`; `--text-error: #d92b4b`; `--border-default: #1a1a1a`; `--border-success: #2e7d46`; `--border-error: #d92b4b`; `--rainbow-1`..`--rainbow-6`: `#ff5757`, `#ffb703`, `#ffe74c`, `#4dd671`, `#3dd9eb`, `#a06cff`; `--rainbow-stripe: linear-gradient(90deg, var(--rainbow-1), var(--rainbow-2), var(--rainbow-3), var(--rainbow-4), var(--rainbow-5), var(--rainbow-6))`
- dark: mandatory (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`, class wins; `localStorage` key `kidcore-theme`); `--bg-primary: #241f3d`; `--bg-secondary: #2e2850`; `--bg-surface-strong: #3a3266`; `--text-primary: #fffdf0`; `--text-secondary: #cfc9ea`; `--primary: #ff5757`; `--secondary: #3dd9eb`; `--text-success: #4dd671`; `--text-error: #ff8fa3`; `--border-default: #fffdf0` (sticker outlines & hard shadows auto-invert to cream); `--border-success: #4dd671`; `--border-error: #ff8fa3`; rainbow tokens unchanged
- shape: `--radius-sm: 10px`; `--radius-md: 16px`; `--radius-lg: 22px`; `--radius-pill: 999px`; hard offset sticker shadows `--shadow-sm: 3px 3px 0 var(--border-default)`, `--shadow-md: 5px 5px 0 var(--border-default)`, `--shadow-lg: 8px 8px 0 var(--border-default)`; `--space-1`..`--space-24` + `--spacing-gap: 16px`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; bouncy `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)`; gentle floating/bobbing on decorative stars & smileys; `prefers-reduced-motion` disables transforms, marquee/float animations, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: `Baloo 2` (500-800) on `--font-base`; `Fredoka` (500-700) on `--font-display`; optional `Comic Neue` fallback; Google Fonts `<link>` + `preconnect`; never hard-code family names
- scale: `--text-xs`..`--text-5xl` + `clamp()` where helpful
- icons: Google Material Symbols Rounded (`FILL 1` variation for chunky sticker look) only; safe glyphs: `star`, `sentiment_very_satisfied`, `auto_awesome`, `celebration`, `rocket_launch`, `palette`, `brush`, `toys`, `lightbulb`, `mail`, `send`, `arrow_forward`, `check`, `close`, `expand_more`, `menu`, `light_mode`, `dark_mode`, `face`, `verified`, `help`; decorative icons carry `aria-hidden="true"` + `pointer-events: none`

## COMPONENT OVERRIDES
- btn: weight-800 label, `--radius-pill`, 3px solid `--border-default`, `--shadow-sm`, bouncy transition; hover `translate(-2px,-2px)` + `--shadow-md`; focus `outline: 3px solid var(--secondary); outline-offset: 2px`; active `translate(0,0)` + `box-shadow: 1px 1px 0 var(--border-default)`; `.btn--primary` bg `--primary` with dark `#1a1a1a` text (never white text on coral red, fails AA); `.btn--secondary` bg `--secondary` + dark label; `.btn--ghost` transparent bordered; `.btn--danger` distinct via `--text-error`/`--border-error` in both themes; `.btn--loading` CSS border spinner or animated Material Symbol without resizing
- card: `--bg-secondary`, 3px solid `--border-default`, `--radius-lg`, `--shadow-md`, `overflow: hidden`, signature 6px `--rainbow-stripe` top band via `.card::before`; hover `translateY(-2px)` + shadow step-up; `:focus-within` border shifts to `--primary`; omit empty state
- other: hand-written custom CSS (no Tailwind/framework); `.nav` sticky `--bg-secondary`, 3px border, `--radius-md`, `--shadow-md`, `.nav::before` rainbow stripe; `.input-group` focus border `--primary` + `--shadow-md` ring, valid `--border-success` + `check`, invalid `--border-error` + `--text-error` + `error`/`close` + `aria-invalid`/`aria-describedby`; FAQ native `<details>`/`<summary>` (or accessible button+region) with rotating `expand_more`; rainbow divider bands between major sections (`aria-hidden="true"`); rotated sticker badges; single ~5-line `<head>` FOUC-prevention inline script allowed alongside `<script src="script.js" defer></script>`

## SECTIONS
- header: "StickerPop" wordmark + `sentiment_very_satisfied` in rainbow chip; links (Features, How It Works, Testimonials, Pricing, FAQ); `.theme-toggle` (`light_mode`/`dark_mode`); `.btn--primary` "Get Started"; mobile hamburger (`menu`) panel at `--z-dropdown`
- hero: `--bg-primary`; `.badge` ("★ New: Rainbow Pack 2.0"); giant `--font-display` `h1` with 1 highlighted word (rainbow-stripe underline or multicolor letters); playful subhead; `.btn--primary` ("Start Sticking - It's Free!") + `.btn--ghost` ("See How It Works"); floating `star`/`sentiment_very_satisfied`/`auto_awesome` icons (`aria-hidden="true"`)
- features: 3 `.card--feature` cards ("Doodle Anything", "One-Click Die-Cut", "Share the Rainbow"); rainbow-chip Material Symbol (`palette`, `auto_awesome`, `rocket_launch`), `h3`, short playful copy
- how_it_works: 3 `.card--step` items with oversized numbered sticker circles (1, 2, 3) in `--font-display`, icons (`brush`, `verified`, `send`), connected by dashed rainbow line on desktop (stacked mobile)
- testimonials: 3 `.card--testimonial` items; rainbow-circle avatar with `face` icon, name + playful role ("Sticker Artist", "Classroom Teacher", "Doodle Dad"), 5 `star` icons (`aria-hidden="true"`) + `sr-only` "Rated 5 out of 5 stars", short quote
- pricing: 3 `.card--pricing` tiers (`Sticker Rookie` Free, `Sticker Star` `.card--featured` with rainbow border/thicker outline + "MOST POPULAR" `.badge` + `$4/mo` + `.btn--primary`, `Sticker Legend` `$9/mo`); `check` icon feature lists; `.btn--secondary` on non-featured tiers; footnote line below grid
- faq: 5-6 playful Q&As ("Do I need to know how to draw?", "Can I cancel anytime?", "Is StickerPop kid-safe?")
- cta: large `--bg-surface-strong` panel, thick border, rainbow stripe, celebratory headline ("Ready to stick the whole rainbow?"), decorative smileys, email `.input` + `.btn--primary` "Join the Club" swapping to `role="status"` smiley confirmation on valid submit
- footer: top rainbow stripe; logo + 1-line blurb; 3 link columns (`Product`, `Company`, `Support`); `aria-label`ed social icon buttons; copyright "© 2025 StickerPop. Made with 100% real glitter."

## DO / DONT
- do: enforce BEM across HTML/CSS/JS; use custom CSS without Tailwind; invert `--border-default` to `#fffdf0` in dark mode so sticker outlines/shadows stay visible; keep content visible with JS disabled (scroll-reveal defaults visible)
- dont: use white text on `#ff5757` `--primary` buttons; use `#ffffff`; use inline SVGs, local icon files, or inline `style="..."`; hard-code font families outside CSS tokens
