# THEME: Aurora
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Fantasy & Sci-Fi 2020s digital-art aesthetic; dreamy, luminous, gradient-driven, cosmic aurora borealis drifting over deep night skies; dark mode is the PRIMARY experience, light mode is a softer luminous variant
- brand: "Aurora", an AI-powered "dream canvas" turning ideas into living, luminous art; dreamy, cosmic, wonder-filled English copy; zero lorem ipsum

## TOKENS
- light: `--bg-primary: #F4F0FF` (soft lavender wash, never pure white; `#fefefe` only if near-white needed); `--text-primary: #1A0533` (Deep Blue); `--focus-ring` Aurora Purple; deep headline gradient `#7B2FBE -> #FF6B9D -> #1A0533`; core tokens `--primary` (`#7B2FBE`), `--secondary`, `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`, `--accent-glow`, `--glass-bg`, `--gradient-aurora` (`linear-gradient(135deg, #1A0533, #7B2FBE, #FF6B9D, #00D4AA)`), `--glow-primary` (`0 0 60px rgba(123,47,190,0.3)`), `--glow-pink`, `--glow-emerald` (palette also includes `#FF6B9D`, `#00D4AA`, `#C4A1FF`, `#67E8F9`, `#FFB3C6`, `#0A0A1A`)
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` (`localStorage` persistence, initialized first in `script.js`): `--bg-primary: #0A0A1A` (Midnight); `--bg-secondary: #1A0533`; `--text-primary: #F2EDFF`; `--text-secondary: #C4A1FF` (Soft Lavender); `--text-success: #00D4AA` (Emerald Glow); `--text-error: #FF5252` (true red, distinct from Cosmic Pink); `--focus-ring` Sky Cyan (`#67E8F9`); luminous headline gradient `#C4A1FF -> #FF6B9D -> #67E8F9`
- shape: `--radius-sm: 8px`, `--radius-md: 12px`, `--radius-lg: 16px` (default surface radius), `--shadow-sm`, `--shadow-md`; glass surfaces `backdrop-filter: blur(20px)` (+ `-webkit-`, 15-25px); grain overlay `filter: url(#grain)` via 1 hidden `<svg aria-hidden="true">` (`<filter id="grain">` feTurbulence) or inline CSS data-URI noise `background-image` fallback; `--z-bg: 0`, `--z-grain: 50`, `--z-dropdown: 100` (nav), `--z-modal: 1000`, `--z-toast: 1100`; decorative layers `pointer-events: none` & background clipped
- motion: `--transition-fast: 200ms` (interactions), `--transition-normal: 600ms` (aurora color/theme drift), `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; explicit transition properties only (no `transition: all`); drifting aurora radial curtains (20-35s alternate transform keyframes); reduced-motion disables band drift, bounce cues, shimmer, and smooth scroll

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Space Grotesk` (`--font-display`) and `Inter` (`--font-base`); clean hand-authored modern CSS in `style.css` (base -> layout -> components -> utilities), NO framework CDN scripts; BEM naming
- scale: fluid `clamp()` headings; 1 `h1` (Hero), 1 `h2` per section, `h3` in cards/steps; every content section opens with eyebrow label + gradient-text `h2` + supporting paragraph
- icons: Google Material Symbols Rounded (`font-variation-settings` e.g. `FILL 1` for filled stars): `auto_awesome`, `keyboard_arrow_down`, `brush`, `hub`, `star`, `check_circle`, `expand_more`, `dark_mode`, `light_mode`, `close`, `menu`

## COMPONENT OVERRIDES
- btn: `--radius-md` (12px); `.btn--primary` deep purple-only gradient (`#6B22A6 -> #8B3FC7`) with white text (never white text on pink/emerald stops); `.btn--secondary` glass (`--glass-bg`, blur, 1px `--border-default`); `.btn--danger` distinct red in both modes; hover `--glow-primary` + brightness shift; `.btn--loading`, `.btn--success`, `.btn--error`
- card: glass (`--glass-bg` + `backdrop-filter: blur(20px)`), 1px `--border-default`, `border-radius: var(--radius-lg)`, `--shadow-sm`; hover `translateY(-2px)` + intensified glow; focus-within border shifts to `--focus-ring`; `.card--skeleton`, `.card--empty`
- other: `.input-group` (valid: Emerald Glow border + check; invalid: `--border-error` + error icon + red text; visually hidden `<label for>` allowed for email captures); `.modal` ("Start your journey" signup from featured pricing tier: centered flex, dark blurred backdrop, 44x44px `close` button, opening/open/loading/success auto-close/error/closing CSS transitions); `.faq` native `<details>/<summary>` with rotating `expand_more`

## SECTIONS
- header: sticky glass bar (`backdrop-filter: blur(20px)`), `scroll-padding-top`, `auto_awesome` + "Aurora" wordmark (`--font-display`), links (Features, How It Works, Testimonials, Pricing, FAQ), sun/moon theme toggle, primary CTA, mobile hamburger menu
- hero: `min-height: 100vh` (`100svh` fallback) over drifting aurora field + grain; glass badge chip (sparkle + label), gradient `h1`, subheadline, `.btn--primary` "Start creating" + `.btn--secondary` "See how it works", 3 small glass stat chips ("120k dreamers", "4.9 rating", "Free to start"), optional bouncing `keyboard_arrow_down` cue
- features: eyebrow + gradient `h2` + subcopy; 3 glass cards (row -> col): gradient glowing icon tile (`brush`, `auto_awesome`, `hub`), `h3`, 2-3 sentence copy
- how_it_works: 3 steps (row -> col) connected by desktop-only horizontal gradient line; oversized gradient number (`01`/`02`/`03`), Material Symbol, `h3`, description ("describe -> generate -> share")
- testimonials: 3 glass cards: 5 filled Cosmic Pink `star` icons, quote, divider, author row (circular gradient initials avatar, name, role)
- pricing: 3 tiers (row -> col): Stardust (free), Nebula (featured: "Most popular" badge, gradient border via padding technique, stronger glow, slight scale-up, CTA opens `.modal`), Supernova (premium); Emerald Glow `check_circle` lists; non-featured CTAs anchor to Final CTA
- faq: 5 questions in `<details>/<summary>` (`expand_more` rotates 180deg)
- cta: full-width 4-stop aurora gradient panel + dark overlay (`rgba(10,10,26,0.55)`) + grain + glow; headline, subheadline, inline email `.input-group` (visually hidden label) + `.btn--primary` -> loading -> Emerald Glow check + `aria-live` success or inline error
- footer: deep-toned panel, logo + 1-line tagline, 3-4 link columns (Product, Company, Resources, Legal; `href="#"`), social/community row using Material Symbols or text labels, JS-injected copyright year

## DO / DONT
- do: treat dark mode (`#0A0A1A`) as primary while defining complete light mode (`#F4F0FF`); run theme init first in JS; allow exactly 1 hidden `<svg>` strictly for `<filter id="grain">` (or CSS data-URI noise fallback)
- dont: place body text on pink/emerald stops without a dark scrim, place white text on pink/emerald buttons, use `transition: all`, add CSS framework CDNs, or use inline SVG icons/brand logos
