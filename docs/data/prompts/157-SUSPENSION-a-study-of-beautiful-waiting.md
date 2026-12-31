# THEME: SUSPENSION - A Study of Beautiful Waiting
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary; Art & Illustration; calm, gallery-like, precise, warm; reframes loaders, spinners, and waiting states as sculpture and deliberate pause; keywords: fluid, spinner, loader, interactive, animated, gradient
- brand: "SUSPENSION" / "a study of beautiful waiting"; gallery-critique English copy ("a study", "N° 01", "chapters", "the wait"); present as numbered study with chapters, not a SaaS product

## TOKENS
- light: default presentation; `--primary: #ff7a3d` (vivid orange); `--secondary: #ffb43d` (amber); `--bg-primary: #f5f5f7` (soft cool off-white, never `#ffffff`); `--bg-secondary: #fefefe` (card surfaces); `--text-primary: #17181c` (ink black); `--text-secondary: #6a6d78` (muted gray); `--text-success: #2f9e68`; `--text-error: #e5484d`; `--border-default: #c9cbd4` (cool gray-blue); `--border-error: #e5484d`; `--border-success: #2f9e68`; `--gradient-brand: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%)`
- dark: secondary mandatory (`.dark` + `@media (prefers-color-scheme: dark)` scoped to `:root:not(.light)`); `--bg-primary: #101116`; `--bg-secondary: #17181c`; `--text-primary: #f2f2f4`; `--text-secondary: #c9cbd4`; `--border-default: #2b2d36`; `--shadow-sm: 0 2px 8px rgba(0,0,0,.4)`; `--shadow-md: 0 12px 32px rgba(0,0,0,.55)`; `localStorage` key `suspension-theme`
- shape: `--radius-sm: 8px`; `--radius-md: 18px`; `--radius-lg: 32px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(23, 24, 28, 0.06)`; `--shadow-md: 0 12px 32px rgba(23, 24, 28, 0.12)`; `--spacing-gap: clamp(1rem, 2vw, 1.5rem)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 320ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)` (floaty, suspended feel); keyframes: `spin`, `float` (gentle translateY), `breathe` (scale 1->1.04 + opacity), `gradient-drift` (`background-position` shift), `shimmer`, `fade-up` (IntersectionObserver reveal scoped under `.js-reveal` on `<html>`), `pulse-dots`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Space Grotesk', sans-serif`; `--font-base: 'Inter', sans-serif` (Google Fonts)
- scale: fluid `clamp()` sizing; gradient headline accent uses `background-clip: text` + `-webkit-text-fill-color: transparent` with solid `--text-primary` fallback
- icons: Google Material Symbols Rounded (`material-symbols-rounded`); glyphs: `dark_mode`, `light_mode`, `menu`, `close`, `hourglass_top`, `orbit`, `blur_on`, `format_quote`, `check_circle`, `error`, `expand_more`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `--radius-pill`; `.btn--primary` uses `--gradient-brand` fill with ink `#17181c` text (never white-on-orange); `.btn--ghost` transparent + bordered; `.btn--danger` distinct error styling in both themes; `.is-loading` overlays rotating `conic-gradient` ring or `progress_activity` without changing width/height
- card: `--radius-lg`, `--bg-secondary`, 1px `--border-default`, `--shadow-sm`; hover `translateY(-2px)` ("suspends") + `--shadow-md` + border shift toward `--primary` at low alpha
- other: `.spinner` (sm/md/lg/xl) built from `conic-gradient` ring masked with `mask: radial-gradient(farthest-side, transparent 60%, #000 61%)` + `.spinner--orbit` suspended orbiting dot; `.loader-dots` 3 staggered pulsing dots; `.input-group` focus ring `0 0 0 3px` primary at 25% alpha; modal "Study N° 07 - Perpetual Motion" (`rgba(16,17,22,0.6)` + `backdrop-filter: blur`, scale `0.96` open/close, large CSS spinner artwork); Tailwind for structural layout utilities only + BEM naming

## SECTIONS
- header: sticky translucent (`backdrop-filter: blur` + semi-transparent `--bg-primary`); Space Grotesk "SUSPENSION" wordmark + small perpetual `.spinner` logo mark; anchors (The Study / Process / Voices / Pricing / FAQ); theme toggle; compact `.btn--primary` "Join the wait."; mobile `menu` dropdown
- hero: min-height 100vh, flex row -> col mobile; left: kicker ("An interactive study in patience"), `h1` "The art of waiting, made visible." (1 gradient-clipped accent word), copy, `.btn--primary` "Begin the study" (scrolls to Features) + `.btn--ghost` "Watch it spin" (opens modal); right: Suspension Spinner centerpiece (concentric `conic-gradient` rings at 20s/32s/48s + orbiting suspended dot + blurred breathing gradient orbs at 8-12% opacity); soft `--primary`/`--secondary` radial washes; bottom scroll cue (mini spinner + "scroll")
- features: eyebrow + `h2` + lede; 3 `.card`s: "The Pause" (`hourglass_top`), "The Orbit" (`orbit`), "The Drift" (`blur_on`) with gradient-tinted icon tiles, 2-3 lines copy, staggered `fade-up`
- how_it_works: 3 steps (01 Observe / 02 Enter / 03 Linger); large gradient numerals (optional slow `spin` accent) + short copy connected by gradient rule (horizontal desktop, vertical with connector line mobile)
- testimonials: 3 quote `.card`s with `format_quote` icon, critic-voice quotes, author name, role, gradient monogram initials circle (no external images)
- pricing: 3 tiers: "Observer" (Free), "Collector" (featured middle: gradient border, "Most awaited" badge, slight elevation/scale desktop), "Patron"; `check_circle` feature lists; CTA click demonstrates loading spinner state then `aria-live` success feedback
- faq: 5-item button accordion (`aria-expanded`/`aria-controls`), CSS `grid-template-rows: 0fr -> 1fr` transition, rotating `expand_more` chevron
- cta: full-width panel with animated drifting `--gradient-brand` background, `--radius-lg`, ink `#17181c` text; `h2` "Stay in the wait.", copy, email `.input-group` + `.btn--primary` "Hold my place"; submit validates -> ~1.2s spinner loading climax -> check icon + "You're in. We'll be with you shortly."
- footer: ink-dark `#101116` background with light text in both themes; wordmark + tagline "a study of beautiful waiting"; 3 columns (Study: About / Exhibitions / Press; Support: Contact / FAQ / Accessibility; Legal: Privacy / Terms); Material Symbol social icons; dynamic copyright year; tiny perpetual spinner signature; gradient hover underlines

## DO / DONT
- do: enforce `#17181c` ink text on `#ff7a3d`/`#ffb43d` gradient buttons and CTA banner; pause decorative orbs/spinners under `prefers-reduced-motion` (keep subtle opacity pulse on functional loaders); justify `align-items: center` flex exceptions with CSS comments
- dont: white text on orange/amber gradient; pure `#ffffff` background; external images or inline SVGs; lorem ipsum; SaaS product framing
