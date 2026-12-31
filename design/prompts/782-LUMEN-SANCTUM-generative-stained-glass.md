# THEME: LUMEN SANCTUM
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s digital glassmorphism reimagined as leaded cathedral glass; stained, luminous parchment light, gilded amber accents, ink-dark depth, slow perpetual "living light" motion.
- brand: LUMEN SANCTUM; generative stained-glass art studio (algorithmic cathedral-style artwork tool); reverent, luminous, precise English copy; CSS-only glass and light visuals (no images or SVGs).

## TOKENS
- light: Canonical palette `#14121a` (cathedral ink), `#d8d0c0` (bone parchment), `#e8d8b0` (gilded amber), `#7a7060` (stone taupe), `#3a3630` (olive shadow), `#5a5448` (umber). Tokens: `--primary: #14121a`; `--secondary: #e8d8b0`; `--bg-primary: #ece7da` (parchment, never `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary: #d8d0c0`; `--bg-glass: rgba(216, 208, 192, 0.55)`; `--text-primary: #14121a`; `--text-secondary: #5a5448`; `--text-success: #2e6b4f`; `--text-error: #8a2b2b`; `--border-default: rgba(58, 54, 48, 0.25)`; `--border-success` / `--border-error` derived; soft tinted glass shadows (`rgba(20, 18, 26, 0.12)`) + subtle inset rim highlight. Light is primary mode; Dark mandatory.
- dark: `.dark` on `<html>` + `color-scheme` per theme; `--bg-primary: #14121a`; `--bg-secondary: #3a3630`; `--bg-glass: rgba(58, 54, 48, 0.45)`; `--primary: #d8d0c0`; `--secondary: #e8d8b0`; `--text-primary: #d8d0c0`; `--text-secondary: rgba(216, 208, 192, 0.72)`; `--text-success: #7bc79a`; `--text-error: #e58a8a`; `--border-default: rgba(216, 208, 192, 0.22)`; deeper shadows. `localStorage` key: `lumen-sanctum-theme` (fallback to `prefers-color-scheme`, else Light).
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--spacing-gap`; `--z-header: 900`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`. Ambient stained-glass keyframes slow (20-60s cycles): panes drift/rotate + gentle `filter: hue-rotate(0deg -> 40deg)`; 1-2 large blurred (`30px-80px`) amber/bone light orbs drift behind glass panels. `prefers-reduced-motion: reduce` disables transforms, keyframe animations, and smooth scrolling (opacity-only allowed).

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` only; `--font-display: 'Cinzel', serif` (600/700); `--font-base: 'Outfit', sans-serif` (300-600).
- scale: Fluid `clamp()`; Hero `h1` ~`clamp(2.5rem, 6vw, 4.5rem)`. Hand-written BEM custom CSS in `style.css` with comment section banners.
- icons: Material Symbols Rounded (`<span class="material-symbols-rounded">icon_name</span>`); sun/moon toggle, checks, rotating chevron, social glyphs, rotating spinner or CSS border spinner.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (gilded amber `#e8d8b0` fill with ink `#14121a` text), `.btn--ghost` (glass panel with token border), `.btn--danger` (visually distinct in both themes, defined even if unused); focus ring from `--secondary`/`--border-default`; active `scale(0.97)`.
- card: Glass recipe: translucent `rgba()` bone/ink at 0.40-0.60 alpha (`--bg-glass`), `backdrop-filter: blur(12px-18px) saturate(1.2-1.5)`, 1px semi-transparent border, soft colored shadow + inset rim highlight, `@supports not (backdrop-filter: ...)` opaque fallback; `--radius-lg`, `--shadow-sm`, flex column. Hover: `translateY(-2px)` + `--shadow-md` + border brightening. `:focus-within` border highlight. Define `.card--skeleton` shimmer and `.card--empty` (Material Symbol + guidance text) in CSS.
- other: Flexbox for all layout (`align-items: center` default; only exception comment for equal-height Pricing cards using `stretch`); cathedral window panes built from layered absolute `conic-gradient` / `radial-gradient` using ONLY canonical palette hues & alpha variants (`mix-blend-mode: soft-light` or `overlay` decorative only, never below AA text contrast); FAQ `<button aria-expanded>` + rotating chevron + CSS height animation; mobile nav drawer at `--z-dropdown`; no modal required (if added, `role="dialog"`, `--z-modal`, focus trap, Esc/overlay close).

## SECTIONS
- header: Sticky glass bar (`--z-header`); Cinzel wordmark "LUMEN SANCTUM"; anchor links; theme toggle (`aria-pressed`, "Activate dark mode"/"Activate light mode"); primary CTA; hamburger `< 768px`.
- hero: Animated stained-glass `conic-gradient`/`radial-gradient` cathedral backdrop + blurred drifting light orbs; `h1`, subcopy, `.btn--primary` + `.btn--ghost` (scrolls to Features), small trust row.
- features: 3 glass cards, each with amber-tiled Material Symbol icon, title, 2-3 sentence description; hover lift.
- how_it_works: 3 numbered steps with Material Symbol icons and CSS pseudo-element connecting line (stacks vertically on mobile).
- testimonials: 3 glass cards: quote, CSS monogram avatar circle (initials), name, role.
- pricing: 3 tiers; middle tier `--featured` (elevated, amber accent border, "Most Illuminated" badge); price, check-icon feature list, CTA (`.btn--primary` for featured, `.btn--ghost` for others).
- faq: 5-6 accordion items with rotating chevron and CSS height transition.
- cta: Large glass panel over light-shaft ambience; headline; `.input-group` email form with `.btn--primary` submit and `aria-live="polite"` feedback.
- footer: Grouped secondary links (Product / Studio / Legal), Material Symbol social row, copyright, small print; stacked on mobile.

## DO / DONT
- do: Keep blend modes, filters, and animation layers strictly decorative behind sufficient-opacity glass text panels; include `@supports not (backdrop-filter: ...)` fallback; define `.card--skeleton`, `.card--empty`, `.btn--danger`.
- dont: Do not use `#e8d8b0` as text color on light backgrounds (accent/border/fill with `#14121a` text only); do not use `#ffffff`, external images, inline SVGs, or utility frameworks.
