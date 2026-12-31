# THEME: LECTURE 3 - on pendulums
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary chalkboard physics lecture / interactive lesson game; Light mode is primary (bright seminar room: warm paper-chalk `#f0f4e8`/`#e8ecd8` with deep chalkboard-green ink `#20301f`/`#26381f` and brass/wood `#7a5a34`/`#6a4a2a`); Dark mode is a deep-green chalkboard with chalk-cream ink; keywords: chalkboard, physics, lecture, interactive, game, animated, gradient; subtle neumorphism + palette-only gradients.
- brand: "Pendulum Labs · Lecture 3" / "LECTURE 3 - on pendulums"; confident, playful "chalk talk" English teaching voice referencing real physics (`T = 2π√(L/g)`, small-angle approximation); no lorem ipsum.

## TOKENS
- light: Primary mode (`:root`, `localStorage` persisted, `prefers-color-scheme` fallback); `--primary: #26381f`; `--secondary: #7a5a34`; `--bg-primary: #f0f4e8`; `--bg-secondary: #e8ecd8`; `--text-primary: #20301f`; `--text-secondary: #6a4a2a` (`#7a5a34` decorative fills/icons only, never body text); `--text-success: #1f6b3c`; `--text-error: #b3261e`; `--border-default: rgba(32, 48, 31, 0.18)`; `--border-success: #1f6b3c`; `--border-error: #b3261e`; `--focus-ring: #7a5a34`; neumorphic dual shadows `--shadow-sm`/`--shadow-md` (near-white highlight + low-opacity deep green shadow); never pure `#ffffff` (`#fefefe` max).
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` fallback; `--primary: #e8ecd8` (primary buttons invert: cream fill + dark green text); `--secondary: #a87e4a`; `--bg-primary: #1a2419`; `--bg-secondary: #233022`; `--text-primary: #f0f4e8`; `--text-secondary: #d3c9a3`; `--text-success: #7fd49a`; `--text-error: #f28b82`; `--border-default: rgba(240, 244, 232, 0.18)`; `--focus-ring: #a87e4a`.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--spacing-gap: 1rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; clean custom CSS in commented layers (`tokens, base, layout, components, sections, states, utilities`), BEM throughout.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes swing` (~-16deg to 16deg, infinite alternate ease-in-out, `--swing-duration`: short `1.2s`, medium `1.7s`, long `2.4s`), `@keyframes shimmer` (skeleton), `@keyframes fade-up` (reveal); under `prefers-reduced-motion: reduce`, disable swing (static pendulum), shimmer, and reveals, and make transitions near-instant.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Caveat'` (600, 700, headings & chalk annotations); `--font-base: 'Inter'` (400, 500, 600, 700, body/UI), Google Fonts `<link>`.
- scale: Fluid type and `--spacing-gap` multiples; `720px` mobile collapse.
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">icon_name</span>`); glyphs: `dark_mode`, `light_mode`, `menu`, `check`, `error`, `expand_more`, `close`, `progress`; zero inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses `linear-gradient(135deg, #26381f, #20301f)` with cream text in light (inverts to `#e8ecd8` cream fill + dark green text in dark); `.btn--secondary` (neumorphic cream surface, green text/border); `.btn--ghost`; `.btn--danger` (distinct in both themes); `.btn--chip` (pendulum length selectors, `aria-pressed`); focus ring via `--focus-ring`.
- card: Neumorphic `--bg-secondary` + `--border-default` + `--shadow-sm`; `.card--skeleton` (`@keyframes shimmer`) applied to testimonial cards on initial load and swapped via JS (`aria-busy="true"`); `.card--empty` with `.empty-state__icon` rendered by `script.js` when testimonial data array is empty.
- other: Gradients built exclusively from palette colors/rgba (radial "chalk dust" hero bg, button gradient, brass radial bob gradient, deep-green Final CTA); Demo modal (triggered by hero secondary CTA) previews a mini "demo board" card with opening/open/brief `.modal--loading`/success-error/closing states; FAQ accordion `expand_more` chevron rotates on open; interactive `.pendulum` apparatus (see hero).

## SECTIONS
- header: Sticky `--bg-primary` bar with subtle border; "Pendulum Labs · Lecture 3" mark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), mobile hamburger (`--z-dropdown`), theme toggle ("Switch to dark mode" / "Switch to light mode").
- hero: Radial "chalk dust" gradient bg; eyebrow "PHYSICS · LECTURE 3 · INTERACTIVE LAB", `h1` "On Pendulums", tagline, primary CTA "Start the Experiment", secondary CTA "Open the Demo Board" (opens demo modal), plus pure HTML/CSS interactive `.pendulum` apparatus: `.pendulum__pivot` (chalk dot) -> `.pendulum__rod` (`transform-origin: top center`) -> `.pendulum__bob` (brass radial gradient), Start/Stop toggle (`aria-pressed`, `.pendulum--running`), 3 `.btn--chip` length controls ("Short" `1.2s` / "Medium" `1.7s` / "Long" `2.4s`, `aria-pressed`), and clickable/keyboard-operable pendulum (`role="button"`, `tabindex="0"`, Enter/Space).
- features: 3 cards (e.g. "Drag, Release, Repeat", "Honest Equations", "Score Your Predictions").
- how_it_works: 3 steps (Grab a pendulum -> Set it swinging -> Predict the period & check the stopwatch).
- testimonials: 3 quote cards (student, TA, self-learner) starting in `.card--skeleton` (`aria-busy="true"`) on load -> swapped via `script.js` with `.card--empty` fallback if data is empty.
- pricing: 3 tiers ("Audit" free, "Lab Pass" middle featured tier with "Most Popular" text badge, "Lecture Hall" for schools).
- faq: Accordion with 4-5 questions (prerequisites, devices, simulation accuracy, teacher use, refunds).
- cta: Deep-green gradient banner with `.input-group` email capture (`.btn--loading` -> `.btn--success` + `aria-live="polite"`).
- footer: 3-4 secondary link columns (Lecture Series, Lab, Support, Legal; `href="#"` allowed with descriptive labels) + copyright line.

## DO / DONT
- do: Build gradients exclusively from palette colors/rgba; implement testimonial skeleton->content swap and `.card--empty` fallback in `script.js`; make the pendulum apparatus start/stop, length-adjustable (`1.2s`/`1.7s`/`2.4s`), and keyboard-operable.
- dont: Never use `#7a5a34` for body text on light bg (`#6a4a2a` instead); never use `#ffffff` (`#fefefe` max); never use inline SVGs; never invent BEM classes for nonexistent elements.
