# THEME: FitPulse (Fitness Workout App)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s energetic, bold, motivational fitness aesthetic; Playful & Youth category (chunky rounded corners, heavy weights, vibrant red->orange gradients, sticker badges/chips, playful micro-interactions)
- brand: "FitPulse" (consistent throughout); motivational English copy ("Sweat. Track. Transform."); photo placeholders via `https://picsum.photos/seed/<seed>/<width>/<height>` with descriptive `alt`

## TOKENS
- light: `--primary: #E53E3E` (Red); `--secondary: #FF6B00` (Orange); `--accent: #FFC107` (Yellow badges/stars/highlights); `--primary-strong: #C53030` (AA-safe red for body text); `--bg-primary: #F7FAFC` (Light Grey); `--bg-secondary: #fefefe` (near-white cards, overriding source `#FFFFFF`); `--text-primary: #1A1A1A`; `--text-secondary: #4A5568`; `--text-success: #2F855A`; `--text-error: #C53030`; `--border-default: #E2E8F0`; `--border-error: #E53E3E`; `--border-success: #2F855A`; `--gradient-cta: linear-gradient(135deg, #E53E3E 0%, #FF6B00 100%)`
- dark: Mandatory (overriding source light-only) via `@media (prefers-color-scheme: dark)` and `.dark` on `<html>` (class wins); `localStorage` key `fitpulse-theme` + single minimal inline `<head>` FOUC-prevention script allowed; `--bg-primary: #1A1A1A`; `--bg-secondary: #262626`; `--text-primary: #F7FAFC`; `--text-secondary: #A0AEC0`; `--border-default: #383838`; lighter primary/secondary text tints `#F87171` / `#FFA149` on dark; deeper shadows; gradients pop on `#1A1A1A`
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 24px` (pill `999px` allowed for CTAs/badges); `--shadow-sm: 0 2px 6px rgba(0, 0, 0, 0.08)`; `--shadow-md: 0 4px 12px rgba(0, 0, 0, 0.1)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; `.container` max-width ~1200px
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `requestAnimationFrame` counter count-up ~1.6s ease-out; playful icon wiggle on feature-card hover + scroll-reveal `.is-visible` (gated behind `prefers-reduced-motion`; reduced motion keeps <=200ms opacity fades)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Poppins` (400, 500, 600, 700, 800) bound to `--font-base`; clean custom CSS in `style.css` organized with `@layer` (`tokens -> base -> layout -> components -> utilities`), no framework/CDN
- scale: headings 700-800; buttons 600; fluid `clamp()`; white text on `--gradient-cta` only >=16px bold
- icons: Google Material Symbols Rounded; signature glyphs: `light_mode`, `dark_mode`, `menu`, `phone_iphone`, `android`, `fitness_center`, `trending_up`, `restaurant`, `download`, `play_circle`, `insights`, `star`, `check_circle`, `compare_arrows`, `expand_more`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-cta`, white bold text, `--shadow-md`); `.btn--ghost`; `.btn--danger` (distinct in both themes); `.btn--store` (`phone_iphone` / `android` icons + 2-line store labels)
- card: `.card--feature` (icon in gradient-tinted circle, playful icon wiggle on hover); `.card--testimonial` (avatar, name, playful result chip e.g. "Lost 12 kg in 4 months", 5-star `--accent` `star` row + accessible rating text, quote); `.card--step`; `.card--pricing` (featured tier: gradient border or "Most Popular" gradient badge + `--shadow-md` + slight desktop scale)
- other: `.ba-slider` Before/After comparison slider (relative, fixed aspect ratio, `--radius-lg`, `overflow: hidden`, base "before" + clipped "after" via `--ba-pos` default 50% `inset()`/width, no CSS transition while dragging; gradient handle + circular grip `compare_arrows`, "Before"/"After" corner chips; Pointer Events + `setPointerCapture`; keyboard `role="slider"` 0-100, Arrow keys +/-5%, Home/End; 800x1000 distinct-seed picsum images); animated progress counters (`data-target`/`data-suffix`, `IntersectionObserver` once, `rAF` ~1.6s, `aria-hidden="true"` animated number + visually hidden final value); "Create your free account" trial modal (name + email, simulated `setTimeout` async, `--z-modal`); FAQ single-open accordion (`grid-template-rows: 0fr -> 1fr`, `expand_more` rotates 180deg)

## SECTIONS
- header: sticky; logo (Material icon + wordmark), anchor links, theme toggle (`light_mode`/`dark_mode`, `aria-pressed`), compact "Get Started" CTA; mobile `menu` -> `--z-dropdown`
- hero: split flex: left eyebrow chip, `<h1>`, subheadline, `--gradient-cta` "Download Free" + ghost "See How It Works" + 2 `.btn--store` buttons; right `.ba-slider`; stats strip directly below with 4 animated counters (e.g. 500K+ downloads, 1.2M workouts logged, 4.8 app rating, 92% hit their goals)
- features: 3 `.card--feature` cards: Personalized Workout Plans (`fitness_center`), Progress Tracking (`trending_up`), Smart Nutrition (`restaurant`)
- how_it_works: 3 numbered steps (01/02/03): Download & Set Your Goal (`download`), Train with Guided Workouts (`play_circle`), Track & Transform (`insights`); desktop-only decorative `aria-hidden` gradient connector line
- testimonials: 3 `.card--testimonial` cards (1->3 cols >=768px)
- pricing: 3 tiers: Starter (Free), Pro (highlighted "Most Popular"), Elite; `check_circle` feature lists; CTAs open trial modal
- faq: 5-6 questions single-open accordion
- cta: full-bleed `--gradient-cta` section, bold white copy, high-contrast button (near-white surface `#fefefe` with dark text) opening trial modal, 2 `.btn--store` buttons
- footer: dark surface in both themes; brand + tagline, Product / Company / Support columns (with Privacy & Terms), social row as text pill chips (no brand-logo SVGs), newsletter `.input-group` form, copyright with current year

## DO / DONT
- do: use `--primary-strong` (`#C53030`) for red body text on light bg; keep white text on `--gradient-cta` >=16px bold; add `scroll-margin-top` on anchored sections + visible skip link; keep footer dark in both themes
- dont: use Orange `#FF6B00` for body-size text on light bg (fails AA); use `#ffffff`; transition `--ba-pos` while dragging; use brand-logo SVGs or lorem ipsum
