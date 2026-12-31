# THEME: ICHIGO ICHIE - 一期一会
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary Zen minimalism; translucent washi paper over warm morning light; quiet, airy, generous breathing room, no saturated fills, rare deliberate vermillion hanko-seal accent; keywords: japanese, clock, minimal, zen, glass, translucent, gradient, blur.
- brand: ICHIGO ICHIE (一期一会, "one time, one meeting", tea-ceremony principle); all functional copy horizontal English; kanji 一期一会 only as decorative brand marks/vertical column; `localStorage` key `ichigo-theme`.

## TOKENS
- light: default primary presentation; `--bg-primary: #f6f1e6` (warm washi cream, never `#ffffff`; `#fefefe` only if near-white needed); `--bg-secondary: #fbf8f0` (lighter washi); `--bg-elevated`; `--primary: #c9bfa8` (solid gold, primary btn); `--secondary: #d8cdb2` (solid sand, secondary accents); `--accent: #b03a2e` (solid vermillion, seal/error/focus); `--text-primary: #221f1a` (sumi ink); `--text-secondary: #6b6353` (taupe >=4.5:1); `--text-success: #4d7c5c` (tea green); `--text-error: #b03a2e`; `--glass-tint: #00000005`; `--glass-tint-soft: #00000004`; `--border-default: #c9bfa86e` (verbatim 43% alpha); `--secondary-translucent: #d8cdb26e`; `--accent-translucent: #b03a2e44`; `--border-error`, `--border-success` (>=60% alpha); `--glow-gold`.
- dark: `:root.dark` ("Ink") + `@media (prefers-color-scheme: dark) { :root:not(.dark):not(.light) }` first-visit fallback; warm sumi canvas (e.g. `#161310`), raised `--bg-secondary`, `--text-primary: #f6f1e6`, warm taupe `--text-secondary`, light low-alpha glass tint (e.g. `rgba(246,241,230,0.05)`), sand ~25% alpha borders, brightened vermillion text (e.g. `#d4574a`) for >=4.5:1, strengthened gold glow; adapts from light-mode neumorphism to glow + hairline borders.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 28px`; `--shadow-sm`/`--shadow-md` (neumorphic dual shadows in light, gold glow shadows in dark); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100` + low `--z` for ambient/grain layers.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; 300ms modal open/close transitions; slow CSS clock hand rotation + drifting `blur(80px)` radial washes; `prefers-reduced-motion: reduce` kills clock hands, blob drift, shimmer, hover transforms, smooth scroll.

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Zen Old Mincho (400, 600, 700; renders kanji); `--font-base`: Zen Kaku Gothic New (400, 500, 700); body >=16px, line-height >=1.6, display `clamp()`.
- scale: mobile-first `min-width` 640px, 1024px; fluid `clamp()`.
- icons: Google Material Symbols Rounded (`hourglass_top`, `self_improvement`, `spa`, `wb_twilight`, `format_quote`, `check`, `close`, `expand_more`, `arrow_forward`, `menu`, `progress_activity`, sun/moon); single sanctioned data-URI SVG exception is `feTurbulence` grain overlay (<=5% opacity, texture not icon).

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (solid gold `#c9bfa8` + ink text), `.btn--ghost` (`--border-default` + `--text-primary`), `.btn--danger` (vermillion, distinct from gold in both themes), `.btn--success`/`.btn--error`; hover gold glow; `is-loading` rotating `progress_activity` or CSS border spinner.
- card: `.card` (`--feature`, `--step`, `--quote`, `--tier`, `--tier--featured`); `background: var(--glass-tint)` + `backdrop-filter: blur(18px) saturate(140%)` (`-webkit-` prefix), 1px `--border-default`, `--radius-lg`, `--shadow-sm`/glow; `.card--skeleton` shimmer; `.card--empty` soft-circle icon + 1-line guidance.
- other: clean custom CSS only (no Tailwind/utility CDN), `@layer reset, tokens, base, layout, components, utilities`; BEM + `is-*` state classes only; `.input-group__error` (`aria-live="polite"`), `is-valid`/`is-invalid`; `.modal` (triggered by Pricing CTAs, 300ms animated open/close, `Esc`/overlay/close button, focus trap, inert background, "Your seat is being held" flow).

## SECTIONS
- header: sticky glass `header`; "ICHIGO ICHIE" + small 一期一会 mark, nav anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle; mobile `menu` button opening flex-column panel.
- hero: full-bleed centered flex column over ambient `blur(80px)` radial washes + grain; CSS zen clock (`aspect-ratio: 1/1`, `border-radius: 50%`, gold hairline ring, pseudo-element rotating hands, center dot); H1 (e.g. "Every moment happens once."), 1 supporting sentence, `.btn--primary` ("Begin the Practice") + `.btn--ghost` ("See the Ritual"); decorative vertical kanji column 一期一会 (`writing-mode: vertical-rl`, `aria-hidden="true"`, hidden <640px) beside H1 at >=640px.
- features: H2 + 1-line lede; 3 `.card--feature` in flex row (wrap to column): circular neumorphic medallion with Material Symbol (`self_improvement`, `spa`, `hourglass_top`), H3, ~2 lines on presence/ritual/impermanence.
- how_it_works: semantic `ol` flex row; 3 `li.step` ("Set the space" -> "Steep the moment" -> "Savor once") with 01/02/03 circle, Material Symbol, H3, copy; hairline gold pseudo-element connector (horizontal desktop, vertical mobile).
- testimonials: 3 `.card--quote` with `format_quote`, English quote, circular `aspect-ratio: 1/1` gold-wash + ink-initials avatar, name + role; natural height variation encouraged.
- pricing: flex row with documented `align-items: stretch` exception; 3 `.card--tier` with name, price, 1-line descriptor, `check` list, CTA; middle `.card--tier--featured` with gold glow, vermillion "Most cherished" badge, desktop `scale(1.02)`; CTA `.is-loading` (~800ms) opens reservation modal.
- faq: 4-6 items; `button.faq__question` + `expand_more` + `role="region"` animated via grid-rows/max-height; one-open-at-a-time; open shown by icon rotation + border change.
- cta: glass panel over warm gradient wash; H2, 1-line copy, `.input-group` ("Email address") + `.btn--primary` ("Reserve Your Moment") morphing to success + `check` + `aria-live`.
- footer: brand block (name, small kanji, 1-line philosophy), 3 secondary link groups (Explore, Company, Resources) in `nav[aria-label="Secondary"]` with hover underline transitions, copyright line.
- extra: fixed full-viewport `blur(80px)` drifting low-alpha washes (gold, sand, vermillion) + fixed <=5% SVG `feTurbulence` grain overlay (`pointer-events: none`, `aria-hidden="true"`).

## DO / DONT
- do: keep all 8-digit alpha-hex values verbatim in tokens (`#00000005`, `#00000004`, `#c9bfa86e`, `#d8cdb26e`, `#b03a2e44`); derive solid tokens only where text/fills require opacity; composite glass >=4.5:1 against text; adapt dark mode from neumorphism to glow + hairline borders.
- dont: use translucent tokens as text color or sole layer beneath text; use `#ffffff`; use Tailwind or external frameworks; use raw inline SVGs as icons (grain data-URI is texture-only exception); show vertical kanji below 640px or in functional copy.
