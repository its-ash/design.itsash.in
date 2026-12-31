# THEME: Claymation 3D Illustration
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Art & Illustration; whimsical, approachable, warm; Digital Craft era; soft matte clay & stop-motion plasticine; CSS-only raw custom CSS (BEM strictly, no framework required; if Tailwind used, clay styles via `@layer`/`@apply`)
- brand: invent one coherent fictional playful claymation 3D illustration brand (sculpting soft stop-motion characters); real English copy; zero inline SVGs or image files

## TOKENS
- light: "Day Clay" (default); `--primary: #FF8A5B`; `--primary-hover: #F2744A`; `--secondary: #FFE082`; `--accent-green: #AED581` (decorative fills only); `--bg-primary: #AEE2F6`; `--bg-secondary: #FEFEFE` (`#FFFFFF` Cloud White allowed inside decorative clouds/blobs only); `--bg-surface-alt: #FFF3D6`; `--text-primary: #4A3B32`; `--text-secondary: #6B5A4E`; `--text-success: #4E7A2E`; `--text-error: #B03A2E`; `--border-default: rgba(74,59,50,0.18)`; `--border-success: #4E7A2E`; `--border-error: #B03A2E`; `--focus-ring: #4A3B32`
- dark: "Night Clay" (mandatory override of light-only source; `.dark` + `prefers-color-scheme: dark`, `localStorage` key `clay-theme`, <=5-line pre-paint `<head>` snippet permitted); `--primary: #FF8A5B`; `--primary-hover: #FFA17E`; `--secondary: #FFD98F`; `--accent-green: #AED581`; `--bg-primary: #2B2420`; `--bg-secondary: #3A312B`; `--bg-surface-alt: #332B26`; `--text-primary: #F6EEE3`; `--text-secondary: #CBBBA9`; `--text-success: #9CCB74`; `--text-error: #FF8A80`; `--border-default: rgba(246,238,227,0.18)`; `--border-success: #9CCB74`; `--border-error: #FF8A80`; `--focus-ring: #F6EEE3`
- shape: `--radius-sm: 12px`; `--radius-md: 18px`; `--radius-lg: 25px`; `--radius-pill: 999px`; blob radii e.g. `58% 42% 55% 45% / 48% 60% 40% 52%`; `--spacing-gap: 1.5rem`; `--shadow-sm: 0 2px 6px rgba(74,59,50,0.12)` (dark `0 2px 6px rgba(0,0,0,0.35)`); `--shadow-md: 0 10px 24px rgba(74,59,50,0.18)` (dark `0 10px 24px rgba(0,0,0,0.45)`); `--shadow-clay: 5px 5px 10px rgba(0,0,0,0.2)` (dark `5px 5px 12px rgba(0,0,0,0.45)`); `--z-header: 90`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; warm-brown tinted shadows + inset pressed-plasticine shadows + layered low-opacity `radial-gradient` clay grain speckles
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; `--ease-squish: cubic-bezier(0.34,1.56,0.64,1)`; idle stop-motion wobble (`+-2deg`, 6-8s loop) on hero decorations; squash-on-press `scale(0.97)` via `--ease-squish`; disable non-essential motion under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Fredoka One', cursive` (headings, buttons, logo, step numbers); `--font-base: 'Quicksand', sans-serif` (body)
- scale: fluid `clamp()` sizing; breakpoints ~640px, ~768px, ~1024px
- icons: Google Material Symbols Rounded; glyphs: `light_mode`, `dark_mode`, `palette`, `menu`, `gesture`, `auto_awesome`, `favorite`, `face`, `star`, `check_circle`, `expand_more`, `progress_activity`, `error`, `mail`, `public`, `alternate_email`, `rss_feed`

## COMPONENT OVERRIDES
- btn: Fredoka One, `--radius-pill`, `--shadow-clay`, subtle inset top highlight; `.btn--primary` (`--primary` + `--text-primary`), `.btn--secondary` (`--bg-secondary` + clay border), `.btn--ghost`, `.btn--danger` (distinct red both modes); hover `translateY(-1px)` + larger shadow + slight brightness; active `scale(0.97)` + reduced shadow via `--ease-squish`; focus 3px `--focus-ring` outline + offset; loading `progress_activity` spinner
- card: `--bg-secondary`, `--border-default`, `--shadow-clay`, `--radius-lg`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` `--primary` border; `.card--skeleton` shimmer; empty state pattern applied to newsletter post-submit view
- other: `.toast` clay pill at `--z-toast`; FAQ `<button>` with `expand_more` 180deg rotation + height transition; footer newsletter `.input-group` simulates ~1.2s async submit -> success toast + valid/error feedback

## SECTIONS
- header: sticky clay slab (`--z-header`); `palette` in clay blob + Fredoka One wordmark; links (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle (`light_mode`/`dark_mode`); primary CTA; mobile `menu` panel (`--z-dropdown`)
- hero: eyebrow badge, Fredoka One H1, warm subhead, "Start Sculpting" primary + "See How It Works" anchor CTA; right pure-CSS clay mascot (blob body, 2 eyes, smile, blush) with idle wobble + floating CSS clouds + `--accent-green` grass strip base
- features: 3 cards (3->1); clay-blob icon badge (`gesture`, `auto_awesome`, `favorite`), Fredoka One title, 2-line body
- how_it_works: 3 steps; numbered clay balls (`1`/`2`/`3` in Fredoka One), titles + copy (e.g. Shape It, Squish & Style, Bring It to Life), connected by dashed CSS "clay rope" on desktop, vertical on mobile
- testimonials: 3 speech-bubble cards with CSS `::before`/`::after` tails; clay-blob avatars (initials or `face`), name + role, 5 filled `star` glyphs (`aria-label="Rated 5 out of 5 stars"`), 3->1 grid
- pricing: 3 tiers (e.g. Lump Free, Sculptor Most Popular, Studio Pro); middle tier elevated (`--primary` bg, `--text-primary` >=4.5:1, rotated "Most Popular" clay badge, slight desktop scale-up); `check_circle` feature lists; secondary / primary / secondary CTAs
- faq: 5-6 items (3D experience, exports, free plan, collaboration, refunds, tablet support)
- cta: full-width clay panel (`--secondary` or `--primary` paired cleanly), playful headline, 1 large primary button
- footer: darker clay slab; blurb; newsletter signup form; secondary columns (Product, Company, Resources); generic Material Symbol social links with `aria-label`s; copyright

## DO / DONT
- do: preserve default `#AEE2F6` / `#4A3B32` / `'Fredoka One'` / `25px` / `5px 5px 10px rgba(0,0,0,0.2)` style; tint shadows warm brown; build mascot/clouds/grass/grain strictly in CSS
- dont: no inline SVGs, no image files, no emoji icons, no brand-logo icons; no glossy/specular highlights or sharp shadows; no `#FFFFFF` on surfaces/pages (clouds/blobs only); no `#AED581` for text or borders
