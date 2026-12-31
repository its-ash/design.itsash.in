# THEME: Vaporwave Aesthetic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dreamy, nostalgic, surreal, digital, ethereal 1990s internet aesthetic; sunset backdrops, retro perspective grid floor, VHS scanlines, glitch typography, pure-CSS Greek-sculpture and palm silhouettes
- brand: Author original English copy with vaporwave personality (e.g. brand "SUNSET.EXE", pricing tiers Cassette / VHS / LaserDisc); no lorem ipsum

## TOKENS
- light: pastel pale pink/lavender `#F6EFFF`-family bg (never pure `#FFFFFF`; `#fefefe` max if near-white needed), deep indigo `#2A1E4F`-family body text; neon accents only as decorative fills under dark text or darkened text-safe variants, never light-mode body text
- dark: canonical primary design; `--primary:#FF71CE` (Hot Pink); `--secondary:#01CDFE` (Cyan); `--neon-purple:#B967FF`; `--magenta:#E63E85`; `--gold:#E8AF3F`; `--mint:#05FFA1`; `--deep-blue:#1C1C5E`; `--bg-primary:#0B0B24`-`#12122E` deepened indigo; `--bg-secondary:#1C1C5E`-family elevated panels; `--text-primary:#F2EEFF`; `--text-secondary` muted lavender >= 4.5:1; `--text-success:#05FFA1`; `--text-error:#FF4D6D` (red/magenta distinct from `--primary`); `--border-default` translucent neon; `--border-error`, `--border-success`; `--gradient-sunset:linear-gradient(180deg, #FF71CE, #01CDFE, #B967FF)`; `--glow-pink`, `--glow-cyan`, `--glow-purple`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast` (VHS scanline overlay strictly below `--z-modal` and `--z-toast`)
- motion: `--transition-fast` (~150ms), `--transition-normal` (~300ms), `--ease-standard`; `prefers-reduced-motion` disables glitch, floating, scanline flicker, grid scroll, and hue-rotate animations

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Monoton'` (logo/hero accent); `--font-heading:'Audiowide'` (section headings, buttons); `--font-retro:'VT323'` (eyebrows, step numerals, badges); `--font-base:'Chakra Petch'` (body copy)
- scale: strict `h1->h2->h3`, fluid sizing
- icons: Google Material Symbols (Rounded) only (`graphic_eq`, `blur_on`, `live_tv`, `auto_awesome`, `grid_4x4`, `star`, `check`, `close`, `menu`, `expand_more`, `dark_mode`, `light_mode`); no inline SVGs, local icons, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn` uppercase with retro letter-spacing, `--radius-md`; `.btn--primary` (`--gradient-sunset` fill + neon glow), `.btn--ghost` (transparent, neon border), `.btn--danger` (distinct in both themes); focus-visible neon `outline` + `box-shadow` glow
- card: `--bg-secondary`, translucent neon `--border-default`, `--shadow-sm` + subtle glow, `--radius-lg`; hover `translateY(-2px)` + intensified glow
- other: glitch via `::before`/`::after` + `attr(data-text)` + `clip-path` slices and pink/cyan offsets (periodic or hover-triggered only); VHS scanlines via fixed `body::after` or `aria-hidden` div (`repeating-linear-gradient`, opacity <= 0.08, `pointer-events:none`, below modal/toast); perspective grid via `linear-gradient` crosshatch + `transform:perspective(...) rotateX(...)` inside `overflow:hidden` wrapper; pure CSS art palms (`clip-path`), Greek-sculpture/geometric shapes, orbs (`aria-hidden`, `pointer-events:none`; `hue-rotate()` only on decorative layers, never text); theme toggle defaults to dark if OS reports no preference (`localStorage` -> `prefers-color-scheme` -> dark) with dynamic `aria-label` ("Switch to light mode"/"Switch to dark mode") + `aria-pressed`; Tailwind CSS CDN + `@layer components` `@apply` in `style.css`, BEM naming

## SECTIONS
- header: sticky; Monoton logo with hover glitch, nav anchors (Features, How It Works, Pricing, FAQ), theme toggle, primary CTA, mobile hamburger -> slide-in/centered drawer at `--z-modal`
- hero: full-viewport `--gradient-sunset` + radial sun disc + perspective grid floor + floating CSS palms/shapes; `VT323` eyebrow ("EST. 199X • NOW BROADCASTING"), glitch `h1` (`data-text`), subcopy, primary + ghost CTAs, scroll cue
- features: 3 cards with neon-gradient Material Symbol tile, title, description
- how_it_works: 3 steps with oversized `VT323` numerals, CSS connecting neon line, icon + title + text
- testimonials: 3 quote cards with CSS gradient circle initials avatars, gold filled `star` icons, name + role
- pricing: 3 tiers, middle featured with `--gold` (`#E8AF3F`) border, "MOST POPULAR" retro badge, elevated glow/scale, `--mint` `check` feature lists, per-tier CTA, billing microcopy
- faq: 5-6 Q&As, single-open accordion in `script.js`, CSS height/`grid-template-rows` transition, rotating `expand_more`
- cta: `--gradient-sunset` panel, headline, email capture form (blur/submit validation, `aria-describedby`, loading -> `aria-live` success), privacy microcopy
- footer: brand + tagline, secondary link columns (Product, Company, Legal; real in-page anchors where targets exist, no invented external URLs), Material Symbol social buttons with `aria-label`, retro copyright line

## DO / DONT
- do: default to dark mode when OS preference is unset; restrict neon glow to display headings/decoration and `hue-rotate()` to decorative layers; wrap perspective grid and floating elements in `overflow:hidden`
- dont: run continuous high-frequency glitch loops; use external images, inline SVGs, emoji icons, inline JS/CSS, or pure `#FFFFFF` in light mode; invent external URLs in footer links
