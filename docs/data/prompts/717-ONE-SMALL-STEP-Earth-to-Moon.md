# THEME: ONE SMALL STEP - Earth to Moon
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary space/cosmic; scroll-driven Earth-to-Moon ascent from dawn silver through deeper sky/space gradients to pale moonlit glow; glassmorphism panels, mission-control green accents, pure-CSS celestial bodies
- brand: ONE SMALL STEP ("One small step for you. One giant leap for what's next."); concise English mission-control copy; Light primary on first visit unless OS prefers dark, Dark is deep-space `#04060f` showcase; hand-authored CSS in `@layer base, components, utilities` + BEM exclusively (`block__element--modifier`), no external CSS framework

## TOKENS
- light: `--primary:#2f7d5b; --secondary:#2e6f8f; --primary-strong:#3a8f66; --bg-primary:#dfe4f2; --bg-secondary:#fefefe; --text-primary:#04060f; --text-secondary:rgba(4,6,15,0.66); --text-success:#23704d; --border-success:#23704d; --text-error:#b3261e; --border-error:#b3261e; --border-default:rgba(4,6,15,0.12)`; palette accent `#357a5a`
- dark: `--bg-primary:#04060f; --bg-secondary:#0b1020; --text-primary:#dfe4f2; --text-secondary:rgba(223,228,242,0.72); --primary:#3a8f66; --secondary` brightened for >=4.5:1; `--text-success:#4cc08a; --text-error:#f28b82; --border-default:rgba(223,228,242,0.16)`
- shape: `--radius-sm:8px; --radius-md:14px; --radius-lg:24px; --shadow-sm; --shadow-md; --shadow-glow:0 0 32px rgba(47,125,91,0.35)` (stronger in dark); `--glass-bg; --glass-border; --blur-strength:16px`; `--spacing-gap:1.5rem; --spacing-section:clamp(4rem, 10vw, 7.5rem)`; `--z-header:50; --z-dropdown:100; --z-modal:200; --z-toast:300`
- motion: `--transition-fast:150ms; --transition-normal:300ms; --ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; keyframes `float`, `twinkle`, `reveal` (opacity 0->1, translateY 24px->0, staggered `transition-delay`), `shimmer`, `spin`, `pulse-glow`, `bounce`; desktop-only `background-attachment: fixed` parallax allowed (off on touch & reduced motion)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`: `Space Grotesk` -> `--font-display`; `Inter` -> `--font-base`; `Space Mono` -> `--font-mono` (telemetry eyebrows, labels, mission badges)
- scale: fluid `clamp()` typography & section padding, `min()`/`max()` containers; H1 in `--font-display`; mono telemetry microcopy in `--font-mono`
- icons: Google Material Symbols (Rounded) exclusively (`rocket_launch`, `light_mode`, `dark_mode`, `menu`, `close`, `expand_more`, `explore`, `health_and_safety`, `eco`, `fact_check`, `local_fire_department`, `flag`, `format_quote`, `star`, `check_circle`, `error`, `progress_activity`); zero inline SVGs

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary` (`--primary` fill, `#fefefe` text), `.btn--secondary`, `.btn--ghost`, `.btn--danger`; hover brightness lift + `--shadow-glow`; `.btn--loading` spins `progress_activity` or border spinner
- card: `--bg-secondary` (light) / translucent `--glass-bg` (dark & glass panels), `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; `.card--glass` uses `backdrop-filter: blur(var(--blur-strength)) saturate(140%)` + `@supports not (backdrop-filter)` opaque fallback; hover `translateY(-2px)` + `--shadow-glow`
- other: `.field`/`.field__input`/`.field__error` (reserves height, `check_circle`/`error` icons); mobile nav drawer enforces modal rules (`role="dialog"`, `aria-modal="true"`, blurred backdrop `--z-modal`, glass slide-in, focus trap, body scroll lock)

## SECTIONS
- header: sticky glass; `rocket_launch` + "ONE SMALL STEP" wordmark, anchor nav (Features, Flight Plan, Testimonials, Pricing, FAQ), theme toggle (`localStorage` key `os-theme`, `light_mode`/`dark_mode`), compact "Board Now" `.btn--primary`, mobile hamburger (`menu`/`close`)
- extra: fixed 3px top mission progress bar (`#2f7d5b` -> `#2e6f8f` gradient), `role="progressbar"`, `aria-valuenow` updated via `requestAnimationFrame`
- hero: `min-height: 100svh`; pure-CSS `aria-hidden="true"` scene: layered radial/box-shadow starfield with `twinkle`, bottom-left Earth (`#2e6f8f`->`#2f7d5b` radial-gradients + atmospheric `box-shadow`), upper-right Moon (`#dfe4f2`, crater radial-gradients, `aspect-ratio: 1`, `float`); mono eyebrow "MISSION LOG - T-MINUS 00:00:10" + pulsing green dot; H1; subcopy; "Launch the Journey" (`rocket_launch`) + "View the Flight Plan" CTAs; "BEGIN ASCENT" + bouncing `expand_more` cue
- features: "Flight Systems" - 3 `.card--glass` cards (row -> col): Trajectory Guidance (`explore`), Redundant Life Support (`health_and_safety`), Eco-Propulsion (`eco`) with glowing gradient icon badges
- how_it_works: "The Flight Plan" - 3 steps (`01 Preflight` `fact_check`, `02 Ignition` `local_fire_department`, `03 Touchdown` `flag`) with mono step numbers, dashed gradient connector (horizontal desktop, vertical mobile), staggered reveal
- testimonials: "Words from Orbit" - 3 glass cards with `format_quote`, quote, CSS-gradient initials avatar, name + role, 5 filled `star` icons + visually-hidden "Rated 5 out of 5 stars"
- pricing: "Choose Your Orbit" - Flyby (Free), Orbit ($29/mo, featured), Colony (Custom); Orbit gets green->blue gradient border, "Most Popular" badge, desktop scale-up, `--shadow-glow`; `check_circle` feature lists
- faq: "Mission Briefing" - 5-6 native `<details class="faq-item">`/`<summary>` items with 180deg rotating `expand_more`, `grid-template-rows: 0fr -> 1fr`, optional JS single-open
- cta: "Lunar Approach" - large glass panel over pale moonlit `#dfe4f2` radial glow, H2 "Your countdown starts now.", inline flex email form -> loading -> "You're on the manifest." or error
- footer: wordmark + blurb, secondary columns (Company: About, Mission Log, Careers, Press Kit; Resources: Flight Manual, Launch Calendar, System Status; Legal: Privacy, Terms, Cookies), social links, © year, "Made on Earth.", "Back to top"

## DO / DONT
- do: transition section backgrounds along Earth->Moon journey (dawn silver -> cool blue -> pale moonlight in light; deeper `#04060f` + denser stars/glows in dark); provide `@supports not (backdrop-filter)` fallback; disable float, twinkle, parallax, smooth-scroll, reveal-translate under `prefers-reduced-motion`
- dont: use `#ffffff`, external CSS frameworks, inline SVGs, or "TBD"/placeholder copy
