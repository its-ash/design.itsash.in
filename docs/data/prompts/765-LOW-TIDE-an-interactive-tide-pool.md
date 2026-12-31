# THEME: LOW TIDE
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary; calm, curious, organic; gazing into a sunlit tide pool where translucent glass panels drift over soft seafoam gradient water and receding-tide reveals; Light mode primary, Dark mode mandatory ("tide at night")
- brand: "LOW TIDE", a tide-forecasting and intertidal nature product; original English coastal/tide-pool copy; no external APIs

## TOKENS
- light: default primary mode; `--bg-primary: #d8e8e4` (Seafoam Mist, never pure white); `--bg-secondary: #fefefe`; `--text-primary: #20323a` (Deep Current); `--text-secondary: #4a6568` (derived AA body text; Sage Surf `#7a9a94` fails AA on light body text so restrict `#7a9a94` to decorative/large text, icons, borders); `--primary: #20323a`; `--text-on-primary: #d8e8e4`; `--secondary: #9ab8b4` (Eucalyptus); `--accent: #7a9a94`; `--glass-bg: rgba(254,254,254,0.42)`; `--glass-border: rgba(32,50,58,0.12)`; `--border-default: rgba(32,50,58,0.16)`; `--text-success`/`--border-success: #2f7d5f`; `--text-error`/`--border-error: #b3402e` (supporting palette: Pale Lagoon `#cfe8e0`, Sea Glass `#a8c4be`)
- dark: `@media (prefers-color-scheme: dark)` and `.dark` on `<html>` (`localStorage` persisted, fallback `prefers-color-scheme`); `--bg-primary: #14262e`; `--bg-secondary: #1b3038`; `--text-primary: #d8e8e4`; `--text-secondary: #a8c4be`; `--primary: #d8e8e4`; `--text-on-primary: #20323a`; `--secondary: #7a9a94`; `--accent: #9ab8b4`; `--glass-bg: rgba(20,38,46,0.55)`; `--glass-border: rgba(216,232,228,0.14)`; `--border-default: rgba(216,232,228,0.16)`; `--text-success`/`--border-success: #7ecfa8`; `--text-error`/`--border-error: #ff9b8a`
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 22px`; `--shadow-sm`/`--shadow-md` (teal-tinted in light, deep black in dark); `--spacing-gap: 1.5rem`; `--glass-blur: 14px`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`; clean custom CSS in `style.css` (recommended) or Tailwind CDN mapped to vars; `@supports not (backdrop-filter: blur(1px))` higher-opacity `rgba` fallback
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; slow-drifting radial gradient blobs + gentle bobbing drift; `prefers-reduced-motion` disables drifting blobs, parallax, and scale effects (retains simple opacity fades)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect` + `display=swap`: Fraunces (`--font-display`) + Inter (`--font-base`)
- scale: fluid `clamp()` typography (breakpoints ~640/768/1024px); subtle light `text-shadow` on glass panel headings only
- icons: Google Material Symbols (Rounded) (`font-variation-settings` weight/fill); glyphs: `waves`, `explore`, `thermostat`, `schedule`, `route`, `edit_note`, `check_circle`, `expand_more`, `dark_mode`, `light_mode`, `menu`, `close`, `progress_activity`, `alternate_email`, `public`, `rss_feed`, `star`

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-md`); `.btn-primary`, `.btn-secondary`, `.btn-glass`; `.btn-danger` distinct in both themes; `.is-loading` uses spinning `progress_activity` or CSS spinner
- card: `.card` / `.glass-panel` with `--glass-bg`, `backdrop-filter: blur(var(--glass-blur))`, 1px `--glass-border`, `--radius-lg`, `--shadow-sm`, padding `var(--spacing-gap)`; hover `translateY(-2px)` + `--shadow-md` + subtle ripple-ring `::after`; `.card--skeleton` shimmer; `.card--empty` fallback
- other: Waitlist Modal (`role="dialog"`, `aria-modal="true"`, `--z-modal`, tinted blurred backdrop, opening/open/loading/success/closing states, `close` btn, focus trap + scroll lock); `.input-group` inside modal; BEM naming (`block__element--modifier`) + `data-*` JS hooks; if any photo genuinely needed, only `https://picsum.photos/seed/<seed>/<w>/<h>` (prefer CSS gradients/glass/type)

## SECTIONS
- header: sticky blurred glass nav (gains shadow/elevation on scroll); `waves` icon + "LOW TIDE"; anchors (`#features`, `#how`, `#testimonials`, `#pricing`, `#faq`); theme toggle (`dark_mode`/`light_mode`); "Join the waitlist" CTA opening modal; mobile `menu` button (`aria-expanded`) -> glass dropdown (`--z-dropdown`)
- hero: layered gradient tide-pool bg + CSS-only slow-drifting radial blobs; central glass panel: eyebrow "KNOW THE TIDE", `h1` ("The tide goes out. The wonder comes in."), subcopy, primary "Explore the pools" -> `#features`, secondary "Join the waitlist" -> modal; below: tide-strip of 3 glass stat chips with Material icons ("Next low tide 4:32 PM", "Water 14°C", "Swell 0.6 m", optional simulated JS countdown)
- features: `#features` heading + intro; 3 glass cards (mobile stacked): Live Tide Charts (`waves`), Pool Discovery Maps (`explore`), Marine Weather, Decoded (`thermostat`); hover lift + ripple-ring
- how_it_works: `#how` 3 numbered steps with badge, icon, copy: 1. Check the tide window (`schedule`), 2. Chart your pool walk (`route`), 3. Log what you find (`edit_note`); horizontal desktop row with CSS connector line, vertical mobile stack
- testimonials: `#testimonials` 3 cards; quote icon, review copy, 5 `star` rating (`aria-label="Rated 5 out of 5"`), CSS gradient-circle initials avatar, name + role (marine biologist, school teacher, lifelong beachcomber)
- pricing: `#pricing` Monthly/Yearly billing toggle (`aria-pressed`, yearly "save ~17%", `--transition-fast` price cross-fade); 3 equal-height tiers: Driftwood (Free, ghost "Start free"), Tide Pooler ($9/mo / $90/yr, "Most popular" badge, accent border, slight scale, `--shadow-md`, primary "Go Pro"), Reef Crew ($24/mo / $240/yr, "Contact us"); `check_circle` feature lists
- faq: `#faq` 6 Q&A items (data sources, offline coverage, low-tide notifications, family plans, cancellation, accessibility); `<button aria-expanded>` + panel, CSS `grid-template-rows: 0fr` to `1fr`, rotating `expand_more`, one panel open at a time
- cta: full-width glass panel over deep gradient band; `h2` ("The tide waits for no one - but it'll tell you when to come back."), copy, primary "Join the waitlist" button -> modal, microcopy "No spam - one quiet note when we launch."
- footer: brand block (logo, one-liner, generic social Material Symbols `alternate_email`, `public`, `rss_feed` with `aria-label`s), secondary columns (Product, Company, Support, `flex-start` exception), bottom bar "© 2025 LOW TIDE" + "Built for the intertidal curious."

## DO / DONT
- do: restrict `#7a9a94` on light backgrounds to decorative/large text, icons, and borders while using `#4a6568` for body copy; use `data-*` hooks for JS and BEM for CSS; verify >=4.5:1 text and >=3:1 border contrast in both modes
- dont: use `#7a9a94` for small light-mode body text, `--primary` text on `--primary` bg, pure white bg, brand-logo SVGs, external APIs, or mixed naming conventions
