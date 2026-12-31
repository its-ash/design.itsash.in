# THEME: LA PUCE - the smallest show on earth
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary Interactive/Game; vintage big-top flea circus warmth on cream canvas with near-black ink, saddle-brown, tan, and gold glow; physics-driven hop/squash motion, tappable alive UI
- brand: `LA PUCE` ("the smallest show on earth"); confident ringmaster English copy ("Step right up...", "The smallest show on earth")

## TOKENS
- light: primary default; `--bg-primary: #e8dcc8` (cream); `--bg-secondary: #f3ead9` (derived cream tint; near-white `#fefefe`, never `#ffffff`); `--text-primary: #16100b` (ink); `--primary: #8a5a2e` (saddle brown); `--secondary: #a0865c` (tan); `--text-secondary:` darkened brown/tan passing >= 4.5:1 on `--bg-primary` (never `#a0865c` for body text on cream); `--glow: #ffd98a` (gold accents/gradients/glow)
- dark: `.dark` + `@media (prefers-color-scheme: dark)` + `localStorage` key `la-puce-theme`; `--bg-primary: #16100b`; `--bg-secondary: #1d140c` (deep umber); `--text-primary: #e8dcc8`; `--text-secondary: #a0865c`; `--primary: #ffd98a` (paired with dark text); `--glow: #ffd98a` (widened blur, higher alpha)
- shape: warm-harmonized `--text-success`, `--text-error`, `--border-success`, `--border-error` passing AA in both themes; theme-adapted neumorphic dual shadows (light top-left, dark bottom-right, paired with border/focus ring); mandatory radius/shadow/spacing/z-index tokens; `aspect-ratio` on hero stage, icon chips, avatars, media boxes; Tailwind CSS (CDN/build) or `@layer`/`@apply` custom CSS with reusable BEM classes
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, springy `--ease-bounce` (cubic-bezier for hop/squash); `@keyframes` for parabolic flea hop + landing squash/stretch (`scaleX`/`scaleY`) + slight rotation, spotlight glow pulse, shimmer, chevron rotation, scroll-reveal; wrap decorative loops in `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: chunky circus-poster display face e.g. `Fraunces` or `Bungee` (`--font-display`) + `Inter`, `Poppins`, or `Nunito Sans` (`--font-base`) via Google Fonts `<link>`
- scale: gradient text on `<h1>` only if both stops keep >= 4.5:1 contrast against hero bg, else solid `--text-primary`
- icons: Google Material Symbols Rounded; glyphs: `star`, `check`, `expand_more`, `close`, `menu`, `local_fire_department`, `share`, `alternate_email`, `public` (or text labels for social)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--danger` (`.btn-danger` distinct in both themes); primary pairs contrasting text (dark text on `#ffd98a` in dark mode)
- card: neumorphic dual shadows on cream (light) / umber (dark), `--radius-lg`, `--border-default`; hover `translateY(-2px)` + elevation shift; `.skeleton` shimmer + empty state
- other: native `<details>`/`<summary>` FAQ with rotating `expand_more` (optional JS single-open grouping preserving native semantics); conditional demo modal only if needed (`--z-modal`); optional pointer-following spotlight via CSS vars only under `(prefers-reduced-motion: no-preference)` and `(pointer: fine)`

## SECTIONS
- header: sticky `.site-header` gaining `--shadow-sm` + solid bg on scroll; "LA PUCE", anchors, theme toggle, "Get Tickets"; mobile `menu` dropdown (`--z-dropdown`)
- hero: full-viewport centered flex col; oversized `--font-display` `<h1>` "LA PUCE", tagline "the smallest show on earth", supporting line, "Get Tickets" + "Play the Demo" CTAs; pure-CSS `aspect-ratio` spotlight stage over layered radial/linear `#ffd98a`/cream/brown vignettes with animated CSS flea (parabolic `translateY` hop + squash/stretch + rotation) + spotlight glow-pulse; hover/click jumps higher + gold glow burst
- features: 3 neumorphic `.card`s (1 col -> 3 col at `md`): Material icon in neumorphic `aspect-ratio: 1` circle chip (gold glow ring on hover), titles e.g. "Genuine Flea Physics", "The Pocket Big Top", "Gold-Star Performers"
- how_it_works: 3 steps ("Adopt a Star Flea" -> "Rehearse the Routine" -> "Raise the Curtain") with oversized display numerals 1/2/3, Material icon, dotted tightrope connector (horizontal wide -> vertical mobile); IntersectionObserver reveal (skipped if reduced-motion, visible without JS)
- testimonials: 3 `.card` quotes: gold quote icon, italic quote, 5 `star` glyphs (`role="img" aria-label="Rated 5 out of 5 stars"`), `aspect-ratio: 1` gradient initials avatar, name + descriptor
- pricing: 3 tiers: "Flea" (free), "Ringmaster" (featured: "Most Popular" badge with gold glow, extra elevation, subtle scale; zero overflow at 320px, renders first or un-scaled on mobile), "Big Top" (VIP); `check` lists
- faq: 5-6 show questions in styled native `<details>/<summary>`
- cta: full-width band with strongest gradient (cream -> gold -> brown, dark-retuned) + large glow behind display headline; `.input-group` email capture + "Save My Seat" primary btn (loading -> `aria-live` success)
- footer: wrapping flex; brand + 1-liner, secondary link groups (Show / Company / Legal), social links (`share`, `alternate_email`, `public` or text), JS-injected current year copyright

## DO / DONT
- do: default Light; apply `aspect-ratio` to hero stage, chips, and avatars; keep featured pricing tier overflow-free at 320px
- dont: use `#ffffff`, `#a0865c` for body text on cream, inline styles/SVGs, or shadow-only affordances
