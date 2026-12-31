# THEME: NAUTILUS - the drop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital Glassmorphism; bathyscaphe descent through the water column from sunlit misty surface water to abyss floor; translucent frosted-glass porthole cards over layered aquatic gradients with soft teal light-shaft glows
- brand: NAUTILUS ("the drop"); deep-focus product framing (pressure-tested focus, depth controls, silence); original English marketing copy

## TOKENS
- light: default on first visit; `--primary: #4aa0b8` (ocean teal; gradients/glows/large icons/decorative surfaces only, never body text on light bg); `--secondary: #0a3a4a` (deep teal; interactive text); `--bg-primary: #d8e4f0` (surface mist gradient layers, never `#ffffff`; near-white `#fefefe`); `--bg-secondary: rgba(254,254,254,0.45)` (glass); `--text-primary: #0a2028` (abyss navy); `--text-secondary: rgba(10,32,40,0.72)`; `--border-default: rgba(10,32,40,0.12)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` fallback; `--primary: #4aa0b8`; `--secondary: #d8e4f0` (muted); `--bg-primary: #02060c` (abyss black; gradient layers `#02060c` -> `#051820` `#0a3a4a`); `--bg-secondary: rgba(10,58,74,0.35)` (glass); `--text-primary: #d8e4f0`; `--text-secondary: rgba(216,228,240,0.72)`; `--border-default: rgba(216,228,240,0.16)`
- shape: `--glass-blur`; `--glass-border`; `--glow: 0 0 40px rgba(74,160,184,0.35)`; `--gradient-*` tokens for surface-to-depth layers; mandatory `--radius-sm/md/lg`, `--shadow-sm/md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; clean custom CSS in `style.css` (if Tailwind used, `@layer`/`@apply` mapped to vars only)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS filters (`brightness`, `saturate`, `drop-shadow`), transforms, gradients, `-webkit-backdrop-filter` + `backdrop-filter` with `@supports` solid translucent fallback

## TYPOGRAPHY & ICONS
- fonts: `Space Grotesk` (`--font-heading`) + `Inter` (`--font-base`) via Google Fonts `<link>`
- scale: fluid `clamp()` sizing; single gradient-text `<h1>` using palette stops
- icons: Google Material Symbols Rounded; glyphs: `water_drop`, `waves`, `anchor`, `visibility`, `bolt`, `shield`, `check`, `close`, `expand_more`, `format_quote`, `star`, `workspace_premium`, `arrow_downward`, `arrow_upward`, `arrow_forward`, `light_mode`, `dark_mode`, `person`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--glass`, optional `.btn--danger` if introduced; hover intensifies `--glow` + brightness/shadow shift; `:active` `scale(0.97)`; loading spins `progress_activity`
- card: glass panel (`--bg-secondary`, `--glass-border`, `backdrop-filter: var(--glass-blur)`, `--radius-lg`, `--shadow-md`); hover lifts `translateY(-2px)` + glow shift; `.card--skeleton` shimmer; `.card--empty`
- other: decorative orbs/bubbles via `::before`/`::after` (`aria-hidden="true"`); initials avatars in gradient circles; `<details>`/`<summary>` or `button`+region FAQ with rotating `expand_more`; no modal

## SECTIONS
- header: fixed slim translucent glass bar with backdrop blur; "NAUTILUS" + `water_drop`, section anchors, theme toggle (`light_mode`/`dark_mode`)
- hero: surface zone misty `#d8e4f0` gradient + teal glow orbs; kicker, gradient-text `<h1>`, subcopy, primary "Begin the Descent" + glass ghost CTA to Features, 3 floating glass stat pills, animated `arrow_downward` scroll cue (`aria-hidden`)
- features: 3 glass cards with glowing icon chips (`waves`, `anchor`, `visibility`), title, deep-focus copy; lift + glow on hover; stack below `768px`
- how_it_works: 3 numbered steps ("01 / 02 / 03") in glass circles with connecting descent line (surface check -> ballast release -> full descent); column on mobile
- testimonials: 3 glass cards; `format_quote`, quote, gradient-circle initials avatar, name, role, 5 `star` icons (`aria-label="Rated 5 out of 5"`)
- pricing: 3 tiers: "Shallows" (free), "Midwater" (featured: glow border, `workspace_premium` "Most Popular" badge, primary btn), "Abyss" (premium, glass btn); `check` feature lists
- faq: 5 product Q&A items in accordion
- cta: full-width glass panel with strong teal glow; headline, copy, `.input-group` email capture ("Get your invite") with loading -> `role="status"` success feedback
- footer: abyss zone darkest surface; Light mode uses dark teal panel (`#0a2028`/`#0a3a4a`) with `#d8e4f0` text; brand + tagline, 2-3 link columns, social icons, copyright, "Back to surface" (`arrow_upward`)

## DO / DONT
- do: default Light on first visit while supporting `.dark` + `prefers-color-scheme` + `localStorage`; increase glass surface opacity until AA contrast passes
- dont: use `#4aa0b8` for body text on light backgrounds; use `#ffffff`; add a modal or external raster images
