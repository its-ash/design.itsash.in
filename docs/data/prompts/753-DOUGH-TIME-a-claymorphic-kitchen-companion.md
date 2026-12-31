# THEME: DOUGH TIME - Claymorphic Kitchen Companion
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary claymorphic kitchen timer companion; soft, inflated, "squishy dough" UI with pastel cream/mint/blush surfaces, pillowy dual shadows, springy bounce easing, playful time-based micro-animations
- brand: DOUGH TIME, fictional kitchen/baking timer app; baking/kitchen English copy; Tailwind CSS CDN (`darkMode: class`) for layout utilities only (Flexbox layout; `grid-template-rows: 0fr -> 1fr` permitted for FAQ); BEM throughout

## TOKENS
- light: default on first visit (do NOT auto-follow `prefers-color-scheme` when no `localStorage` choice exists); `--bg-primary: #fff9ee` (never `#ffffff`; `#fefefe` if white needed); `--bg-secondary: #fdf3dc`; `--surface-mint: #cfe3b4`; `--surface-blush: #ffd9e0`; `--primary: #b7d496`; `--secondary: #ffb9c8`; `--text-primary: #3b3226`; `--text-secondary: #7a6b54`; `--text-success: #3e6b2f`; `--text-error: #b3454e`; `--border-default: #e9dcc2`; `--border-error: #b3454e`; `--border-success: #3e6b2f`; `--shadow-sm: 0 2px 6px rgba(120,100,70,.14)`; `--shadow-md: 0 6px 18px rgba(120,100,70,.18)`; `--shadow-clay-raised: 14px 14px 28px rgba(120,100,70,.22), -10px -10px 24px rgba(255,255,255,.9), inset 3px 3px 8px rgba(255,255,255,.55), inset -4px -4px 10px rgba(120,100,70,.12)`; `--shadow-clay-pressed: inset 6px 6px 14px rgba(120,100,70,.22), inset -6px -6px 14px rgba(255,255,255,.7)`; `--glow-mint: 0 0 40px rgba(183,212,150,.55)`; `--glow-pink: 0 0 40px rgba(255,185,200,.55)`; `--text-shadow-soft: 0 2px 0 rgba(255,255,255,.6)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (verify AA); `--bg-primary: #241f17`; `--bg-secondary: #2e2820`; `--text-primary: #fdf3dc`; `--text-secondary: #cbbfa4`; `--primary: #a9cd86`; translucent cream borders; inverted `--shadow-clay-raised`, `--shadow-clay-pressed`, and `--text-shadow-soft`
- shape: `--radius-sm: 12px`; `--radius-md: 20px`; `--radius-lg: 32px`; `--radius-pill: 999px`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `aspect-ratio: 1` on hero timer face and testimonial avatars
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (springy, dough-like); keyframes: `dough-rise` (`scale(1 <-> 1.03)`, 4s ease-in-out infinite), `tick-tock` (360deg rotation, 60s linear infinite), `blob-float` (`translateY(+-10px)`, 6s), `shimmer`, `spin`; disabled/minimized under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (`preconnect`): `--font-display: 'Baloo 2', sans-serif`; `--font-base: 'Nunito', sans-serif`
- scale: subtle `--text-shadow-soft` on display headings only (never sacrifice AA contrast); `font-variant-numeric: tabular-nums` on digital timer readout
- icons: Google Material Symbols (Rounded); glyphs: `timer`, `bakery_dining`, `hourglass_top`, `sync` / `restaurant`, `notifications`, `add_circle`, `trending_up`, `local_fire_department`, `star` (`font-variation-settings: 'FILL' 1`), `progress_activity`, `check_circle`, `error`, `light_mode`, `dark_mode`

## COMPONENT OVERRIDES
- btn: `--radius-pill`, `--shadow-clay-raised`; `.btn--primary` 135deg gradient `#b7d496 -> #cfe3b4`; `.btn--secondary`; `.btn--danger` warm red fill/border defined in both themes; loading swaps icon for rotating `progress_activity`
- card: `--bg-secondary`, `--radius-lg`, `--border-default`, `--shadow-clay-raised`; hover `translateY(-2px)`; `.card--loading` shimmer + `.card--empty` (Material icon + guidance text) defined in CSS
- other: pressed/inset elements (inputs, step badges) use `--shadow-clay-pressed`; **no modal/popup** (out of scope, do not add)

## SECTIONS
- header: sticky translucent clay bar (`backdrop-filter: blur`) below `--z-dropdown`; `timer` + "DOUGH TIME" wordmark, anchor links (Features, How It Works, Testimonials, Pricing, FAQ), sun/moon toggle, compact "Get Started" `.btn--primary`; small screens hide secondary nav links (keep logo, toggle, CTA)
- hero: layered soft radial mint + blush blobs (`blob-float`, `aria-hidden`); left: `h1` "DOUGH TIME", tagline, subcopy, "Start Your First Timer" (`.btn--primary` -> `#pricing`) + "See How It Works" (`.btn--secondary`); right: circular clay timer mock (`aspect-ratio: 1`, gradient ring, `bakery_dining`, rotating `tick-tock` second hand, "00:45" `tabular-nums`, `dough-rise` breathing, `--glow-mint`)
- features: 3 `.card`s (row -> column mobile): "Proof-Perfect Timers" (`hourglass_top`), "Recipe-Synced Reminders" (`sync` / `restaurant`), "Gentle Kitchen Alerts" (`notifications`) in clay icon bubbles + "Learn more" link (tests `:focus-within`)
- how_it_works: 3 steps: "Set It" (`add_circle`), "Let It Rise" (`trending_up`), "Bake On Cue" (`local_fire_department`), numbered clay badges (01/02/03, `--shadow-clay-pressed`) + dashed connector line (hidden on mobile)
- testimonials: 3 `.card`s from home bakers; clay monogram gradient avatars (`aspect-ratio: 1`), name, role, 5 filled `star` icons (`FILL 1`)
- pricing: 3 `.card--tier`s: "Starter Dough" (Free), "Rising Star" (`.card--featured`, "Most Popular" pill, `--shadow-clay-raised` + gradient border + slight desktop scale, `.btn--primary`), "Full Oven" (non-featured `.btn--secondary`)
- faq: 5 real baking/app questions ("Does DOUGH TIME work offline?", "Can I sync timers across devices?", "What happens if my dough overproofs?", "Can I cancel anytime?", +1), independent toggle, `grid-template-rows: 0fr -> 1fr`
- cta: `#cfe3b4 -> #ffd9e0` linear gradient band with `--glow-pink`, "Give every dough its moment", `.input-group` email + "Join the Waitlist" button (loading -> success, `aria-live="polite"`)
- footer: brand blurb, 3 link columns (Product, Company, Support), social Material Symbols (`aria-label`), bottom bar with dynamic JS year copyright + legal links

## DO / DONT
- do: default first visit to Light mode; use `--shadow-clay-raised` on inflated surfaces and `--shadow-clay-pressed` on inputs/step badges; invert clay/text shadows in dark mode; define `.card--loading`, `.card--empty`, and `.btn--danger` in CSS
- dont: add modals/popups, add local favicon/icon files, use `#ffffff` as canvas, or hardcode theme values as Tailwind arbitrary utilities
