# THEME: Dark Mode
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark Tech & Cyber (`claude-artisan/minimal-organic`), 2018-present; dark neutral fields (never `#000`), desaturated accents preventing vibration, elevation via stepped lighter surfaces rather than cast shadows, OLED-friendly, Linear/system-dark developer aesthetic
- brand: fictional English developer-first security/observability platform; real finished copy, zero lorem ipsum, zero real brand trademarks, zero external assets beyond Google Fonts and Material Symbols

## TOKENS
- dark: canonical default in `:root` + `.theme-dark`; `--bg-primary:#0c0c10` (never `#000`); `--bg-secondary:#16161c` (`--elevation-1`); `--bg-tertiary:#1e1e26` (`--elevation-2`); `--bg-elevated:#26262f` (`--elevation-3`); `--text-primary:#e8e8ec`; `--text-secondary:#9a9aa5`; `--primary:#7c9cff` (desaturated periwinkle); `--secondary:#7fd9c4` (desaturated mint); `--text-success:#8fce9a`; `--text-error:#e59a9a`; `--border-default:rgba(255,255,255,0.09)`; `--border-success:rgba(143,206,154,0.45)`; `--border-error:rgba(229,154,154,0.45)`; `--elevation-0:var(--bg-primary)` .. `--elevation-3:var(--bg-elevated)`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.4)`; `--shadow-md:0 4px 10px rgba(0,0,0,0.45)` (floating layers only)
- light: mandatory in `.theme-light` + `@media (prefers-color-scheme: light)`; `--bg-primary:#f2f2f4` (never `#ffffff`); `--bg-secondary:#fefefe`; `--bg-tertiary:#fefefe`; `--bg-elevated:#fefefe`; `--text-primary:#16161c`; `--text-secondary:#5d5d68`; `--primary:#3a55c9` (darkened for AA); `--secondary:#0d7d66`; `--text-success:#217a43`; `--text-error:#b3453f`; `--border-default:rgba(0,0,0,0.10)`; `--border-success:rgba(33,122,67,0.45)`; `--border-error:rgba(179,69,63,0.45)`; `--shadow-sm:0 1px 2px rgba(16,16,22,0.08)`; `--shadow-md:0 4px 10px rgba(16,16,22,0.10)` (lighter surface = raised; floating layers separate via border + minimal shadow since surfaces cap at `#fefefe`)
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:18px`; `--radius-pill:999px`; `--spacing-gap:24px`; `--space-1:4px`; `--space-2:8px`; `--space-3:12px`; `--space-4:16px`; `--space-6:24px`; `--space-8:32px`; `--space-12:48px`; `--space-16:64px`; `--space-24:96px`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast:0.15s var(--ease-standard)`; `--transition-normal:0.25s var(--ease-standard)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', -apple-system, system-ui, sans-serif`; `--font-display:'Inter', system-ui, sans-serif`; `--font-mono:'JetBrains Mono', ui-monospace, monospace` (terminal lines, step numbers, trust line)
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`; fluid `clamp()` scaling
- icons: Google Material Symbols only (`dark_mode`, `light_mode`, `menu`, `check`, `expand_more`, `close`, `star`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `--radius-pill` (`999px`), bg `--bg-tertiary`, hover steps to `--elevation-3`; `.btn--primary` dark: `color-mix(in srgb, var(--primary) 28%, var(--bg-tertiary))` fill + 50% `--primary` border + `--text-primary` text; light: solid `--primary` fill + `#fefefe` text; `.btn--ghost` transparent + border; `.btn--danger` distinct red in both modes; success/error auto-revert ~2.5s
- card: `--bg-secondary` (`--elevation-1`), `1px solid var(--border-default)`, `--radius-lg`, `--space-6` padding; hover steps to `--elevation-2` + brighter border or subtle `translateY(-2px)`; `.card--featured` uses `--elevation-2` + `--primary` border + stronger padding; `.card--skeleton` + `.card--empty` defined
- other: custom CSS only (no Tailwind) with `@layer tokens, base, components, sections, utilities`; strict BEM (`.block__element--modifier`) + generic `.btn`/`.card`/`.input-group`/`.badge`/`.nav`/`.modal`; `.input` focus `box-shadow:0 0 0 3px color-mix(in srgb, var(--primary) 25%, transparent)`; `.modal` max-width ~480px on `--bg-secondary`, auto-closes on success ~1.8s; toggle defaults to dark when system preference undetectable

## SECTIONS
- header: sticky `.nav` (`--elevation-1`, bottom border), logo (Material Symbol + wordmark), section anchors, `dark_mode`/`light_mode` toggle, CTA; mobile `menu` panel (`--z-dropdown`); max-width ~1152px container; section rhythm `--space-24` desktop / `--space-12` mobile; shared section-header (kicker, `h2`, lede)
- hero: 2-col desktop -> stacked mobile; copy: accent `.badge` ("Now in public beta"), `h1` with one `--primary` keyword, `--text-secondary` lede, `.btn--primary` + `.btn--ghost`, `--font-mono` muted trust line; visual (`aria-hidden="true"`): CSS terminal card (`--bg-tertiary`, `--radius-lg`, border, `--font-mono`) with 3-dot bar, log lines tinted `--primary`/`--secondary`/`--text-secondary`, blinking block cursor (off under reduced motion); optional `--primary` radial glow <=10% opacity
- features: 3-col -> 1-col `.card` grid; Material Symbol in `--bg-tertiary` `--radius-md` icon tile, `h3`, description
- how_it_works: horizontal 3-step row desktop with pseudo-element hairline connector between `--font-mono` `--secondary` `01 / 02 / 03` markers, `h3`, short copy; vertical stack mobile
- testimonials: 3-card grid; quote, CSS circle monogram avatar (`--bg-tertiary`, `--secondary` text), name, role/company; optional `star` icon row with `aria-label` ("Rated 5 out of 5")
- pricing: 3 tiers; middle `.card--featured` ("Most popular" `.badge`, `--elevation-2`, `--primary` border); price + period, `check` lists; Tiers 1-2 scroll to `#cta`, Tier 3 ("Enterprise") opens contact modal (name, work email, message) exercising all input + modal states
- faq: 6 `<details class="faq__item">` / `<summary>` (`h3` inside summary) with `expand_more` rotating 180deg; closing "Still have questions?" button opens contact modal
- cta: `id="cta"` centered band on `--elevation-1` (or <=8% primary tint); `h2`, copy, flex-row email `.input-group` + `.btn--primary` (~900ms simulated load -> `check` + "You're in - check your inbox" or error fallback, `role="status" aria-live="polite"`)
- footer: brand block (symbol, name, tagline) + 2-3 columns (Product, Company, Support); bottom bar with JS year + 2-3 Material Symbol social links; all links resolve to section anchors or contact modal (no dead `href="#"`)

## DO / DONT
- do: validate visually in both dark and light modes; step elevation via `--elevation-*` surface tints; keep accents desaturated; build all visuals with CSS and Material Symbols
- dont: use `#000` in dark or `#ffffff` in light; rely on cast shadows for card elevation; use inline SVGs, photos, Tailwind, or dead `href="#"` links
