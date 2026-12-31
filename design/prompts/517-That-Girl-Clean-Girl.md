# THEME: That Girl / Clean Girl
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2021-present airy wellness lifestyle aesthetic; beige/white/sage neutrals, matcha/journaling/gym culture, soft serif display + clean sans body, generous whitespace, ultra-soft shadows instead of loud borders; calm, nothing shouts
- brand: "Rise" clean-girl routine app (gentle habit tracking, guided journaling, morning/matcha rituals, movement); calm second-person English copy ("Become her."); no lorem ipsum

## TOKENS
- light: `--primary:#9caf88` (sage); `--secondary:#c99f7a` (warm tan); `--bg-primary:#f7f3ec`; `--bg-secondary:#fefefe` (adjusted from `#ffffff`); `--surface-strong:#f0ebe1`; `--text-primary:#4a4238`; `--text-secondary:#8a7f6d` (~3.3:1 on `--bg-primary`, secondary/large text only, never body); `--text-on-primary:#232a1c` (mandatory dark text on `#9caf88`, never white); `--text-success:#4f6b3d`; `--text-error:#ad4a38`; `--border-default:#e4dcc9`; `--border-error:#d99585`; `--border-success:#cdd9c0`; `--air-wash:linear-gradient(180deg,#fbf9f4 0%,#f7f3ec 100%)`; `--sage-ring:0 0 0 3px rgba(156,175,136,0.18)`
- dark: `@media (prefers-color-scheme:dark)` + winning `.dark` on `<html>`, `localStorage` key `rise-theme`; `--bg-primary:#201d17`; `--bg-secondary:#2a261f`; `--surface-strong:#342f26`; `--border-default:#3f3a30`; `--text-primary:#f1ece2`; `--text-secondary:#b0a692`; `--primary:#b9cba6`; `--secondary:#dcb691`; `--text-on-primary:#1d2415`; `--text-success:#a9c794`; `--text-error:#e5a08f`; `--border-error:#a05c4b`; `--border-success:#5c7048`; `--air-wash:linear-gradient(180deg,#26221b 0%,#201d17 100%)`; `--sage-ring:0 0 0 3px rgba(185,203,166,0.22)`; darkened shadows (`rgba(0,0,0,0.35)`)
- shape: `--radius-sm:10px`; `--radius-md:16px`; `--radius-lg:24px`; `--radius-pill:999px`; source `--shadow-sm/md/lg`; `--spacing-gap:24px` + `--space-*` (`--space-8` card padding); `--z-nav:40`; `--z-dropdown:100`; `--z-modal:1000`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.2,0,0,1)`; optional IntersectionObserver fade-up reveals (default visible without JS) disabled under `prefers-reduced-motion:reduce` (also removes transforms and sets `scroll-behavior:auto`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Fraunces` (`--font-display`) for headlines, section titles, prices; `Inter` (`--font-base`) for body/UI; custom CSS only (tokens -> base/reset -> components -> sections)
- scale: fluid `clamp()` typography across ~640/820/1024px breakpoints
- icons: `Material Symbols Rounded` (`spa`, `local_cafe`, `self_improvement`, `checklist`, `edit_note`, `fitness_center`, `star`, `check`, `check_circle`, `error`, `expand_more`, `progress_activity`, `light_mode`/`dark_mode`, `menu`, `arrow_outward`); no inline SVGs, local files, or fake social brand logo icons (footer social links are text links, optionally with `arrow_outward`)

## COMPONENT OVERRIDES
- btn: pill radius; `.btn` (soft surface + border + `--shadow-sm`), `.btn--primary` (sage `--primary` bg + dark `--text-on-primary`), `.btn--ghost` (transparent, sage text); hover `translateY(-1px)` + `--shadow-md`; focus-visible `--sage-ring`; `.is-loading` (`progress_activity` or CSS border spinner, no size shift)
- card: `--bg-secondary`, `1px solid --border-default`, `--radius-lg`, `--shadow-md`, `--space-8` padding; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` sage border; shimmer utility only if async loading simulated; no unused empty-state CSS
- other: `.nav` sticky pill navbar; `<button aria-expanded aria-controls>` + `role="region"` FAQ accordion via `grid-template-rows:0fr->1fr` + 180deg `expand_more`; BEM throughout (`.btn--primary`, `.card__title`, `.input-group__error`)

## SECTIONS
- header: sticky pill `.nav` with Fraunces wordmark "Rise", links (Features, How It Works, Testimonials, Pricing, FAQ), `light_mode`/`dark_mode` toggle, "Start free" CTA; `<820px` collapses to `menu` panel (`--z-dropdown`, `Esc` + outside-click close, moves focus in)
- hero: badge pill (`spa` + "The clean girl operating system"), Fraunces H1 ("Become her."), Inter subcopy, "Start your routine, free" + "See how it works"; CSS-only visual of layered floating cards: journal card (`repeating-linear-gradient` ruled lines), matcha card (`local_cafe`), workout card (`self_improvement`) over low-alpha radial sage/tan blobs
- features: 3 cards: "Gentle habit tracking" (`checklist`), "Guided journaling" (`edit_note`), "Movement that fits" (`fitness_center`)
- how_it_works: 3 steps (01/02/03: "Design your sunrise" -> "Live the routine" -> "Reflect & rise") with icons + connecting line (horizontal 3-col desktop, vertical timeline mobile)
- testimonials: 3 quote cards, 5 `star` icons with `aria-label`, first name + descriptor (e.g. "Maya R., 5AM club, member since 2023")
- pricing: 3 tiers: "Morning Flow" (Free), "That Girl" (`$9/mo`, highlighted sage ring/border, "Most popular" badge, slight elevation), "Studio" (`$18/mo`); `check` feature lists; full button states
- faq: 5 Q&As (cancellation, equipment needs, offline use, "is this another guilt-trip app?", dark mode)
- cta: full-width `--surface-strong` / `--air-wash` panel, Fraunces headline ("Your era starts tomorrow, 6AM."), email `.input-group` with loading -> success ("You're on the list") and error states
- footer: brand block + tagline; 4 columns (Product, Company, Resources, Legal); text-only social links (`arrow_outward` optional); copyright

## DO / DONT
- do: pair `--primary` sage (`#9caf88`) buttons with dark `--text-on-primary` (`#232a1c`); restrict `--text-secondary` (`#8a7f6d`) to secondary/large text only (use `--text-primary` for body); verify WCAG AA in both light and dark modes
- dont: put white text on `#9caf88` sage buttons; use `#ffffff` on surfaces (use `#fefefe`); invent dead empty-state CSS or fake social brand logo icons; use lorem ipsum
