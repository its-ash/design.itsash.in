# THEME: Y2K Futurism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: turn-of-the-millennium techno-optimism (1995-2004): glossy translucent blobjects, chrome/metallic silver, icy blues, hot pink accents, inflatable bubble UI, lens flares, starbursts, iMac G3 / bubble-tech energy
- brand: one coherent Y2K-flavored fictional SaaS product (e.g., "Bubbleware", "ChromeCloud", "MillenniaOS"); confident, playful, techno-optimist English copy; no lorem ipsum

## TOKENS
- light: "Daylight Chrome" default; `--bg-primary: #dfe9f5`; `--bg-secondary: #fefefe` (near-white replacing `#ffffff`); `--text-primary: #1b2a4a`; `--text-secondary: #5a6b8c`; `--primary: #8ab6ff`; `--secondary: #c0f0ff`; `--text-success: #0c7a63`; `--text-error: #c2185b`; `--border-default: #c7d2df`; `--border-success: #0c7a63`; `--border-error: #c2185b`; `--color-hotpink: #ff8fd6` (accent only, never error/success); `--color-lilac: #d6c7ff`; `--color-silver: #c7d2df`; `--aqua-gel: linear-gradient(180deg, #ffffff 0%, #c0f0ff 45%, #8ab6ff 100%)`; `--chrome-metal: linear-gradient(180deg, #f4f8ff, #c7d2df 50%, #9fb0c4 51%, #eef3fb)`; all light/gel/hotpink/chrome surfaces (`#8ab6ff`, `#c0f0ff`, `#ff8fd6`) MUST pair with dark text (`#1b2a4a` or `#111`), never white text
- dark: "Midnight Chrome" (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`); `--bg-primary: #0c1428`; `--bg-secondary: #16224a`; `--text-primary: #eaf3ff`; `--text-secondary: #9db1d6`; `--primary: #8ab6ff`; `--secondary: #c0f0ff`; `--color-hotpink: #ff8fd6`; `--text-success: #5ef2c8`; `--text-error: #ff7ab8`; `--border-default: #2a3a66`; `--border-success: #5ef2c8`; `--border-error: #ff7ab8`; deeper night `--aqua-gel` (e.g., `#9fc4ff -> #2f5bb8`) / `--chrome-metal`; `--shadow-bubble` with soft blue outer glow
- shape: `--radius-sm: 8px`, `--radius-md: 18px`, `--radius-lg: 999px`, `--radius-pill: 999px`; `--shadow-sm` (subtle lift), `--shadow-md` (`--shadow-bubble`), `--shadow-chrome`; `--spacing-gap: 16px` + `--space-*` scale (`--space-6` card padding); `.container` max-width ~1120px; `--z-dropdown: 100`, `--z-nav: 200`, `--z-modal: 1000`, `--z-toast: 1100`
- motion: `--transition-fast: 120ms`, `--transition-normal: 280ms`, `--ease-standard: cubic-bezier(0.34, 1.56, 0.64, 1)` (bouncy); `prefers-reduced-motion` disables transforms, parallax, starburst twinkle, and blob float

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display: 'Michroma', 'Orbitron', sans-serif` (Michroma display, Orbitron numerals/alt display); `--font-base: 'Chakra Petch', sans-serif` (body copy; Michroma reserved for headings for readability); `background-clip: text` with `--chrome-metal` allowed on large contrast-safe display text only
- scale: `--text-xs`..`--text-5xl` with fluid `clamp()`
- icons: Google Material Symbols Rounded (`material-symbols-rounded`); glyphs: `light_mode`, `dark_mode`, `rocket_launch`, `progress_activity`, `check_circle`, `error`, `expand_more`, `menu`, `bolt`, `cloud_sync`, `memory`, `check`; no inline SVGs, no emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn` (`--radius-md` or pill for hero CTAs, `--shadow-bubble`, bouncy `--transition-normal`); `.btn--primary` (`--aqua-gel` + dark text); `.btn--chrome` (`--chrome-metal` + dark text); `.btn--ghost`; `.btn--danger` distinct in both themes; hover `translateY(-1px)` + brightness/shadow; focus `2px --primary`, `2px` offset; active `scale(0.97)`; `.is-loading` rotating `progress_activity` or CSS spinner
- card: `--bg-secondary`, `--radius-md`, `1px --border-default`, `--shadow-bubble`, `--space-6` padding; hover `translateY(-2px)` + elevation; `:focus-within` highlights `--primary`
- other: pure `style.css` + BEM (`.card__title`, `.btn--primary`, `.pricing__tier--featured`); CSS-only Y2K ornaments (starbursts, lens flares, floating blobs, chrome dividers via gradients/pseudo-elements/blur filters, `aria-hidden="true"`, `pointer-events: none`); `script.js` deferred applies stored theme at top of parse

## SECTIONS
- header: sticky `.nav` glossy translucent bubble bar (`backdrop-filter: blur`, `--bg-secondary` reduced alpha, `--shadow-bubble`, `--z-nav`); chrome-gradient `--font-display` wordmark; anchor links (Features, How It Works, Pricing, FAQ); theme toggle; primary CTA; mobile `menu` button dropdown (`--z-dropdown`, `Esc` closes)
- hero: full-width gel backdrop with CSS starbursts + radial lens flare; pill `.badge` ("Y2K-COMPLIANT" style); `<h1>` (chrome or aqua treatment, contrast-safe); subcopy (`--text-secondary`); `.btn--primary` gel pill + `.btn--chrome`; 3-stat strip in Orbitron; gently drifting blurred gel blobjects (reduced-motion guarded)
- features: 3 `.card`s (row -> col); gel circle containing Material icon (`bolt`, `cloud_sync`, `memory`), `--font-display` title, body copy
- how_it_works: 3 steps; numbered chrome pills (`01`/`02`/`03` in Orbitron) connected by gradient line on desktop, stacked on mobile; icon, title, 1-sentence description
- testimonials: 3 static `.card`s (no auto-carousel); quote, CSS gel-gradient avatar bubble with initials, name + role (`--text-secondary`)
- pricing: 3 tiers; middle tier featured with `--color-hotpink`/gel highlight, "MOST POPULAR" `.badge`, slight scale/elevation; Orbitron prices; `check` feature list; monthly/yearly segmented toggle (`aria-pressed`, `aria-live="polite"` price updates, yearly savings badge); featured `.btn--primary`, non-destructive tertiary "cancel anytime" link
- faq: 5-6 real questions inside a `.card` container; `<button aria-expanded aria-controls>` + rotating `expand_more` + `role="region"` CSS `grid-template-rows: 0fr -> 1fr`; first item open by default
- cta: glossy panel (`--aqua-gel`/chrome border, starburst accents); `<h2>`, supporting line, email `.input-group` + `.btn--primary` (empty -> focus -> validation error -> loading -> success via `aria-live`)
- footer: `--bg-secondary`, top chrome-divider gradient, 3 link columns (product/company/support), social Material icon links (`aria-label`), theme note, copyright

## DO / DONT
- do: pair dark text (`#1b2a4a`/`#111`) on all light/gel/hotpink/chrome surfaces; keep bouncy `cubic-bezier(0.34, 1.56, 0.64, 1)` motion guarded by `prefers-reduced-motion`; reserve Michroma/Orbitron for display/numerals and Chakra Petch for body
- dont: place white text on `#8ab6ff` or `#ff8fd6`; use `#ff8fd6` as error/success token; use SVGs, external images, or emoji-as-icons; auto-carousel testimonials
