# THEME: Hero-Centric Design
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS, 2020s Modern; dramatic full-viewport hero, compelling headline, high-contrast CTA, CSS product showcase, above-the-fold value proposition; Full Light + Full Dark.
- brand: Invent 1 coherent fictional B2B SaaS product (suggested: `Flowbase`, team workflow & analytics platform); polished marketing English copy; no lorem ipsum; 5 fictional company wordmarks in trust strip.

## TOKENS
- light: `--bg-primary:#f6f7fb`; `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#101828`; `--text-secondary:#475467`; `--primary:#4f46e5`; `--accent:#7c3aed`; `--text-success:#067647`; `--text-error:#b42318`; `--border-default:#e4e7ec`; plus `--secondary`, `--primary-soft`, `--accent-soft`, `--border-error`, `--border-success`.
- dark: `.dark` on `<html>` (`localStorage` key `theme`, fallback `prefers-color-scheme`; first statement of `script.js` applies theme and updates `<meta name="theme-color">`); `--bg-primary:#0b1120`; `--bg-secondary:#151d2e`; `--text-primary:#f2f4f7`; `--text-secondary:#98a2b3`; `--primary:#818cf8`; `--accent:#a78bfa`; `--text-success:#47cd89`; `--text-error:#f97066`; `--border-default:#2a3550`; softened shadows in dark mode.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--shadow-lg` (hover elevation); `--spacing-gap`; `--z-dropdown` (sticky header), `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; staggered hero fade-up load animations; `IntersectionObserver` `.reveal--visible` (initial hidden state scoped under `html.js`, staggered `transition-delay`); subtle rAF `translateY` parallax on hero orbs (passive listeners); CTA glow/pulse; smooth anchor scroll with `scroll-margin-top`; disable parallax, glow/pulse, float, load animations, and smooth scroll under `prefers-reduced-motion: reduce`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Sora` (600-800, `--font-display`) + `Inter` (400-600, `--font-base`); Tailwind Play CDN (`https://cdn.tailwindcss.com`) allowed ONLY for layout/spacing/breakpoints (no Tailwind color utilities or `dark:` variants; all colors/type/shadows/radii/effects via CSS vars + BEM classes in `style.css`).
- scale: fluid `clamp()` typography; breakpoints ~640/768/1024px; `overflow-x:clip` on `body`.
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded" aria-hidden="true">`: `light_mode`, `dark_mode`, `menu`, `play_circle`, `close`, `insights`, `bolt`, `shield_lock`, `format_quote`, `star`, `check_circle`, `expand_more`); zero inline SVGs, local icons, or external images/videos.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (gradient `--primary` -> `--accent`, white text, glow shadow, hover brightness + `scale(1.05)`), `.btn--secondary` (transparent, `--border-default`, `--text-primary`, tinted hover), `.btn--ghost`; active `scale(0.97)`; `.is-loading` CSS border spinner preserving dimensions; `.is-success` / `.is-error`.
- card: `.card` (`--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`, hover `translateY(-2px)` + elevation); `:focus-within` border -> `--primary`; `.card--featured` (accent border, "Most popular" badge, stronger elevation); `.skeleton` shimmer + `.empty-state`.
- other: `.input-group` reserved error `min-height` + `aria-live="polite"`; demo modal (`role="dialog"`, `aria-modal="true"`, `aria-labelledby`, `--z-modal`) triggered by "Watch demo", opening/open/~800ms loading spinner/closing CSS transitions, CSS-composed mock video player (play icon, progress bar, controls), focus trap + `Esc`/overlay close + scroll lock; FAQ `<details>`/`<summary>` with `expand_more` 180deg rotation.

## SECTIONS
- header: sticky (`--z-dropdown`), semi-transparent blurred bg; Material Symbol + wordmark logo, nav links (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, desktop CTA, mobile hamburger (`menu`, `aria-expanded`, slide-down panel closing on link click/`Esc`).
- hero: `min-height:100vh` (`100svh` fallback), `display:flex; align-items:center`; layered `linear-gradient`/`radial-gradient` + CSS grid pattern + parallax blurred orbs; centered text (`max-width:800px`): eyebrow badge -> 60-80 char H1 with `text-shadow` -> subheadline -> CTA row ("Start free trial" glow/pulse -> `#pricing`, "Watch demo" `play_circle` -> modal) -> trust row ("Trusted by 4,000+ teams" + 5 fictional company wordmarks); below text: CSS browser-window product mockup (chrome bar with dots/URL pill, mini icon sidebar, stat cards, animated CSS bar chart, `--shadow-lg`); staggered fade-up on load.
- features: eyebrow + H2 + lede; 3 cards (1 col mobile -> 3 cols >=768px) with tinted icon tiles (`insights`, `bolt`, `shield_lock`), H3, description.
- how_it_works: 3 numbered steps (01/02/03 accent-gradient badges), Material Symbol, H3, description; horizontal pseudo-element connector on desktop, vertical/hidden on mobile.
- testimonials: `--primary-soft` trust band; 3 cards with `format_quote`, 2-3 sentence quote, 5 `star` icons + sr-only "Rated 5 out of 5 stars", CSS initials avatar circle, name, role @ company.
- pricing: Monthly | Annual ("Save 20%") segmented control (`role="group"`, `aria-pressed`, `aria-live="polite"` prices, annual shows "/mo, billed annually"); 3 tiers: Starter, Pro (`.card--featured`), Enterprise; `check_circle` (`--text-success`) / `close` muted icons; primary CTA on Pro, secondary elsewhere.
- faq: 5 `<details>`/`<summary>` items with `expand_more` 180deg rotation.
- cta: full-width `--primary` -> `--accent` gradient band (AA-verified white text) + glow orbs; H2 + subheadline + email `.input-group` (row desktop, col mobile) + "Free 14-day trial · No credit card required".
- footer: deep-toned band (dark slate in light mode; distinct from `--bg-primary` in dark mode); 4 cols: brand (logo, tagline, social icon links with `aria-label`) + Product, Company, Resources; bottom bar with copyright + Privacy Policy, Terms, Security (`href="#"` allowed only for unspecified links).

## DO / DONT
- do: build the hero browser dashboard mockup and modal demo player purely from styled DOM + CSS; organize `style.css` into tokens, base, components, sections, utilities, media queries.
- dont: use Tailwind color utilities or `dark:` variants, `#ffffff`, external image/video files, inline SVGs, or lorem ipsum.
