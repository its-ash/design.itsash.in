# THEME: KARESANSUI - A Dry Garden
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s contemporary minimal zen; evokes raked sand, weathered stone, mist, and *ma* (negative space); airy, unhurried typography, generous spacing, slow graceful motion; glassmorphism + neumorphism + soft gradients + blur
- brand: fictional mindfulness/focus product `"Karesansui"`; calm English copy; zero lorem ipsum

## TOKENS
- light: (DEFAULT); `--bg-primary:#F4EEE1`; `--bg-secondary:#EDE5D3`; `--surface-glass:rgba(232,220,200,0.55)`; `--primary:#2B2721` (ink); `--on-primary:#F4EEE1`; `--secondary:#C2AE8B`; `--text-primary:#2B2721`; `--text-secondary:#6B6154` (~5:1 on `#F4EEE1`); `--text-success:#55684F` (muted moss); `--text-error:#A5503C` (muted clay); `--border-default:rgba(107,97,84,0.28)`; `--border-success`/`--border-error` at ~0.45 alpha
- dark: (`.dark` class); `--bg-primary:#2B2721`; `--bg-secondary:#35302A`; `--surface-glass:rgba(53,48,42,0.55)`; `--primary:#E8DCC8` (sand); `--on-primary:#2B2721`; `--secondary:#C2AE8B`; `--text-primary:#F4EEE1`; `--text-secondary:#C2AE8B` (~6.6:1 on `#2B2721`); `--text-success:#9DB48F`; `--text-error:#E8927B`; `--border-default:rgba(194,174,139,0.28)`; `--border-success`/`--border-error` adjusted alpha
- shape: `--radius-sm:10px; --radius-md:18px; --radius-lg:28px`; neumorphic dual `--shadow-sm`/`--shadow-md` (Light e.g. `6px 6px 14px rgba(43,39,33,0.10), -6px -6px 14px rgba(255,254,251,0.75)`; Dark inverted); `--spacing-gap:1.5rem`; container `max-width:1120px`; section padding `clamp(4rem, 10vw, 7rem)`; `--z-dropdown:100; --z-modal:1000; --z-toast:1100`
- motion: `--transition-fast:160ms; --transition-normal:380ms; --ease-standard:cubic-bezier(0.22, 1, 0.36, 1)`; `IntersectionObserver` `.is-visible` (opacity + 16px rise, staggered `transition-delay`); ambient hero orb drift (~24s alternate); all motion neutralized under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Shippori Mincho", serif` (500, 600); `--font-base:"Inter", sans-serif` (400, 500, 600)
- scale: fluid `clamp()` scale; airy leading and generous spacing
- icons: Google Material Symbols Rounded (`light_mode`, `dark_mode`, `south`, `spa`, `filter_hdr`, `self_improvement`, `format_quote`, `check`, `expand_more`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary` bg, `--on-primary` text, inverts per theme), `.btn--ghost` (`--surface-glass` + border), `.btn--danger` (distinct in both themes); focus ring `2px`, `2px` offset from `--secondary`/`--primary`; active `scale(0.98)`
- card: `--surface-glass` with `backdrop-filter:blur(14px) saturate(1.15)` (+ `-webkit-` prefix) + solid fallback inside `@supports not (backdrop-filter: blur(1px))`, `--radius-md`/`--radius-lg`, hairline `--border-default`; hover `translateY(-2px)` + deeper shadow; `.skeleton` shimmer + `.empty-state` pattern defined in CSS
- other: Tailwind CDN (`https://cdn.tailwindcss.com`, no inline config) for structural/alignment/responsive utilities with CSS-var arbitrary values (e.g. `bg-[var(--surface-glass)]`); BEM components + `.is-*` states (`.has-error`); `flex-wrap` (`flex:1 1 300px`) collapsing <768px; neumorphic inset shadows reserved for embedded controls (icon chips, step markers, inputs); `.input-group` wraps `<label>`, inset-neumorphic input, `aria-live="polite"` error container

## SECTIONS
- header: sticky glass bar (`.is-scrolled` deepens glass/shadow); brand wordmark, anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, compact CTA; mobile hamburger opens animated `.is-open` drawer (`--z-modal`)
- hero: CSS-only garden: layered radial mist gradients (`#E8DCC8 -> #F4EEE1` + `#C2AE8B` washes), `blur(64px)` low-opacity "stone" orbs (24s drift), `repeating-radial-gradient` raked-sand arcs (<=6% opacity); glass panel with `<h1>` (e.g. `"Cultivate a quieter mind, one stone at a time."`), supporting paragraph, `.btn--primary` (`#pricing`) + `.btn--ghost` (`#how-it-works`); decorative `south` scroll cue
- features: 3 glass cards with neumorphic icon chips (`spa`, `filter_hdr`, `self_improvement`), `<h3>`, copy; staggered reveal
- how_it_works: 3 steps in flex-wrap row; `01` / `02` / `03` in neumorphic circles connected by pseudo-element hairline (vertical on mobile); themes: *Rake* (clear the noise), *Place* (set your stones), *Contemplate* (return to stillness)
- testimonials: 3 quote cards; `format_quote`, fictional English quotes, initials avatar circle (`--secondary` bg), name + role
- pricing: 3 tiers in flex-wrap row; middle `.pricing-card--featured` (accent border, `"Most chosen"` badge, elevation, `.btn--primary`; others `.btn--ghost`); tier name, monthly price, blurb, `check` feature list
- faq: 5-6 items (`button.faq__trigger` + `role="region"` panel, rotating `expand_more`, CSS transition) covering experience required, cancel anytime, offline use, privacy, team use
- cta: full-width glass panel over gradient wash; heading, copy, email `.input-group` + submit (~900ms `.is-loading` -> inline `aria-live` success with `check` icon)
- footer: inverted grounding block (`--primary` bg + `--on-primary` text in both themes); brand + 1-line description; 2-3 link columns (Product, Company, Support); Material social icons; copyright + legal links

## DO / DONT
- do: default to Light while supporting full Dark toggle; preserve glass `@supports` fallback; use `flex-wrap` for multi-column rows
- dont: place neumorphic-styled body text on ambiguous surfaces; use `#ffffff` (use `#fefefe` max); put inline JS or `style="..."` in HTML
