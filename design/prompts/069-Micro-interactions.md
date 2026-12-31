# THEME: Micro-interactions (Glass & Soft UI)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Modern; interactive, tactile, subtle, engaging; Glass & Soft UI with frosted translucent surfaces (`backdrop-filter: blur()`), hairline translucent borders, soft diffuse shadows, generous rounded corners, layered depth over soft ambient gradient orbs; zero harsh edges or flat brutalism.
- brand: Invent a plausible fictional micro-interaction design toolkit or interaction-prototyping SaaS; page must demonstrate its own promise with 50-100ms feedback on every interactive element; realistic English copy only.

## TOKENS
- light: `--bg-primary` soft cool-tinted off-white (`#f3f5fa` range) with pastel gradient orbs behind glass panels; near-white surfaces `#fefefe` (never `#ffffff`); `--glass-bg` translucent (`rgba(255,255,255,0.55)`) with base tint layer under blur for WCAG AA contrast; `--primary` soft accent hue (e.g., indigo/violet), `--primary-hover` & `--primary-active` = 10-20% lightness/saturation shift via `color-mix()` or precomputed tokens; `--secondary` neutral tone for ghost/quiet surfaces; fixed feedback `--text-success: #22C55E`, `--text-error: #EF4444`, `--text-warning: #F59E0B`; `--border-default`, `--border-error`, `--border-success`, `--glass-border` (hairline translucent), `--glass-highlight` (top-edge inner light line).
- dark: `--bg-primary` deep neutral (`#0b0f1a` range) with muted gradient orbs; `--glass-bg` translucent (`rgba(20,25,40,0.45)`) + base tint layer under blur; light text tokens paired with dark backgrounds.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--radius-pill: 999px` (buttons `--radius-pill`, cards/panels `--radius-lg` or `--radius-md`); `--glass-blur: 12-24px`; `--shadow-sm`, `--shadow-md` (soft, diffuse, low-opacity); `--spacing-gap`; `--z-dropdown: 1000`, `--z-modal: 2000`, `--z-toast: 3000`.
- motion: `--transition-fast: 80ms` (50-100ms core hover/press/state timing); `--transition-normal: 200ms` (entrances/reveals only); `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; `--micro-press: scale(0.97)`; `--micro-lift: -2px`; scroll reveals `.is-visible` 150-250ms fade + small translate; feature-detected `navigator.vibrate()` haptics (10ms theme switch, 15ms form submit, 5ms carousel snap); `prefers-reduced-motion: reduce` disables transforms, shakes, orb float, count-ups (render final values), and smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts via `<link>`: `Sora` or `Outfit` (`--font-display`) for headings; `Inter` (`--font-base`) for body.
- scale: fluid `clamp()` sizing for display headline and body copy.
- icons: Google Material Symbols (`Rounded` variant) for every icon (`light_mode`, `dark_mode`, `close`, `check_circle`, `error`, `check`, star, chevron, arrow); testimonial avatars = initials in soft gradient circles; pure CSS orbs/gradients; zero inline SVGs, local icon files, emoji-as-icons, or external raster images.

## COMPONENT OVERRIDES
- btn: `--radius-pill`, min 44x44px; `@media (hover: hover) and (pointer: fine)` hover shifts `--primary` 10-20% + shadow lift in `--transition-fast`; `:active` applies `transform: var(--micro-press)` (~80ms) on all devices; `.is-loading` swaps reserved leading icon slot for CSS spinner preserving exact dimensions; success/error tints surface via `color-mix()` with `--text-success`/`--text-error` at low alpha, swaps icon to `check_circle`/`error` (50-100ms scale-in), auto-reverts ~2s.
- card: glass surface (`--glass-bg`, `backdrop-filter: blur(var(--glass-blur))`, `--glass-border`, `--radius-lg`, `--shadow-sm`); hover-capable devices lift `translateY(var(--micro-lift))`, elevate to `--shadow-md`, brighten border in 50-100ms; `:focus-within` highlights border.
- other: email form runs 600-900ms loading then green check + message + `navigator.vibrate(15)` or invalid error + optional 150ms reduced-motion-gated shake; FAQ accordion animates `grid-template-rows: 0fr -> 1fr` (~200ms) + 90deg chevron rotation (100ms); pricing `role="switch"` slides knob (100ms), crossfades/slides numbers, reveals amber (`#F59E0B`) "Save 20%" chip on yearly; optional modal animates opening/open/loading/success/error/closing states.

## SECTIONS
- header: sticky glass bar (`backdrop-filter` blur + hairline bottom border); logo, nav links (50-100ms color shift + underline grow on hover), theme toggle (`light_mode`/`dark_mode`, 100ms crossfade/rotate + `navigator.vibrate(10)`), CTA button, mobile hamburger morphing to `close` for animated slide-down panel.
- hero: fluid `clamp()` headline, subheadline, primary CTA ("Get started" with arrow nudging 2-4px on hover), ghost CTA ("See how it works" smooth-scrolling to How It Works); interactive demo cluster (press-and-hold button, like button with count increment + pop animation, copy-to-clipboard morphing to check, all with mobile haptics); optional stats row with scroll count-up; 150-250ms staggered entrance.
- features: exactly 3 glass cards; Material Symbol in soft tinted badge (subtle scale/rotate on card hover), title, realistic benefit copy.
- how_it_works: exactly 3 numbered steps (`01`/`02`/`03`) with connecting line (vertical on mobile), icons, short copy, staggered scroll-reveal.
- testimonials: horizontal `scroll-snap` swipe/drag carousel with >= 3 glass cards, 44px prev/next buttons, dots (`aria-current`), keyboard arrows, `navigator.vibrate(5)` on snap; each card has 5-star rating, quote, initials gradient avatar, name, role.
- pricing: Monthly/Yearly toggle + amber "Save 20%" chip; exactly 3 tiers with middle tier visually featured (elevated glow, "Most popular" badge), `check` icon feature lists, per-tier CTAs.
- faq: 5-6 animated accordion items.
- cta: full-width glass panel over gradient orbs, headline, email capture form.
- footer: brand + tagline, 3 link columns (Product, Company, Support), social row (text links or generic Material Symbols), copyright, fade-in smooth back-to-top button.

## DO / DONT
- do: keep hover/press/state feedback within 50-100ms (`--transition-fast: 80ms`); gate hover behind `@media (hover: hover) and (pointer: fine)` and keep `:active` press universal; layer base tint under `--glass-bg` blur for WCAG AA legibility; trigger feature-detected `navigator.vibrate()` alongside visual feedback.
- dont: never use `#ffffff` (use `#fefefe`), abrupt primary hue switches (only 10-20% shift), harsh edges, flat brutalism, inline SVGs, local icons, emoji-as-icons, external raster images, or lorem ipsum.
