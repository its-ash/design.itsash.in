# THEME: Digital Ecosystem (Dark Tech & Cyber)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Connected Entertainment; vibrant, interactive, community-driven, neon, cyber; pure custom CSS organized with `@layer tokens, base, components, utilities` (no Tailwind/frameworks); dark-first boot (`[data-theme]` or `.dark` on `<html>`, `localStorage` key `nexora-theme`; defaults to dark on first visit, checks `prefers-color-scheme` only if unset).
- brand: NEXORA, merging gaming, social feeds, AI features, and a built-in fintech digital wallet; realistic themed English copy.

## TOKENS
- light: secondary theme; `--bg-primary: #F2F6FA` (never pure white); `--bg-secondary: #fefefe`; `--text-primary: #0B0E14`; `--text-secondary: #45505E`; darkened brand text accents (e.g., `#0077A8` instead of `#00A1DE` on light).
- dark: default theme; `--primary: #00A1DE` (Digital Blue); `--secondary: #BF00FF` (Electric Purple); `--accent-green: #00FF00`; `--accent-orange: #FFA500`; `--accent-cyan: #00FFFF`; `--surface-dark: #333333`; `--bg-primary: #000000`; `--bg-secondary: #14141C`; `--text-primary: #FFFFFF`; `--text-secondary: #A9B4C0`; `--text-success: #2BD96B`; `--text-error: #FF4D5E`; `--border-default: rgba(255,255,255,0.14)`; `--border-error`; `--border-success`.
- shape: `--radius-sm`; `--radius-md`; `--radius-lg`; `--shadow-sm`; `--shadow-md`; `--glow-primary: 0 0 8px rgba(0,161,222,0.5)`; `--glow-secondary: 0 0 12px rgba(191,0,255,0.4)`; inset neon panels `box-shadow: inset 0 0 20px rgba(0,0,0,0.7)`; `--spacing-gap`; `--z-dropdown` (mobile nav); `--z-modal`; `--z-toast`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 250ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `particle-flow 15s linear infinite`; `prefers-reduced-motion` disables particles, parallax/tilt, and count-up delays (show final values instantly), minimizing transitions.

## TYPOGRAPHY & ICONS
- fonts: Poppins (Google Fonts `<link>`, weights 400, 500, 600, 700, 800) bound to `--font-base`.
- scale: bold modern display headings weight 700-800; neon `text-shadow: 0 0 8px rgba(0,161,222,0.5)` on hero H1/display headings only (never body text, never below AA contrast); sensible line-height scale.
- icons: Google Material Symbols (Rounded) via Google Fonts stylesheet, rendered as ligature text with dedicated icon class (`font-variation-settings`, size, color); no inline SVGs, emoji icons, local icon fonts, or icon CDN packages.

## COMPONENT OVERRIDES
- btn: `.btn--primary` gradient `linear-gradient(135deg, #00A1DE, #BF00FF)` with white text and `--glow-primary`; `.btn--secondary` ghost/outline; `.btn-danger` distinct in both themes; hover brightness/glow shift; active `scale(0.97)`; BEM state classes `.is-loading`, `.is-success`, `.is-error`.
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-md`, glass surface (`backdrop-filter: blur(10px) saturate(1.5)` with `@supports` fallback); hover `translateY(-2px)` + neon glow shift; `.card--featured` uses `#00A1DE -> #BF00FF` gradient border.
- other: no modal required unless an action needs one (buttons give inline feedback); `.input-group` email capture; reaction-pulse demo widgets; optional 3D tilt card (`perspective: 1000px`, `transform-style: preserve-3d`).

## SECTIONS
- header: sticky glass bar (`backdrop-filter: blur(10px) saturate(1.5)` over translucent dark surface with `@supports` solid fallback); `scroll-padding-top`; skip link, logo, anchor links, theme toggle (`aria-pressed`, dynamic `aria-label` "Switch to light theme" / "Switch to dark theme"), primary CTA; mobile menu at `--z-dropdown`.
- hero: full-viewport layered `linear-gradient(135deg, #000000, #00A1DE)` with Electric Purple radial accents; `aria-hidden="true"` `pointer-events: none` particle overlay (`particle-flow 15s linear infinite` blurred glow dots or lightweight canvas); H1 neon text-shadow + subhead + dual CTAs; stats bar (e.g., 2.4M players, 38M matches, $12M paid out) with `IntersectionObserver` count-up; gamification LVL badge chips + XP progress bar (fills on scroll); optional 3D tilt card.
- features: 3 `.card`s: AI Crowd Feed (AI), Instant Wallet (fintech payouts), Guilds & Squads (community), 1 Material Symbol each.
- how_it_works: 3 gamified "Level 01 / 02 / 03" steps (Create your profile -> Link wallet & games -> Play, stream, earn XP) with connecting progress line, numbered badges, icons.
- testimonials: 3 cards with pure-CSS initial-letter avatar circles (no external images), Material Symbol star ratings, quote, name, role.
- pricing: 3 tiers: Rookie (Free), Pro ($9.99/mo, `.card--featured` gradient `#00A1DE -> #BF00FF` border + "Most Popular" badge), Legend ($19.99/mo); check-icon feature lists; tier CTAs trigger loading -> success button flow (no real checkout).
- faq: 6-8 themed Q&As (wallet security, AI feed, cross-platform, payouts, community rules, cancellation) via `<details>` / `<summary>` with rotating Material Symbol chevron and animated open/close height.
- cta: high-impact `135deg` black -> digital blue gradient panel with purple accents, bold headline, `.input-group` email form, secondary link.
- footer: 4-column secondary links (Product, Company, Community, Support), Material Symbol social icon row, legal line, copyright.

## DO / DONT
- do: keep dark-first default (`nexora-theme`), pure custom CSS `@layer` organization, BEM + `.is-loading`/`.is-success`/`.is-error` classes, token-derived glows, and `@supports` fallbacks for `backdrop-filter`.
- dont: use Tailwind/frameworks, inline SVGs/emoji icons, pure `#FFFFFF` light background, or `#00FF00`/`#00FFFF`/`#FFA500` as text/icon color on light surfaces (decorative-only on dark).
