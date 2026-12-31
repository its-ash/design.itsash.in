# THEME: LECTURE 3 - on Pendulums
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful & Youth, 2020s Contemporary; interactive chalkboard physics lecture landing page; energetic, rounded, springy micro-interactions (never childish or cluttered); neumorphism + chalkboard-green gradients + handwritten chalk annotations (equations, arrows, doodles).
- brand: "LECTURE 3 - on Pendulums"; playful, youthful English voice (physics class students actually want to attend); real, complete copy only.

## TOKENS
- light: default primary mode; `--primary: #20301f` (deep chalkboard green: primary buttons, headings, brand); `--primary-deep: #26381f` (gradient partner, hover depth); `--secondary: #7a5a34` (chalk-tray brown: accents, icons, badges); `--secondary-deep: #6a4a2a` (darker brown, muted text); `--bg-primary: #e8ecd8` (pale chalk cream page bg); `--bg-secondary: #f0f4e8` (cards/surfaces); `--text-primary: #20301f`; `--text-secondary: #6a4a2a`; near-white `#fefefe`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` (>= 4.5:1 WCAG contrast).
- dark: `--bg-primary: #141f12`; `--bg-secondary: #20301f`; `--text-primary: #e8ecd8`; `--text-secondary: #cbbf9a`; `--secondary: #a8825a` (lightened for contrast); `--shadow-neu` and `--shadow-neu-inset` recalculated for dark surfaces; WCAG-compliant semantic status/border tokens.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--spacing-gap`, `--shadow-sm`, `--shadow-md`; `--shadow-neu` (light: `8px 8px 16px rgba(32,48,31,.18), -8px -8px 16px rgba(254,254,254,.85)`); `--shadow-neu-inset` (pressed states, circular icon wells); `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--swing-angle` and `--swing-duration` driving `.pendulum` `@keyframes` (`rotate()` around `transform-origin: top center`, `ease-in-out`); gentle keyframe drift on hero `Caveat` equations; `prefers-reduced-motion` disables pendulum swing and equation drift.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: Fredoka` (headings/display); `--font-base: Nunito` (body); `--font-chalk: Caveat` (chalk equations, handwritten notes); loaded via Google Fonts `<link>`.
- scale: fluid `clamp()` type sizing; generous whitespace, rounded geometry.
- icons: Google Material Symbols Rounded via `<link>` ligatures (`pendulum`, `science`, `tune`, `emoji_events`, `play_circle`, `school`, `star`, `check`, `close`, `menu`, `expand_more`, `dark_mode`, `light_mode`, `arrow_forward`, `send`); zero inline SVGs, local icon files, or emoji-as-icons.

## COMPONENT OVERRIDES
- btn: `.btn--primary` chalkboard-green gradient (`--primary` to `--primary-deep`); `.btn--secondary` neumorphic; `.btn--ghost`; `.btn--danger` visually distinct in both light and dark modes; active `scale(0.97)`.
- card: `--bg-secondary` surface, subtle border, `--shadow-neu` dual shadow; hover `translateY(-2px)` + shadow shift.
- other: `.pendulum` CSS-only frame + string + bob, click/keyboard push cycles `.is-swinging` -> `.is-brisk` -> `.is-wild` with `aria-live="polite"` push counter; lesson preview modal (chalkboard panel, `Caveat` annotations, mini `.pendulum`, lesson bullets, "Next lesson" switcher, CTA closing modal & scrolling to Pricing); Monthly/Annual billing toggle (`aria-pressed`, transitioned price swap, annual savings badge); `<details>`/`<summary>` FAQ accordion rotating `expand_more`; Final CTA `.input-group` triggering loading -> success button feedback + auto-dismissing `aria-live` toast (`--z-toast`).

## SECTIONS
- header: sticky; `pendulum` symbol + wordmark, anchor nav (`Features`, `How It Works`, `Testimonials`, `Pricing`, `FAQ`), theme toggle, mobile `menu` hamburger dropdown (`--z-dropdown`); subtle shadow on scroll.
- hero: 2-col flex (stacks on mobile); left: chalk badge `"LECTURE 3 - INTERACTIVE PHYSICS"`, headline (`"Physics class just got its swing back."`), subcopy, `"Start Swinging"` CTA (scrolls to Pricing) + `"Watch a Lesson"` CTA (opens modal); right: chalkboard-green gradient panel hosting interactive neumorphic `.pendulum` rig, push counter, and floating `Caveat` equations (`T = 2π√(L/g)`).
- features: 3 neumorphic cards with circular `--shadow-neu-inset` icon wells, playful titles, 2-line descriptions: `"Real Physics, Zero Naps"` (`science`), `"Tweak Every Variable"` (`tune`), `"Level Up Your Lectures"` (`emoji_events`).
- how_it_works: 3-step stepper (horizontal desktop, vertical mobile); Steps `01`/`02`/`03` (`play_circle` -> `tune` -> `school`) connected by dashed chalk-style CSS border line; `"Pick your pendulum"` -> `"Run the experiments"` -> `"Ace the lecture."`
- testimonials: 3 neumorphic cards; 5 `star` icons row, playful quote, neumorphic initials avatar circle (no external images), name + student/teacher role.
- pricing: 3 tiers wired to Monthly/Annual toggle with `check` feature lists & CTAs: `Student` (free), `Lab Pass` (featured: `"Most Popular"` chalk badge, chalkboard-green gradient fill, light text, elevated scale, inverted button), `Classroom` (schools).
- faq: 5-6 `<details>`/`<summary>` items (what it is, who it's for, devices, curriculum fit, free tier, cancellation).
- cta: full-width chalkboard-green gradient band with light text, playful headline, email `.input-group` signup with validation, loading/success states, and `aria-live` toast.
- footer: `Product`/`Company`/`Support` columns (About, Chalk Notes, Careers, Contact, Help Center, Privacy, Terms), Material Symbol social links, copyright line, small pendulum motif.

## DO / DONT
- do: keep Light mode as first-visit default while supporting Dark mode; strictly pair light surfaces with dark text and dark/chalkboard-green surfaces with light text (>= 4.5:1); use `#fefefe` for near-white; scope JS strictly to theme toggle, pendulum push class-swapping, modal + focus trap, form validation + toast, billing toggle, and mobile nav.
- dont: never use `#ffffff` pure white; never use inline SVGs, local icon files, or emoji-as-icons; never use lorem ipsum or placeholders beyond unspecified footer external `#` links; never communicate interactive state by color alone.
