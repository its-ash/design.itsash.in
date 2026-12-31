# THEME: Blue Professional
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Corporate editorial SaaS; warm cream paper with single electric cobalt accent, ink-black text, authority through restraint, whitespace, hairline borders, zero decorative clutter
- brand: Fictional B2B SaaS workflow and analytics platform "Meridian"; plain-spoken professional English copy; framework-free custom CSS in `style.css` + BEM only (if Tailwind used, map to `:root`, no hard-coded hex outside `:root`)

## TOKENS
- light: `--primary:#1E2BFA` (electric cobalt, ONLY accent); `--secondary:#1A24D8` (darkened cobalt, hover/pressed only); `--bg-primary:#FDFAE7` (warm cream); `--bg-secondary:#FEFEFE` (elevated cards, never `#ffffff`); `--text-primary:#111111` (ink black); `--text-secondary:#6B6B6B`; `--text-on-primary:#FEFEFE`; `--text-success:#1E7A3C`; `--border-success:#1E7A3C`; `--text-error:#C21F1F`; `--border-error:#C21F1F`; `--border-default:#E6DFC9`; `color-scheme:light`; pairing: cream/elevated + ink, cobalt + `--text-on-primary`
- dark: overrides "None" source spec under `@media (prefers-color-scheme: dark)` and `.dark` (light remains default/primary, no dark-only design elements): `--primary:#6E79FF`; `--secondary:#8B94FF`; `--text-on-primary:#141311`; `--bg-primary:#141311`; `--bg-secondary:#1E1C18`; `--text-primary:#F7F3E6`; `--text-secondary:#A9A399`; `--border-default:#2E2B24`; `--text-success:#4ADE80`; `--border-success:#4ADE80`; `--text-error:#FF7B7B`; `--border-error:#FF7B7B`; `--shadow-sm:0 1px 2px rgba(0,0,0,.4)`; `--shadow-md:0 6px 16px rgba(0,0,0,.55)`; `color-scheme:dark`
- shape: `--radius-sm:4px`; `--radius-md:4px`; `--radius-lg:4px` (flat 4px system; pill shapes and circles forbidden); 1px `--border-default` hairlines (2px `--primary` on featured pricing); `--shadow-sm:0 1px 2px rgba(17,17,17,.06)`; `--shadow-md:0 6px 16px rgba(17,17,17,.10)`; `--spacing-gap:1.5rem`; container `max-width:1120px`, `>=1.25rem` padding; `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`
- motion: `--transition-fast:200ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(.4,0,.2,1)`; wrap motion in `@media (prefers-reduced-motion: no-preference)` with instant fallback

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk', sans-serif` (500;700) for h1-h3, prices, step numerals, wordmark; `--font-base:'Inter', sans-serif` (400;500;600;700) for body, nav, buttons, labels
- scale: h1 `clamp(2.5rem,5vw,3.75rem)`; h2 `clamp(2rem,3vw,2.5rem)`; h3 `1.25rem`; body `1rem` lh `1.6`; eyebrow labels Inter 600 `0.75rem` uppercase tracking `.08em` in `--primary`
- icons: Google Material Symbols Outlined (`opsz,wght,FILL,GRAD@24,400,0,0`); glyphs: `dark_mode`/`light_mode`, `bolt`, `shield`, `monitoring`, `check`, `expand_more`, `progress`

## COMPONENT OVERRIDES
- btn: Inter 600, 4px radius; `.btn--primary` (`--primary` bg, `--text-on-primary`, hover `--secondary`), `.btn--secondary` (transparent, 1px `--border-default`, ink text), `.btn--inverse` (`--bg-primary` bg, `--primary` text for cobalt CTA band), `.btn--sm` (header); focus `outline:2px solid var(--primary); outline-offset:2px` (`--text-on-primary` inside cobalt band); active `scale(0.97)`; `.is-loading` spinning `progress` icon (`.8s linear infinite`, fixed min-width); `.is-success` `--border-success`+`--text-success`+`check`; no `.btn--danger` actions on page
- card: `--bg-secondary`, 1px `--border-default`, 4px radius, `1.5-2rem` padding, centered icon/heading headers + left-aligned body text; feature and testimonial cards are static (no hover transform/fake affordances); only `.card--pricing` lifts `translateY(-2px)` + `--shadow-md` and highlights border on `:focus-within`; `.card--pricing--featured` 2px `--primary` border + `--shadow-md` + "Most popular" chip (`--primary` bg, `--text-on-primary`, 4px radius); no skeleton/empty cards
- other: NO forms/newsletter inputs anywhere on page; NO modals, popups, toasts, or carousels; FAQ ARIA accordion (`<h3>` wrapping `<button aria-expanded aria-controls>`, `role="region"`, `expand_more` 180deg, first item open by default, multiple may stay open, collapsed content non-focusable)

## SECTIONS
- header: sticky `--bg-primary`, 1px `--border-default` bottom; Space Grotesk "Meridian" wordmark; anchor links (Features, How it works, Testimonials, Pricing, FAQ); theme toggle (`localStorage` key `meridian-theme`); `.btn--primary` `.btn--sm` "Get started" -> `#get-started`; mobile hamburger (`--z-dropdown`, Esc closes)
- hero: `#hero`; centered flex col, `~8rem` vertical padding; cobalt eyebrow; Space Grotesk `h1` (at most 1 word in cobalt); muted subcopy (<=2 lines); `.btn--primary` "Get started free" -> `#get-started` + `.btn--secondary` "See how it works" -> `#how-it-works`; muted trust line ("Trusted by 10,000+ teams")
- features: `#features`; `h2` + muted subline; 3 static `.card--feature` cards; 24px `--primary` Material icon (`bolt`, `shield`, `monitoring`) inside 44px cream 4px-radius 1px-bordered chip, Space Grotesk `h3`, muted copy
- how_it_works: `#how-it-works`; 3 steps; large cobalt Space Grotesk 700 numerals (`01`, `02`, `03`), optional icon, `h3`, muted copy; whitespace only (no connectors)
- testimonials: `#testimonials`; 3 static `.card--testimonial` cards; `1.125rem` ink quote with curly quotes; 44px square cream 1px-bordered chip with cobalt Space Grotesk initials, Inter 600 name, muted role/company (no star ratings, no photos)
- pricing: `#pricing`; 3 `.card--pricing` tiers: Free ($0), Pro ($29/user/month, `--featured`), Enterprise ("Custom"); tier name, large price + muted period, one-line desc, 4-6 rows with cobalt `check` icons, full-width CTA -> `#get-started`
- faq: `#faq`; `~760px` centered container; `h2` + 6 accordion items (security, integrations, onboarding, cancellation, team size, support)
- cta: `#get-started`; full-width `--primary` cobalt band with `--text-on-primary` text; Space Grotesk headline, short subcopy, `.btn--inverse`; click triggers `.is-loading` (~1.2s) -> `.is-success` ("Thanks - we'll be in touch" + `check` + `.visually-hidden` `aria-live="polite"`) -> reverts after ~2s
- footer: cream, 1px top border; brand block + 3 columns (Product, Company, Legal); muted links hover -> cobalt; bottom bar with copyright year Meridian, Privacy/Terms/Status, "Back to top" (no newsletter form)

## DO / DONT
- do: reserve cobalt strictly for interactive/semantic elements (buttons, links, icons, eyebrows, step numerals, featured borders, focus rings, final CTA band); keep flat 4px radius everywhere
- dont: add gradients, blobs, patterns, illustrations, stock photos, star ratings, pill/circular shapes, CSS Grid, forms/newsletter fields, modals/popups/toasts/carousels, inline SVGs, or hover transforms on static feature/testimonial cards
