# THEME: Minimalist React Hero with Motion
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: minimalist, editorial, motion-driven SaaS landing page with inverted ambient video hero
- brand: polished English SaaS/management copy; no lorem ipsum

## TOKENS
- light: `--primary: #ffffff`; `--text-primary: #373a46`; `--bg-primary: #fcfcfc`; `--border-default: rgba(0,0,0,0.08)`; semantic `--bg-secondary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`; CTA gradient `#1a1a1a -> #2d2d2d` paired with `#ffffff` text; light `#fcfcfc` surfaces pair with `#373a46`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class; hero gradient overlay and `#fcfcfc` surfaces switch to dark equivalents with light text; CTA gradient inverts to light-on-dark preserving contrast
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; email pill `rounded-[40px]`; `--shadow-sm`, `--shadow-md`; soft shadow `0px 10px 40px 5px rgba(194,194,194,0.25)`; CTA inner shadow `inset -4px -6px 25px 0px rgba(201,201,201,0.08), inset 4px 4px 10px 0px rgba(29,29,29,0.24)`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; Motion library (`motion` / `motion/react` or vanilla Motion API) staggered fade-and-slide-up (`heading -> description -> email input -> social proof`); honor `useReducedMotion` / `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Geist` (headings, body, UI) + `Instrument Serif` italic (accent word only)
- scale: hero heading `Geist` weight 500, `letter-spacing: -0.04em`, `80px` desktop -> `~40px` mobile; accent word `"management"` in `Instrument Serif` italic `100px` desktop -> `~52px` mobile via `clamp()` or breakpoints; description `Geist` `18px`, 80% opacity `#373a46`, `max-w-[554px]`
- icons: Google Material Symbols only (`star`, `star_half` for social-proof badge; sun/moon for theme toggle); no inline SVGs, local files, or SVG icon libraries

## COMPONENT OVERRIDES
- btn: CTA dark gradient `#1a1a1a -> #2d2d2d`, `#ffffff` text, dual inset shadow; active `scale(0.97)`; `.btn-danger` distinct in both themes
- card: `--bg-secondary` surface, `--border-default`, `--shadow-sm`, `--radius-lg`, hover `translateY(-2px)` + shadow shift
- other: Tailwind CSS v4 (`@theme`/`@layer`); React via CDN/JSX or vanilla JS with Motion API; email capture pill (`rounded-[40px]`, `bg-[#fcfcfc]`, `--border-default`, `0px 10px 40px 5px rgba(194,194,194,0.25)`, row -> column on mobile); modal for FAQ details or newsletter confirmation

## SECTIONS
- header: nav bar with theme toggle (sun/moon Material Symbol)
- hero: `min-h-screen`, centered, `pt-[290px]` (reduced on mobile), `max-w-[1200px]`, `gap-8` (`32px`); full-bleed absolute video `https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260302_085640_276ea93b-d7da-4418-a09b-2aa5b490e838.mp4` (`object-cover`, `transform: scaleY(-1)`, `aria-hidden`, muted, autoplay, loop, playsinline); overlay `inset-0` `bg-gradient-to-b from-[26.416%] from-[rgba(255,255,255,0)] to-[66.943%] to-white` (dark-mode tokenized); heading + `"management"` accent + description + email input block + `"1,020+ Reviews"` Material star badge; staggered Motion entrance
- features: 3 cards (Material Symbol, title, description)
- how_it_works: 3 numbered editorial steps, Material Symbol per step, staggered Motion entrance
- testimonials: quote cards with author name/role and Material star ratings
- pricing: 3 tiers (name, price, check-icon feature list, CTA); middle tier elevated as `"recommended"` via text label (not color alone)
- faq: `<details>`/`<summary>` or button accordion (`aria-expanded`), animated open/close
- cta: full-width dark band, gradient button, repeating hero animation language
- footer: brand, secondary link columns, Material Symbol social icons, copyright, theme toggle

## DO / DONT
- do: use Tailwind CSS v4 + Motion library; tokenize dark hero gradient overlay and `#fcfcfc` surfaces; enforce `#373a46` on light surfaces and white on dark CTA gradients
- dont: use inline SVGs, local icon files, or SVG icon libraries (even for rating stars); mix BEM and Tailwind conventions; omit `scaleY(-1)` on hero video
