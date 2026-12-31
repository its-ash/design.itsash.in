# THEME: Astryx Matcha
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: earthy matcha-green wellness, calm, fresh, organic 2026 Meta aesthetic; vibrant greens strictly as accents over warm neutral cream surfaces, generous whitespace, 12px+ rounded organic surfaces, soft elevation
- brand: "Astryx Matcha"; calm, fresh, confident English wellness copy; BEM naming only (`block__element--modifier`); pure custom CSS (no framework CDN) or 1:1 token-mapped Tailwind; `localStorage` key `astryx-theme`

## TOKENS
- light: `--accent:#0D8626`; `--primary:#0D8626`; `--primary-bright:#0B991F`; `--primary-light:#24BB5E`; `--secondary:#6E7C59` (muted olive); `--on-primary:#FEFEFE` (text on primary green surfaces); `--bg-primary:#F8F5F0` (warm cream page, never `#ffffff`); `--bg-secondary:#FEFEFE` (cards); `--bg-alt:#F1EDE3` (alternating band); `--bg-tint:rgba(13,134,38,0.08)` (green wash for chips/badges); `--text-primary:#1A1A1A`; `--text-secondary:#55524A` (warm gray); `--text-success:#0B991F`; `--text-error:#B3261E`; `--border-default:#E3DDCE`; `--border-error:#B3261E`; `--border-success:#0D8626`; `--focus-ring:rgba(13,134,38,0.45)`
- dark: `:root.dark` / `.dark` on `<html>`: `--accent:#24BB5E`; `--primary:#24BB5E`; `--primary-light:#4AD57C`; `--secondary:#9AA47E`; `--on-primary:#0F130D` (pairing FLIPS to dark text on bright green); `--bg-primary:#131711`; `--bg-secondary:#1C2117`; `--bg-alt:#171C14`; `--bg-tint:rgba(36,187,94,0.12)`; `--text-primary:#F2EFE6`; `--text-secondary:#B7B3A4`; `--text-success:#24BB5E`; `--text-error:#FFB4AB`; `--border-default:#2B3123`; `--border-error:#FFB4AB`; `--border-success:#24BB5E`; `--focus-ring:rgba(36,187,94,0.50)`; deepen/soften shadows
- shape: `--radius-sm:8px`; `--radius-md:12px`; `--radius-lg:20px`; `--radius-full:999px`; `--shadow-sm:0 1px 2px rgba(26,26,26,0.06)`; `--shadow-md:0 8px 24px rgba(26,26,26,0.10)`; `--spacing-gap:1rem`; `--z-dropdown:100`; `--z-modal:400`; `--z-toast:600`; `--header-height:64px`; breakpoints ~640/768/960px
- motion: `--transition-fast:175ms`; `--transition-normal:410ms`; `--ease-standard:cubic-bezier(0.24,1,0.4,1)`; transition explicit properties (`color, background-color, border-color, box-shadow, transform`), never `all`; `scroll-padding-top:var(--header-height)` under `prefers-reduced-motion: no-preference`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`: `Figtree` (400,500,600,700,800) -> `--font-base:'Figtree', system-ui, -apple-system, 'Segoe UI', sans-serif` (system-first feel)
- scale: `h1` `clamp(2.5rem,5.5vw+1rem,4.25rem)` w800 lh1.05 ls-0.02em; `h2` `clamp(1.875rem,3vw+0.5rem,2.75rem)` w700; `h3` `1.25-1.5rem` w600; body `1-1.125rem` lh1.6; meta/small `0.875rem`
- icons: Material Symbols Rounded; valid glyphs: `eco`, `spa`, `bolt`, `energy_savings_leaf`, `schedule`, `timer`, `verified`, `check`, `check_circle`, `star`, `expand_more`, `menu`, `close`, `arrow_forward`, `mail`, `error`, `progress`, `light_mode`, `dark_mode`, `workspace_premium`, `local_shipping`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`--primary` + `--on-primary`), `.btn--outline` (transparent + `--border-default` + `--text-primary`); `--radius-md`, weight 600; `:focus-visible` `box-shadow:0 0 0 3px var(--focus-ring)`; `.is-loading` (CSS border spinner or animated `progress` icon), `.is-success`/`.is-error`
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`); hover `translateY(-2px)`; focus-within border `--primary`; `.skeleton` shimmer utility class in CSS (no markup usage needed)
- other: `.faq__trigger` inside `<h3>` (`grid-template-rows:0fr->1fr`, `expand_more` rotates 180deg, no modals); `.input` min-height 44px, `--bg-secondary`, `--radius-md`, `.is-valid` (trailing `check`), `.is-invalid` (error icon + `--text-error` + `aria-describedby` + `aria-live="polite"`); consistent section-header pattern (green-tinted eyebrow chip + `h2` + 1 supporting sentence)

## SECTIONS
- header: sticky solid `--bg-primary` bar + bottom border (optional backdrop blur); wordmark "Astryx Matcha" + `eco` icon, anchor nav (`Features`, `How It Works`, `Testimonials`, `Pricing`, `FAQ`), theme toggle (`light_mode`/`dark_mode`), compact "Get Started" `.btn--primary` -> `#pricing`; <768px hamburger (`aria-expanded`, `aria-controls`) toggling flex-col panel (Esc & link-click close)
- hero: 2-col flex desktop (copy left, visual right), stacked/centered mobile; green-tint eyebrow chip ("2026 First Harvest - Now Available"), fluid `h1`, 1-2 sentence subhead, primary "Start Your Ritual" -> `#pricing` + outline "See How It Works" -> `#how-it-works`, 5x `star` social proof row (`aria-label` e.g. "Rated 4.9 out of 5"); pure-CSS visual: layered rounded panel with green gradient wash + floating mini stat-chips with Material icons ("80mg natural caffeine", "L-theanine rich") + soft shadows
- features: 3 `.card`s (flex row -> col): icon in green-tint circle, `h3`, 2-3 sentence body, "Learn more" link; angles: steady crash-free energy, ceremonial-grade organic single-origin sourcing, 90-second ritual
- how_it_works: 3 steps in row on desktop with Material `arrow_forward` separators (hidden mobile); numbered green badge (`01`/`02`/`03`), optional icon, `h3`, short copy (choose blend -> whisk in 90s -> calm focus all day)
- testimonials: 3 `.card`s (flex row -> col): `figure > blockquote` (1-2 sentences), 5-star row with accessible rating label, initials avatar circle (olive/green tint), `figcaption` name + role (e.g. yoga instructor, startup founder, nutritionist)
- pricing: 3 tiers: `Starter` / `Ritual` (featured) / `Connoisseur`; "Most Popular" chip + distinct AA-compliant green treatment (primary border + tinted bg, or inverted green surface with `--on-primary` text) + slight elevation on `Ritual`; price + "/month", blurb, `check` feature list, CTA (primary on featured, outline elsewhere), "billed monthly, cancel anytime" note
- faq: 5-6 items (sourcing/quality, caffeine vs coffee, prep time/equipment, taste profile, shipping, guarantee/refund)
- cta: full-width band with theme-aware green surface (tinted or bold primary + `--on-primary`), `h2` + 1 sentence + email capture form (input grows + fixed btn row desktop, stacked mobile); loading -> `.is-success` ("Welcome to the ritual - check your inbox.") announced via `aria-live`
- footer: brand block (wordmark + tagline + `eco`) + 3 link columns: `Product` (Features, Pricing, FAQ real anchors), `Company` (About, Journal, Contact), `Support` (Help Center, Shipping, Privacy, Terms); `href="#"` ok for unspecified pages; bottom bar "(c) 2026 Astryx Matcha. All rights reserved." + legal links

## DO / DONT
- do: flip `--on-primary` from `#FEFEFE` (light) to `#0F130D` (dark) so green buttons keep AA contrast; use green tokens strictly as accents; keep BEM consistent; omit modals/popups/danger buttons from markup
- dont: never use `#ffffff` page bg; never use `transition:all`; never use low-contrast green for long body copy; never add unrequested modals or placeholder images
