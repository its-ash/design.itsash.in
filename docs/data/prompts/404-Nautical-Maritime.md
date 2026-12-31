# THEME: Nautical / Maritime
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1850s-present yacht-club, sailing aesthetic, naval design; crisp deck-of-a-ship precision, never island kitsch; refs: international maritime signal flags, brass ship instruments/portholes, New England yacht club burgees & uniforms
- brand: English copy in refined yacht-club register (e.g., "Chart your course", "All hands on deck"); no lorem ipsum

## TOKENS
- light: `--color-bg:#f4f6f8`; `--color-surface:#fefefe` (never `#ffffff`); `--color-surface-2:#e4e9ee`; `--color-text:#0b1f38`; `--color-text-muted:#51667e`; `--color-primary:#0b1f38`; `--color-accent:#b3391f`; `--color-brass:#b8873a`; `--color-rope-tan:#d9c49a`; `--text-success:#2e7d4f`; `--text-error:#b3391f`; `--border-default:#e4e9ee`; `--border-success:#2e7d4f`; `--border-error:#b3391f`; `--stripe-field:repeating-linear-gradient(90deg, #0b1f38 0 14px, #ffffff 14px 28px)`; `--rope-border:repeating-linear-gradient(135deg, #b8873a 0 3px, #d9c49a 3px 6px)`. Contrast: brass/rope-tan decorative only (never body text on light); brass fills pair with `#0b1f38` text
- dark: derived/validated dark mode (`@media (prefers-color-scheme: dark)` + `.dark` on `<html>`): bg `#0a1626`, surface `#10233d`, surface-2 `#1a3252`, text `#e9eff6`, muted `#a3b8cf`, keep brass `#b8873a` & rope-tan `#d9c49a`, lighten accent for text (`#e25836`-family); dark variants of `--stripe-field` (e.g., `#274b7a` stripes) & `--rope-border`; `.btn--primary` flips to light fill w/ navy text (or brass fill w/ near-black navy text); `.nav` stays navy w/ brass bottom border
- shape: `--radius-sm:2px`; `--radius-md:6px`; `--radius-lg:12px`; `--radius-pill:999px`; `--shadow-deck:0 8px 20px rgba(11,31,56,0.14)` (`--shadow-md`); `--shadow-deck-sm:0 3px 10px rgba(11,31,56,0.12)` (`--shadow-sm`); `--blur-sm:6px`; `--blur-md:12px`; `--spacing-gap:1rem`; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.2, 0, 0.1, 1)`

## TYPOGRAPHY & ICONS
- fonts: `--font-sans:'Inter', 'Helvetica Neue', system-ui, sans-serif`; `--font-display:'Oswald', 'Helvetica Neue', sans-serif` (Google Fonts)
- scale: `Oswald` uppercase w/ generous letter-spacing for display headings (naval plaque feel) & fluid `clamp()`; `Inter` body
- icons: Google Material Symbols (`anchor`, `sailing`, `explore`, `navigation`, `check`, `menu`, `close`, `dark_mode`, `light_mode`); CSS-only signal-flag strips & brass porthole rings (`aria-hidden="true"`)

## COMPONENT OVERRIDES
- btn: extend `.btn`, `.btn--primary`, `.btn--danger` (distinct in both themes); hover `--shadow-deck`; `:focus-visible` `--color-accent` ring; active `scale(0.97)`; disabled `opacity:0.45`, greyscale; Final CTA submit CSS spinner without dimension shift
- card: extend `.card`; `--color-surface` bg, `6px` navy top border, `--shadow-deck`; hover `translateY(-2px)`; `:focus-within` border highlight; middle pricing tier flagship (`--rope-border` frame, brass `.badge` "Commodore's Choice", `--stripe-field` accent); static content only (do NOT fabricate skeleton/empty states)
- other: extend `.nav`, `.input`, `.badge`; FAQ accordion `<button>` + CSS `grid-template-rows:0fr -> 1fr` (single-open allowed); decorative CSS signal-flag strips & brass porthole ornaments (`aria-hidden="true"`)

## SECTIONS
- header: sticky `.nav` (navy bg, brass bottom border, `backdrop-filter:blur(var(--blur-sm))` + scroll shadow); nav links, theme toggle (`dark_mode`/`light_mode`), mobile hamburger (`menu`/`close` at `--z-dropdown`)
- hero: `--stripe-field` band, CSS brass porthole ornament, naval `Oswald` headline, subcopy, CTAs
- features: 3 `.card` items (`6px` navy top border, Material icons)
- how_it_works: 3 steps; `--stripe-field` section divider
- testimonials: quotes w/ CSS-only brass porthole avatar rings, names, roles
- pricing: 3 tiers w/ feature lists; middle tier flagship (`--rope-border` frame, brass `.badge` "Commodore's Choice", `--stripe-field` accent)
- faq: >=5 FAQ items in accordion
- cta: `--rope-border` framed email capture form; JS email validation -> loading spinner -> "Welcome aboard" confirmation (`aria-live="polite"`)
- footer: `--rope-border` top edge, secondary link columns

## DO / DONT
- do: clean custom CSS (not Tailwind) w/ BEM (`block__element--modifier`); extend exact base classes (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`); validate light & dark contrast
- dont: hardcode hex values outside `:root`/theme blocks; use `#ffffff` surface; fabricate skeleton/empty states; use external images, raw inline SVGs, or local icon files; use island kitsch
