# THEME: Framelix 3D Studios
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 creative studio (Dark Tech & Cyber executed as cinematic 3D motion-design studio); pure black canvas, lavender accent, infinite marquee banner, two distinct video sections, Framer-Motion-style CSS entrances; Tailwind CSS + `@layer components`/`@apply` in `style.css` resolving to CSS variables only; `localStorage` key `framelix-theme` with `prefers-color-scheme` fallback.
- brand: Framelix 3D Studios; English-only copy (e.g., "Buy Now", "Explore", "Cinematic 3D, delivered frame by frame"); zero non-English text in UI, comments, class names, or filenames.

## TOKENS
- light: `--bg-primary: #EAEAEA` (never `#FFFFFF`); `--bg-secondary: #FEFEFE`; `--text-primary: #000000`; `--text-secondary: #6B7280`; `--primary: #A6A4FF` (lavender accent); `--secondary: #000000`; `--border-default: rgba(0,0,0,0.12)`; `--text-success: #16A34A`; `--text-error: #DC2626`; primary button `#000000` fill + `#FFFFFF` text; Shipping section `#0A0A0A` bg + `#FFFFFF` text; logo mark `filter: brightness(0)`.
- dark: `--bg-primary: #000000`; `--bg-secondary: #0E0E12`; `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.6)`; `--primary: #A6A4FF`; `--secondary: #EAEAEA`; `--border-default: rgba(255,255,255,0.14)`; `--text-success: #4ADE80`; `--text-error: #F87171`; primary button `#A6A4FF` fill + `#000000` text; Shipping section `#EAEAEA` bg + `#000000` text; logo mark `filter: brightness(0) invert(1)`.
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 40px` (Shipping bottom corners `0 0 40px 40px`); `--shadow-sm`; `--shadow-md`; `--spacing-gap: 60px` (marquee item gap); `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 400ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; fade+slide entrances (`opacity 0->1`, `translateY(24px)->0`, `0.8s`, `--ease-standard`, staggered ~120ms via `IntersectionObserver`, vanilla CSS/JS without React); marquee `translateX(0) -> translateX(-50%)` `20s linear infinite` (pauses on hover); `prefers-reduced-motion` disables marquee, entrance slides, and hero video autoplay.

## TYPOGRAPHY & ICONS
- fonts: Inter (Google Fonts `<link>`, weights 400, 500, 600, 700, 800) bound to `--font-base: 'Inter', sans-serif`.
- scale: heavy headings with tight tracking, fluid `clamp()` sizing, body 400/500, button 600; marquee uppercase Inter 700.
- icons: Google Material Symbols (variable font); ticket mark uses `confirmation_number` (`light_mode`/`dark_mode`, `menu`, `close`, `star`, `arrow_upward`, `check_circle`, `error`); exception permits 1 bespoke inline SVG for the ticket logo mark only if custom glyph is essential.

## COMPONENT OVERRIDES
- btn: `.btn--primary` (light `#000000`/`#FFFFFF`, dark `#A6A4FF`/`#000000`, e.g., "Buy Now"), `.btn--ghost` (e.g., "Explore" over hero video), `.btn--danger` (`--text-error`/`--border-error`, e.g., "Clear form"); lavender focus `box-shadow` ring via `--primary`; `aria-busy="true"` loading state.
- card: `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; focus-within lavender border; middle Pricing tier `.card--featured` with lavender border, "Most Popular" badge, and desktop scale-up.
- other: `.marquee` band `#A6A4FF` bg + `#000000` text in BOTH themes; `.modal` "Buy Now" order dialog with blurred dark backdrop; Shipping showcase square 800x800 (`min(800px, 100%)`, `aspect-ratio: 1 / 1`) video with `controls`.

## SECTIONS
- header: sticky 3-column `.nav` over hero with backdrop-blur; left stacked links (Work / Studio / Services), centered ticket logo, right stacked links (Pricing / FAQ / Contact), theme toggle (`aria-label="Toggle dark mode"`), CTA; mobile collapses to `menu` Material Symbol + slide-down panel.
- hero: full-width (`min-height: 85vh`) royalty-free placeholder MP4 showreel (`object-fit: cover`, `autoplay muted loop playsinline`, `poster` image, gradient scrim in both themes, keyboard pause control) + staggered fade+slide absolute overlays (eyebrow "3D Motion Studio", H1, subline, "Explore" ghost + "Buy Now" primary).
- extra: Marquee banner below Hero: `#A6A4FF` bg, `#000000` uppercase Inter 700 items separated by ticket icons, `gap: 60px`, duplicated track (`aria-hidden="true"` on clone), `overflow: hidden` wrapper, `20s linear infinite`, pause on hover.
- features: 3 `.card`s (e.g., Cinematic Renders, Motion Systems, VFX & Compositing) with Material Symbols and scroll fade+slide entrance.
- how_it_works: 3 numbered `.step` items in flex row (stack mobile) with connecting line and arrow symbols.
- extra (shipping): Shipping showcase after How It Works: contrast-break band (dark `#EAEAEA`/`#000000`, light `#0A0A0A`/`#FFFFFF`), bottom corners `40px`, centered 800x800 rounded square 3D demo MP4 (`controls`, commented placeholder URL + poster), headline, supporting copy, "Buy Now" button.
- testimonials: 3 quote cards with avatar initials, name, role, five `star` Material Symbols.
- pricing: 3 tiers (e.g., Starter / Studio / Enterprise), featured middle tier, feature lists, "Buy Now" buttons opening order `.modal`.
- faq: 5-6 real Q&As (process, revisions, deliverable formats, licensing, pricing) in accessible `.faq-item` accordion.
- cta: high-impact panel with headline, email `.input-group`, submit button (loading -> success) + confirmation toast (`--z-toast`).
- footer: stacked columns (Studio, Resources, Legal), text-based social links, copyright, back-to-top control (`arrow_upward`).

## DO / DONT
- do: preserve `#A6A4FF`/`#000000` marquee brand constant, inverted Shipping contrast break with 40px bottom corners, commented placeholder MP4 URLs with posters and hero pause toggle, and strict English/ASCII BEM names.
- dont: use `#FFFFFF` as light page background, import React/Framer Motion, hardcode hex colors inside component CSS or Tailwind arbitrary utilities, or include non-English text.
