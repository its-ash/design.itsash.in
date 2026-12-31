# THEME: Vibrant Educational Flat Design ("SkillSpark")
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Engaging, interactive, clear, structured, energetic; Era 2026+ Dynamic Learning, Playful & Youth category; rounded shapes, sticker-like badges, flat UI with vibrant category color coding and blur-free hard-edged offset shadows
- brand: "SkillSpark" e-learning platform; playful, youth-oriented, encouraging English copy

## TOKENS
- light: default; `--primary: #007BFF` (Electric Blue); `--primary-strong: #0066CC` (darkened blue for white-text buttons >=4.5:1); `--secondary: #FFD700` (Sun Yellow - badges/accents, never white text on yellow); `--accent-green: #2ECC40` (Emerald - borders/progress); `--accent-orange: #FF8C00` (category A); `--accent-purple: #9370DB` (category B); `--accent-pink: #FF00CC` (category C / playful accents); `--bg-primary: #fefefe` (substitutes `#FFFFFF`); `--bg-secondary: #F5F5F5`; `--text-primary: #333333`; `--text-secondary: #555555`; `--text-success: #1F8A3B` (darkened emerald text); `--text-error: #D93025`; `--border-default: #E3E6EA`; `--border-success: #2ECC40`; `--border-error: #D93025`
- dark: `@media (prefers-color-scheme: dark)` + `html.dark` (`localStorage` key `skillspark-theme`, `light_mode`/`dark_mode` toggle); `--primary: #4D9FFF`; `--secondary: #FFDE33`; `--accent-green: #3DDC5A`; `--accent-orange: #FFA340`; `--accent-purple: #B39DFF`; `--accent-pink: #FF5CD9`; `--bg-primary: #141821`; `--bg-secondary: #1E2430`; `--text-primary: #F5F5F5`; `--text-secondary: #B8C0CC`; `--text-success: #4CD96B`; `--text-error: #FF6B5E`; `--border-default: #2C3442`; flat shadows re-derived for dark surfaces
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; flat blur-free offset shadows (overriding source `box-shadow: none` sparingly for hover/elevation): `--shadow-sm: 0 2px 0 0 rgba(51,51,51,0.12)`, `--shadow-md: 4px 4px 0 0 var(--primary)`; crisp `2px solid` borders required (overriding source `border: none`); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 2000`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: ease-in-out`; explicit property transitions only (never `transition: all`); decorative keyframes (floating/pulsing illustration, wiggle/scale, progress fills, staggered IntersectionObserver reveals) wrapped in `@media (prefers-reduced-motion: no-preference)`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` for `Roboto` (400, 500, 700, 900); `--font-base: "Roboto", sans-serif`
- scale: base `16px`, `line-height: 1.6`; weights `700-900` for headings
- icons: Google Material Symbols exclusively (no inline SVGs or local files); compose "animated vector illustrations" from Material Symbols + CSS animations (`school`, `rocket_launch`, `star`, `menu_book`, `psychology`, `lightbulb`, `play_circle`, `bolt`, `emoji_events`, `groups`, `person_add`, `workspace_premium`, `check_circle`, `close`, `expand_more`, `menu`, `light_mode`, `dark_mode`)

## COMPONENT OVERRIDES
- btn: `.btn-primary` (`--primary-strong` fill + bold white text), `.btn-secondary` (`--secondary` fill + `--text-primary`), `.btn-outline`, `.btn-danger`; hover adds brightness shift + `--shadow-sm`
- card: `.course-card-flat` (plus testimonial/pricing cards): `--bg-secondary` or `--bg-primary`, crisp `2px solid` border, `--radius-md`, flat (no blur shadows); hover `translateY(-2px)` + flat offset shadow + playful icon wiggle/scale
- other: required BEM blocks `.course-card-flat`, `.animated-illustration`, `.progress-bar-flat` (fixed top scroll bar in `--primary`, hero 75% demo, step connectors); demo modal (`Watch Demo`, `--z-modal`, 16:9 flat placeholder frame with `play_circle` icon + caption)

## SECTIONS
- header: sticky flex; `school` Material Symbol + "SkillSpark" wordmark, smooth-scroll anchor links, theme toggle (`light_mode`/`dark_mode`), primary CTA "Get Started", mobile `menu` dropdown (`--z-dropdown`)
- hero: 2-column flex (stacks mobile); left: eyebrow (`rocket_launch` + "New: 2026 Interactive Courses"), H1 with sun-yellow marker-highlight ("Learn Fast. Have Fun. **Level Up** Every Day."), subheadline, `.btn-primary` "Start Learning Free" + outline "Watch Demo" (opens modal), trust row (5 `star` icons, "4.9/5 from 12,000+ learners", flat colored initial-circle avatar stack); right: `.animated-illustration` CSS scene of rounded shapes + floating/pulsing Material Symbols (`menu_book`, `psychology`, `lightbulb`, `play_circle`) + animated `.progress-bar-flat` ("Course progress - 75%")
- features: 3 `.course-card-flat` cards with flat colored icon tile, title, 2-3 line copy, "Explore" link: Electric Blue (`bolt`, "Learn by Doing"), Vibrant Orange (`emoji_events`, "Stay Motivated"), Soft Purple (`groups`, "Learn Together")
- how_it_works: 3 steps with numbered flat badges (`1`=Sun Yellow, `2`=Emerald, `3`=Shock Pink), icons (`person_add`->`play_circle`->`workspace_premium`), connecting dashed progress line on desktop, staggered reveal
- testimonials: 3 flat cards; colored initial-circle avatar, 5 filled `star` icons, quote, learner name + role
- pricing: Monthly/Annual toggle (annual shows yellow "Save 20%" badge, `aria-live` price swap); 3 tiers: Starter (Free), Pro (`2px` `--secondary` border, "Most Popular" badge, `.btn-primary`), Team; `check_circle` (green) included / `close` (gray) excluded items; tier CTAs
- faq: 5-6 real questions (certificates, refunds, offline access, canceling, team plans) in `<details>/<summary>` or button `aria-expanded` accordion with rotating `expand_more`
- cta: full-width flat Electric Blue band (bold white text, yellow accents), H2, subcopy, inline email-capture form + confirmation
- footer: `school` logo, tagline, accessible social text links; "Platform", "Company", "Support" link columns; newsletter form; copyright + legal links
- extra: fixed top-of-page `.progress-bar-flat` tracking scroll position

## DO / DONT
- do: use `--primary-strong` (`#0066CC`) for white-text primary buttons and `--text-success` (`#1F8A3B`) for green text; use hard-edged blur-free flat shadows + crisp 2px borders; include `.course-card-flat`, `.animated-illustration`, `.progress-bar-flat` as BEM blocks
- dont: never use `transition: all`; never put white text on `#FFD700` or use `#2ECC40` for light-mode text; never use `#ffffff` (`#fefefe`); no inline SVGs (build vector illustrations from Material Symbols + CSS)
