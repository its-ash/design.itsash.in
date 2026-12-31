# THEME: Cohere Enterprise Serif
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Enterprise AI aesthetic; bright canvas, cool gray borders, signature 22px radius, serif display headlines, ghost buttons, deep purple full-width showcase bands, monospace uppercase labels, nearly colorless palette (black, white, cool grays only; Interaction Blue sole accent for hover/focus/CTA feedback)
- brand: Invent a fictional enterprise AI brand (DO NOT use "Cohere"); specific, realistic enterprise-AI English copy; CSS-built product mock only, no external images

## TOKENS
- light: canonical presentation; `--primary: #000000` (Black); `--secondary: #212121` (Near Black); `--accent: #1863dc` (Interaction Blue); `--accent-tint: rgba(24, 99, 220, 0.08)`; `--bg-primary: #fefefe` (canvas, replacing `#ffffff`); `--bg-secondary: #f2f2f2` (Light Gray); `--bg-elevated: #ffffff` (card surfaces only); `--text-primary: #000000`; `--text-secondary: #93939f` (Slate); `--text-success: #0f7b3d`; `--text-error: #c62828`; `--border-default: #d9d9dd` (Cool Gray, signature card border); `--border-subtle: #e5e7eb`; `--border-hairline: #f2f2f2`; `--border-success: #0f7b3d`; `--border-error: #c62828`; `--band-purple: #2b1b4e`; `--band-purple-deep: #1e1135`; `--text-on-band: #f2f2f2`; `--border-on-band: rgba(242, 242, 242, 0.18)`
- dark: mandatory despite source "Not Recommended"; restrained monochrome adaptation under `@media (prefers-color-scheme: dark)` (`:root:not(.light)`) and `.dark` (class wins); `--bg-primary: #121212`; `--bg-secondary: #212121`; `--bg-elevated: #1a1a1f`; `--text-primary: #f2f2f2`; `--text-secondary: #93939f`; `--primary: #f2f2f2` (inverted ink for solid buttons); `--accent: #7aa5f5` (lightened Interaction Blue for AA); `--accent-tint: rgba(122, 165, 245, 0.12)`; `--border-default: #3a3a44`; `--border-subtle: #2c2c33`; lightened success/error tokens; deeper shadows; purple band tokens unchanged; header toggle (`light_mode`/`dark_mode`) with `aria-pressed`/`aria-label` + `localStorage`
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 22px` (signature primary radius on all cards, containers, hero mock, pricing, testimonials, steps, accordion); `--radius-pill: 9999px` (buttons, pills); `--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05)`; `--shadow-md: 0 12px 32px rgba(0, 0, 0, 0.08)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`; max-width ~1200px container with fluid `clamp()` padding; hand-authored CSS via `@layer tokens, base, layout, components, utilities` + BEM (no frameworks)
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; subtle scroll-reveal (opacity + 12px translate via IntersectionObserver), disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` (substituting for Georgia/system-ui): `Source Serif 4` (400/600, fallback `Georgia, serif`) -> `--font-display`; `Inter` (400/500/600, fallback `system-ui, sans-serif`) -> `--font-base`; `JetBrains Mono` (400/500, fallback `ui-monospace, monospace`) -> `--font-mono`
- scale: hero headline `clamp(40px, 7vw, 72px)`, weight 600, `line-height: 1.05`, `--tracking-display: -0.02em` (-1.44px at 72px); section headings `clamp(30px, 4.5vw, 48px)`, same negative tracking; card titles `Source Serif 4` 20-22px, slight negative tracking; body `Inter` 16-18px, `line-height: 1.6`, `--text-secondary`; mono uppercase labels 12-13px, uppercase, `--tracking-label: 0.28px`, `--text-secondary` on light or `--text-on-band` at 80% opacity on purple bands
- icons: Google Material Symbols (Outlined) via official `<link>`; no inline SVGs or local icon files (text-based social links in footer, no brand SVGs)

## COMPONENT OVERRIDES
- btn: `--radius-pill`, Inter 500, `--transition-fast`; `.btn--ghost` (signature: transparent bg, `1px solid var(--text-primary)`, `--text-primary` text -> hover border + text shift to `var(--accent)` + `var(--accent-tint)` wash); `.btn--solid` (`var(--primary)` bg, `--bg-primary` text -> hover `var(--accent)` bg + white text); `.btn--on-band` (purple-band ghost: `1px solid var(--border-on-band)`, `--text-on-band` -> hover white border/text + `rgba(255,255,255,0.08)` fill); focus `outline: 2px solid var(--accent); outline-offset: 2px`; `.is-loading` renders animated Material `progress` icon
- card: `--bg-elevated`, `1px solid var(--border-default)`, `--radius-lg` (22px), `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; focus-within border highlights to `var(--accent)`; `.card--skeleton` gradient-sweep shimmer
- other: `.section-label` monospace uppercase eyebrows/kickers/step numbers; FAQ accordion animates via `grid-template-rows: 0fr -> 1fr` + Material `expand_more` rotating 180deg; optional modal uses Material `close`

## SECTIONS
- header: sticky `rgba(254,254,254,0.85)` backdrop-blur (dark-mode aware) + hairline bottom border; fictional wordmark, anchor links with hover underline, theme toggle, ghost "Sign in" + solid "Get started"; mobile hamburger (`menu`/`close`) dropdown
- hero: `--font-mono` uppercase eyebrow ("ENTERPRISE AI PLATFORM"), 72px serif display headline, subcopy, 1 solid + 1 ghost CTA, CSS-built product mock card (chat/RAG interface or API snippet in `--font-mono`) with 22px radius, cool gray border, `--shadow-md`
- features: 3 cards; Material icon in bordered circle, mono uppercase kicker ("01 SECURITY", "02 GROUNDING", "03 SCALE"), serif title, body copy (private/VPC deployment, grounded RAG answers, enterprise-scale throughput & governance)
- how_it_works: full-width deep purple band (`linear-gradient(160deg, var(--band-purple), var(--band-purple-deep))`); eyebrow + heading in `--text-on-band`; 3 step cards (`rgba(255,255,255,0.06)` bg, `--border-on-band`, 22px radius) with mono "01/02/03" labels: Connect your data, Customize the model, Deploy & govern
- testimonials: 3 cards; Material `format_quote`, serif italic quote, avatar circle (`person` icon or initials), name + role + fictional company in monospace small caps
- pricing: 3 tiers: Developer ($0) / Scale (highlighted) / Enterprise (Custom); middle tier inverted (bg `var(--primary)`, `--text-on-band` copy, "MOST POPULAR" mono pill, accent CTA); Material `check` feature lists; monthly/annual segmented toggle (2 buttons with `aria-pressed`, `aria-live="polite"` price updates, active-pill styling)
- faq: 6-question accordion covering security, deployment options, pricing, compliance, support, data privacy
- cta: full-width deep purple band; serif headline, short subcopy, email capture `.input-group` + button, plus `.btn--on-band` secondary ghost button
- footer: brand blurb, 4 link columns (Product, Company, Resources, Legal), text-based social links (no brand SVGs), hairline top border, monospace copyright line

## DO / DONT
- do: enforce 22px (`--radius-lg`) on all primary cards/containers/hero mock/pricing/testimonials/steps/accordion and `--radius-pill` on buttons/pills; pair `--band-purple` exclusively with `--text-on-band`
- dont: never use the brand name "Cohere"; never use `#ffffff` as page canvas (reserve `#ffffff` for `--bg-elevated` cards only, canvas is `#fefefe`); never use CSS frameworks or inline/brand SVGs
