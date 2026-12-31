# THEME: Raygun Gothic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1930s-1960s retrofuturism revived (Googie / "World of Tomorrow" / The Jetsons / Forbidden Planet / Tomorrowland); sleek rockets, chrome-fin gradient stripes (`border-image:var(--chrome-gradient) 1`), fixed starburst conic-gradient backdrop, pill geometry, bouncy spring easing
- brand: invented Atomic-Age wordmark (e.g. "ASTROCORP" with starburst accent dot); optimistic pulp-sci-fi English copy ("The World of Tomorrow, Today"); real names, quotes, prices, Q&As; zero lorem ipsum

## TOKENS
- light: "Chrome Diner" via `html.theme-light` + `@media (prefers-color-scheme: light)` on `html:not(.theme-light):not(.theme-dark)`; `--bg-primary:#eef3ff` (pale chrome blue, never `#ffffff`), `--bg-secondary:#fefefe`, `--bg-tertiary:#d8e4f7`, `--text-primary:#0b1e3d`, `--text-secondary:#46618f`, `--primary-ink:#c22f12`, `--secondary-ink:#0b6e62`, `--text-success:#0b6e62`, `--border-success:#0b6e62`, `--text-error:#bf3617`, `--border-error:#bf3617`, `--border-default:#6b8fc7`, `--chrome:#5e7cae` (`--primary:#ff5a36` / `--secondary:#2ee6d0` fills unchanged, always paired with dark ink `#1a0800` / `#04211d`)
- dark: default `:root`; `--bg-primary:#0b1e3d`, `--bg-secondary:#12315e`, `--bg-tertiary:#1a4180`, `--text-primary:#f2f6ff`, `--text-secondary:#aac2e8`, `--primary:#ff5a36` (fill only, ink `#1a0800`), `--primary-ink:#ff5a36`, `--secondary:#2ee6d0` (fill only, ink `#04211d`), `--secondary-ink:#2ee6d0`, `--text-success:#2ee6d0`, `--border-success:#2ee6d0`, `--text-error:#ff7a5c`, `--border-error:#ff7a5c`, `--border-default:#8fb4e6`, `--chrome:#c9d6e8`
- shape: `--radius-sm:4px`, `--radius-md:12px`, `--radius-lg:999px`, `--radius-pill:999px`; `--shadow-sm:0 2px 6px rgba(0,0,0,.3)`, `--shadow-md:0 6px 18px rgba(0,0,0,.4)`, `--shadow-lg:0 14px 36px rgba(0,0,0,.5)`; `--spacing-gap:1rem`, `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`; `--chrome-gradient:linear-gradient(135deg,#eef3ff 0%,#9fb6d8 45%,#4a6a9c 55%,#eef3ff 100%)`; `--starburst:repeating-conic-gradient(from 0deg,rgba(46,230,208,.10) 0deg 8deg,transparent 8deg 20deg)` fixed on `body`
- motion: `--transition-fast:150ms`, `--transition-normal:250ms`, `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)` (bouncy spring); global `prefers-reduced-motion` disables transforms, float, shimmer, smooth scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` with `preconnect`; `--font-base:'Poppins','Century Gothic','Futura',sans-serif` (400/500/600/700); `--font-display:'Archivo Black','Broadway','Arial Black',sans-serif`; `--font-mono:ui-monospace,monospace`
- scale: `--text-xs:.75rem`, `--text-sm:.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; fluid `clamp()` (hero `--text-5xl` -> `--text-2xl` mobile)
- icons: Google Material Symbols Rounded (`dark_mode`/`light_mode`, `rocket_launch`, `bolt`, `query_stats`, `format_quote`, `check_circle`, `expand_more`, `progress_activity`); no inline SVGs, local icons, or emoji-as-icons; rocket/fin/starburst motifs built from CSS gradients, `clip-path`, and Material Symbols

## COMPONENT OVERRIDES
- btn: `@layer tokens, base, components, utilities` + BEM (`block__element--modifier`); `.btn` display font 700, `letter-spacing:.04em`, pill, `--bg-tertiary`, `2px solid var(--chrome)`, `--shadow-sm`, bouncy hover `translateY(-2px) scale(1.02)` + `--shadow-md`, active `scale(1)` reset, focus-visible `var(--secondary-ink)` offset 3px; `.btn--primary` `--primary` bg, `border-color:#ffd7c9`, `#1a0800` ink; `.btn--ghost` transparent + `--border-default`; `.btn--accent` teal fill + `#04211d` ink; `.is-loading` `progress_activity` or accent-top spinner
- card: `.card` `--bg-secondary`, `--radius-md`, `--shadow-md`, `padding:var(--space-6)`, `border-top:4px solid; border-image:var(--chrome-gradient) 1`; interactive hover `translateY(-2px)` + `--shadow-lg`; focus-within accent/chrome edge glow; `.card--skeleton` 1.2s shimmer; `.card--empty` Material icon + text
- other: `.input` pill, `--bg-tertiary`, `2px solid var(--chrome)`, focus `0 0 0 3px color-mix(in srgb, var(--secondary-ink) 30%, transparent)`; `.badge` pill, `--secondary` bg, `#04211d` ink, 700 xs; FAQ `grid-template-rows:0fr -> 1fr` + rotating `expand_more`; inline `aria-live` messages instead of toasts

## SECTIONS
- header: `.nav` sticky (`--z-dropdown`), `--bg-secondary`, `border-bottom:3px solid; border-image:var(--chrome-gradient) 1`; `--font-display` wordmark + starburst dot, anchor links (hover `--secondary-ink` underline), theme toggle (`localStorage` key `"raygun-theme"`, `aria-pressed`), `.btn--primary` "Get Started"; mobile collapsible/wrapped menu
- hero: flex row (col mobile); left `.badge` "Now Boarding", display headline over intensified `--starburst`, `--text-secondary` subhead, `.btn--primary` + `.btn--ghost`; right CSS-built rocket (chrome fuselage, `clip-path` fins, `rocket_launch`, accent exhaust glow, starburst halo, gentle float animation)
- features: 3 `.card`s (`flex:1 1 280px` wrap); circular chrome-ringed icon chip (`bolt`, `query_stats`, `rocket_launch`), Atomic-Age display title (e.g. "Atomic-Fast Performance"), body copy
- how_it_works: 3 steps in flex row joined by CSS dashed "flight-path" connector (hidden mobile); conic starburst numeral badge (`1`/`2`/`3`), Material icon, title, copy
- testimonials: 3 `.card`s (`flex-wrap`); `format_quote`, quote, chrome-gradient initials circle avatar, invented name + role ("Nova Starr - CTO, Astro Dynamics")
- pricing: 3 `.card`s; middle featured (starburst "Most Popular" badge, `--shadow-lg`, accent top fin, slight desktop scale); display tier name ("Cadet", "Commander", "Starfleet Admiral"), `--text-primary` price, `check_circle` list, `.btn--primary` featured / `.btn--ghost` others
- faq: 4-6 items in `grid-template-rows` CSS accordion
- cta: full-width band with chrome-fin top edge + intensified starburst; display headline, newsletter `.input-group` + `.btn--primary` ("Join the Crew") with ~900ms simulated async (`aria-live` "Transmitting..." -> "Welcome aboard, cadet!" / error)
- footer: `border-top:3px solid; border-image:var(--chrome-gradient) 1`; top-aligned flex cols (brand + tagline; Product / Company / Resources / Legal link lists) stacked on mobile; bottom bar with copyright, Material social links, smooth-scroll back-to-top `rocket_launch` button

## DO / DONT
- do: use `--primary-ink` / `--secondary-ink` for primary/secondary text, icons, and focus rings; pair `--primary` fills with `#1a0800` and `--secondary` fills with `#04211d`; build rocket/starburst/chrome-fin art purely with CSS gradients, `clip-path`, and Material Symbols
- dont: use `--primary`/`--secondary` directly as text colors, inline SVGs, emoji-as-icons, `#ffffff` light backgrounds, `alert()`, or JS toasts (use inline `aria-live`)
