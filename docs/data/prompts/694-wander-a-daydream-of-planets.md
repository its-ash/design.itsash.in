# THEME: wander. (a daydream of planets)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary cosmic pastel daydream; soft frosted-glass panels, blurred floating CSS planets, gradient nebulas, subtle neumorphic surfaces, slow celestial motion
- brand: `wander.` (always lowercase wordmark); dreamy, wonder-struck English copy; pure CSS visuals only (no image files)

## TOKENS
- light: `:root` default (Light-first spec exception); `--bg-primary: #f6efe7` (warm cream, never `#ffffff`, `#fefefe` if unavoidable); `--bg-secondary: #efe4ef` (lilac mist); `--bg-tertiary: #e3e9f6` (periwinkle haze); accents `--accent-peach: #ffd3b6`, `--accent-pink: #ffc9d9`, `--accent-mint: #c9f0dc`; derived AA tokens `--text-primary: #2f2a45` (ink plum), `--primary: #42386b` (nebula violet), plus `--secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; `--glass-bg`, `--glass-border`, `--blur-amount` (e.g. 16px); dual low-opacity neumorphic shadows (light top-left, plum bottom-right) + diffuse `--shadow-sm`/`--shadow-md` with faint colored glow
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class ("night sky" dark theme); deep space indigo `--bg-primary` / `--bg-secondary` (e.g. `#0f0d1f` / `#17142b`), `#f6efe7`-family pale text, glowing pastel accents, translucent dark glass
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--radius-full: 999px`; `--spacing-gap: 1.5rem`; `--z-header: 40`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; CSS `@layer tokens, base, layout, components, utilities`
- motion: `--transition-fast: 150ms`; `--transition-normal: 400ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)` (floaty ease-out); 3-5 pure `radial-gradient` hero planets blurred statically once via `filter` + transform-only float keyframes (10-20s `alternate`), one with rotated elliptical ring pseudo-element; opacity-only twinkling stars; IntersectionObserver scroll reveals

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-display: 'Fraunces', serif` (400-700, italics for dreamy flourishes & lowercase `wander.` wordmark); `--font-base: 'Outfit', sans-serif` (300-600) for body
- scale: fluid `clamp()` sizing
- icons: Google Material Symbols Rounded (`dark_mode`/`light_mode`, `menu`, `travel_explore`, `nights_stay`, `auto_awesome`, `star`, `check`, `expand_more`, plus footer/feedback glyphs)

## COMPONENT OVERRIDES
- btn: Pill radius (`--radius-full`); `.btn--primary` (deep violet `--primary` + pale text light / pastel + ink dark), `.btn--glass` (translucent + `backdrop-filter`), `.btn--ghost`, `.btn--danger` (distinct in both themes)
- card: Translucent `--glass-bg` + `backdrop-filter: var(--blur-amount)` (`@supports not (backdrop-filter: ...)` opaque-enough rgba + border fallback), 1px `--border-default`, `--radius-lg`, `--shadow-md`; `translateY(-2px)` hover; `.skeleton` shimmer + `.empty-state` fallback defined in CSS
- other: `.input-group` newsletter form (neumorphic inputs must keep visible border + focus ring, async ~1.2s submit -> "Welcome aboard, dreamer." in `aria-live="polite"`); FAQ uses native `<details>/<summary>` glass accordions with rotating Material chevron on `[open]` (not a modal); decorative planet layers `aria-hidden="true"` inside `overflow: hidden` wrappers so interactive focus rings never clip

## SECTIONS
- header: Sticky glass header, Fraunces italic lowercase `wander.` wordmark, anchor nav (Features, How it works, Testimonials, Pricing, FAQ), theme toggle, "Start dreaming" `.btn--primary`; mobile Material menu button -> glass dropdown (`--z-dropdown`)
- hero: Full-viewport; 3-5 floating blurred CSS planets + twinkling stars; dreamy `h1` + subhead; `.btn--primary` ("Begin the journey") + `.btn--glass` ("Explore features"); subtle scroll hint
- features: 3 glass cards (`travel_explore`, `nights_stay`, `auto_awesome`), title, 1-2 sentence copy, hover lift
- how_it_works: 3 steps with numbered glass badges connected by dashed orbit line on desktop (column on mobile, row on desktop), title + text
- testimonials: 3 glass quote cards (`<figure>`/`<blockquote>`/`<figcaption>`), `star` glyphs, glass-circle initials avatar (no photos), name + role
- pricing: 3 tiers; middle tier featured ("most dreamt of" badge, gradient border, elevation, `.btn--primary` vs side `.btn--glass`), name, price + billing period, `check` glyph list
- faq: 5-6 on-brand Q&As as native `<details>/<summary>` glass accordions
- cta: Wide glass panel over gradient nebula; headline + `.input-group` email form + `.btn--primary` submit
- footer: Brand + tagline, 3 link columns (Product, Company, Support), copyright bottom bar, Material Symbols only

## DO / DONT
- do: Blur planets once statically and animate transforms only; provide `@supports not (backdrop-filter)` solid rgba fallbacks; keep `wander.` lowercase
- dont: Never continuously animate `filter`/`blur`; never use modals for FAQ; never use image files or `#ffffff`; never rely on neumorphic embossing without a visible border and focus ring
