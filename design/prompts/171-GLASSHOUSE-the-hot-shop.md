# THEME: GLASSHOUSE - The Hot Shop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital Glassmorphism; artisan glassblowing studio; frosted translucent panels over glowing molten-glass gradient orbs, warm amber glows, soft neumorphic hybrid chips, fluid keyframe motion; Light mode first-visit default
- brand: GLASSHOUSE - the hot shop; authentic glassblowing copy (furnace, blowpipe, gather, marver, annealer, glory hole); clean hand-authored CSS only (no Tailwind, no CDN utilities); Flexbox everywhere (`align-items: center` default; document `flex-start` exceptions); strict BEM (`.hero__title`, `.card--featured`, `.faq-item__panel`, `.btn--primary`)

## TOKENS
- light: `--bg-primary: #e8dcc8` (warm cream; never pure white); `--bg-secondary: #f3ead9` (`#fefefe` only where near-white needed, never `#ffffff`); `--text-primary: #241a12`; `--text-secondary: #5f4f3a` (AA body contrast); `--primary: #ff9d42`; `--primary-strong: #e86a2e`; `--secondary: #a08c6e` (decorative/large-display only, never body text); `--text-on-primary: #0a0705` (AA contrast on amber fills); `--text-success` / `--border-success: #2e6b3f`; `--text-error` / `--border-error: #b3261e`; `--border-default: rgba(36,26,18,0.14)`; `--glass-bg: rgba(254,254,254,0.42)`; `--glass-bg-strong: rgba(254,254,254,0.60)`; `--glass-border: rgba(255,255,255,0.55)`; `--glass-blur: 18px`; `--glow-amber: rgba(255,157,66,0.45)`; `--glow-ember: rgba(232,106,46,0.40)`
- dark: `:root:not(.light)` under `@media (prefers-color-scheme: dark)` + `.dark` (`localStorage` key `glasshouse-theme`): `--bg-primary: #0a0705`; `--bg-secondary: #241a12`; `--text-primary: #e8dcc8`; `--text-secondary: #b5a48b`; `--primary: #ff9d42`; `--primary-strong: #e86a2e`; `--secondary: #a08c6e`; `--text-on-primary: #0a0705`; `--text-success` / `--border-success: #7cc98f`; `--text-error` / `--border-error: #ff9d8a`; `--border-default: rgba(232,220,200,0.16)`; `--glass-bg: rgba(36,26,18,0.50)`; `--glass-bg-strong: rgba(36,26,18,0.68)`; `--glass-border: rgba(232,220,200,0.18)`; `--glass-blur: 18px`; `--glow-amber: rgba(255,157,66,0.35)`; `--glow-ember: rgba(232,106,46,0.45)`
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--shadow-sm`, `--shadow-md`, `--shadow-glow` (`0 0 40px var(--glow-amber)`); `--spacing-gap: 1.5rem`; `--z-header: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; neumorphic hybrid dual shadows (`8px 8px 20px rgba(10,7,5,0.12), -8px -8px 20px rgba(255,255,255,0.7)` light, subtle inset dark)
- motion: `--transition-fast: 150ms`; `--transition-normal: 320ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; required keyframes `orb-float` (18-26s alternate infinite), `pulse-glow`, `shimmer`, `spin`, `fade-up` (IntersectionObserver `.reveal` to `.is-visible`); all motion disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Fraunces', serif` (headlines, numerals); `--font-base: 'Outfit', sans-serif` (body, UI)
- scale: fluid `clamp()` type; gradient headline accent (`linear-gradient(135deg, #ff9d42, #e86a2e)` with `background-clip: text`, solid `--primary-strong` fallback)
- icons: Google Material Symbols Rounded (`.material-symbols-rounded`) exclusively (`light_mode`, `dark_mode`, `menu`, `close`, `progress_activity`, `local_fire_department`, `workspace_premium`, `thermostat`, `format_quote`, `star`, `check`, `expand_more`, `alternate_email`, `public`, `chat_bubble`)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (amber-to-ember gradient, `--text-on-primary`), `.btn--glass`, `.btn--danger`; `--radius-md`, `--transition-fast`; hover `brightness(1.06)` + `translateY(-1px)` + glow; loading uses `progress_activity` + `spin` keyframe with `min-width` lock; `.is-success`/`.is-error` 2s feedback
- card: `.card` / `.glass-panel` (`var(--glass-bg)`, `backdrop-filter: blur(var(--glass-blur)) saturate(140%)`, `1px solid var(--glass-border)`, `--radius-lg`, inset top highlight, `@supports` fallback); `.card--featured` (pseudo-element gradient border, `pulse-glow` badge, stronger glow, `scale(1.03)` at >=768px); `.skeleton` shimmer; 48px Material icon empty-state
- other: 3+ ambient radial-gradient orbs (`#ff9d42`, `#e86a2e`, `#a08c6e`, `filter: blur(70px)`, `orb-float`, inside `overflow: hidden` wrappers); neumorphic hybrid chips on theme toggle, step badges, feature icons; `.input-group` (min-height 48px, `flex-start` exception); conditional booking modal (`rgba(10,7,5,0.55)` + `blur(8px)`)

## SECTIONS
- header: sticky glass bar (`--z-header`), `scroll-padding-top`; GLASSHOUSE wordmark, anchor nav (Features, Process, Pricing, FAQ), neumorphic theme toggle (`glasshouse-theme`); mobile `menu` button opening glass dropdown (`--z-dropdown`)
- hero: full-viewport glass panel over animated orbs; Fraunces `<h1>` with gradient accent span, subcopy, `.btn--primary` "Book the Hot Shop" + `.btn--glass` "See the Process" (smooth-scroll), stats row (e.g., 2,100 deg F furnace, 12 master blowers, 48h annealing), `pulse-glow` badge, scroll cue
- features: 3 glass cards ("The 2,100°F Furnace", "Hands-On Master Guidance", "Annealed to Last") with neumorphic icon chips (`local_fire_department`, `workspace_premium`, `thermostat`), hover lift, `.reveal`
- how_it_works: `01`, `02`, `03` gradient display badges (Gather, Shape, Anneal) connected by pseudo-element line on desktop, stacked on mobile
- testimonials: 3 glass quote cards (`format_quote`, gradient-initial avatars without external images, name + role, five `star` icons + `.sr-only` "Rated 5 out of 5")
- pricing: 3 tiers: "Ember Drop-In" ($75/session, `.btn--glass`), "Studio Member" ($190/mo, `.card--featured` + "Most Popular" badge, `.btn--primary`), "Private Hot Shop" ($520/event, `.btn--glass`); `check` feature lists
- faq: 5-6 questions (experience, age min, closed-toe natural-fiber clothing, 24h annealing pickup, 48h cancellation); single-open `.faq-item` (`grid-template-rows: 0fr` to `1fr`, `expand_more` 180 deg rotation)
- cta: large glowing glass panel, display headline, email `.input-group` ("Get the studio schedule") with full loading/success `aria-live` flow
- footer: dark panel (`#241a12` bg / `#e8dcc8` text even in light mode) with brand blurb, secondary links (About, Classes, Gift Cards, Contact, Privacy, Terms), text + generic Material social links (`alternate_email`, `public`, `chat_bubble`), dynamic copyright year, back-to-top link

## DO / DONT
- do: use pure hand-authored CSS in `style.css` (Tokens, Base/Reset, Layout, Components, Sections, Utilities) and strict BEM; contain all ambient orbs inside `overflow: hidden` wrappers
- dont: never use Tailwind/frameworks, `#ffffff`, raw `#a08c6e` for body text, or amber `#ff9d42`/`#e86a2e` as small text on cream; no inline SVGs, brand social logos, external testimonial images, or lorem ipsum
