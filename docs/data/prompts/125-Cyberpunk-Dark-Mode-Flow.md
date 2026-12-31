# THEME: Cyberpunk Dark Mode Flow
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: futuristic, analytical, sophisticated; Sleek Future cyberpunk, neon, circuit, glow, tech; smooth digital matte surfaces (low-sheen fills; glows live on 1px strokes and borders, not large fills).
- brand: fictional real-time data-pipeline and analytics platform **"Flow"** ("route, monitor, and optimize live data streams"); English marketing copy.

## TOKENS
- light: none (dark-native theme; mirror tokens in `:root`, `.dark`, `@media (prefers-color-scheme: dark)`; `script.js` applies `.dark` to `<html>` and persists key e.g. `flow-theme` in `localStorage`; omit light palette and visible toggle).
- dark: `--primary: #00c4fa` (neon blue); `--secondary: #bd00ff` (soft purple); `--bg-primary: #080a12` (deep space); `--bg-secondary: #1a1d26` (dark grey matte panels); `--text-primary: #ffffff`; `--text-secondary: #9aa8c7` (cool steel, AA on `--bg-primary`); `--text-success: #00ff9d` (neon green); `--text-error: #ff2e63` (neon magenta-red); `--border-default: rgba(0, 196, 250, 0.28)`; `--border-success: #00ff9d`; `--border-error: #ff2e63`; contrast: neon fills (`#00c4fa`, `#00ff9d`) must use `#080a12` text (never white-on-neon); `--secondary` (`#bd00ff`) reserved for borders, glows, gradients, large display type (never small body text).
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--glow-primary: 0 0 8px #00c4fa`; `--glow-primary-strong: 0 0 8px #00c4fa, 0 0 28px rgba(0, 196, 250, 0.35)`; `--glow-secondary: 0 0 8px #bd00ff`; `--glow-success: 0 0 8px #00ff9d`; `--glow-error: 0 0 8px #ff2e63`; `--shadow-sm: 0 2px 10px rgba(0, 0, 0, 0.45)`; `--shadow-md: 0 10px 30px rgba(0, 0, 0, 0.55)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 1100`; `--z-toast: 1200`; container max-width ~`72rem`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; IntersectionObserver `.is-visible` scroll reveal (staggered translateY + opacity; progressive enhancement so content visible without JS); circuit pulse + traveling pulse animations; `prefers-reduced-motion` disables all motion (near-zero durations) and guards smooth scrolling.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`: `--font-base: 'Sora', sans-serif` (400/600/700/800); `--font-mono: 'JetBrains Mono', monospace` (400/600; eyebrows, stats, prices, step numerals); Tailwind Play CDN for structural utilities only (no inline `tailwind.config`) + BEM classes in `style.css`.
- scale: fluid `clamp()`, body >=16px, line-height >=1.5; `::selection` in `--primary` with `#080a12` text; custom dark scrollbar.
- icons: Google Material Symbols Rounded via Google Fonts (`hub`, `menu`, `bolt`, `shield`, `insights`, `star`, `check_circle`, `error`, `expand_more`, `mail`, `forum`, `code`, `public`, `close`); no inline SVGs, local files, or emoji-as-icons.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (neon-blue fill, `#080a12` text, `--glow-primary`), `.btn--ghost` (transparent, `--border-default`, `--primary` text), `.btn--danger` (`--text-error`/`--border-error` + `--glow-error`); `--radius-sm`, Sora 600; hover intensifies glow to `--glow-primary-strong` + brightness lift; focus-visible `outline: 2px solid var(--primary); outline-offset: 2px` + glow; active `scale(0.97)`; `.is-loading` CSS border spinner or pulsing Material Symbol.
- card: `.card` with `--bg-secondary` + subtle matte top highlight (`rgba(255,255,255,0.03)` inset, no glossy fills), 1px `--border-default`, `--radius-md`, `--shadow-sm`; emphasis surfaces (primary buttons, featured pricing card, Final CTA `.card--cta`) apply seed CSS (`border: 1px solid #00c4fa; box-shadow: 0 0 8px #00c4fa`); hover border -> `--primary`, `--glow-primary`, `translateY(-2px)`.
- other:
  - input: `.input-group`; focus neon ring `box-shadow: 0 0 0 3px rgba(0,196,250,0.35)` + border `--primary`; valid `--border-success` + `check_circle`; invalid `--border-error` + `error` + inline error text.
  - modal: `.modal` ("Join the Flow" signup: name, email, submit), triggered by Hero "Get Started" CTA and all Pricing CTAs; backdrop `rgba(8,10,18,0.8)` + blur, `--z-modal`, fade + scale-in.
  - toast: top-right, `--z-toast`, `aria-live="polite"`, auto-dismiss, `close` icon button; triggered on Final CTA submit success.

## SECTIONS
- header: fixed `rgba(8,10,18,0.7)` + backdrop blur, bottom border `--border-default`; text logo + Material Symbol (`hub`), anchor links (Features, How It Works, Testimonials, Pricing, FAQ), CTA button; mobile `menu` dropdown panel (`--z-dropdown`, `aria-expanded`).
- hero: `min-height: 90vh`, centered flex column; faint circuit grid via layered CSS gradients (`repeating-linear-gradient(0deg, rgba(0,196,250,0.05) 0 1px, transparent 1px 48px)` + 90deg + radial node dots) + 1 animated glowing self-emitting neon stroke; mono eyebrow (`// REAL-TIME DATA FLOW`), `<h1>` with 1 keyword in `#00c4fa -> #bd00ff` gradient text-clip + glow, subheadline (`--text-secondary`), primary CTA (modal) + ghost CTA (scroll to Features), 3-item stats row with mono numerals (e.g., 99.99% uptime, sub-8ms latency, 12,000+ teams).
- features: mono eyebrow + `h2` + support line; 3 `.card`s (row -> column) with neon-ringed Material Symbol chip rotating blue/green/purple (`bolt`, `shield`, `insights`), `h3`, description, "Learn more" link.
- how_it_works: 3 `.step` blocks (connect sources -> route & transform -> monitor & optimize) with mono numeral chip (01/02/03), Material Symbol, `h3`, text, connected by glowing circuit-trace line (CSS pseudo-element gradient + traveling pulse).
- testimonials: 3 quote `.card`s; quote, `star` rating icons, initials avatar inside neon-gradient ring (no external images), name + role.
- pricing: 3 `.pricing-card`s: Initiate ($0), Flow Pro ($29/mo, featured: "Most Popular" badge, `--glow-primary-strong`, slight elevation, `.btn--primary`), Enterprise (Custom); large mono price, billing note, green `check_circle` feature list; outer tiers `.btn--ghost`; all open modal.
- faq: 5-6 items (`<button aria-expanded="false">` + CSS-animated panel + rotating `expand_more`); covers Flow overview, security/encryption, latency, integrations, free-tier limits, cancellation.
- cta: large glowing `.card--cta` panel; `h2`, support line, inline `.input-group` + `.btn--primary` (row -> column mobile) -> toast on success.
- footer: top border `--border-default`; brand blurb + 3-4 link columns (Product, Company, Resources, Legal), Material Symbol social row (`mail`, `forum`, `code`, `public`), bottom copyright + legal links; hover neon text + underline glow.

## DO / DONT
- do: confine glows to 1px strokes/borders on smooth matte panels; pair solid/gradient `#00c4fa`/`#00ff9d` fills with `#080a12` text; ensure content stays visible without JS; apply `.dark` + `localStorage` persistence.
- dont: never use white text on neon fills, small body text in `#bd00ff`, light palette/toggle, inline `tailwind.config`, external images, or inline SVGs/emojis.
