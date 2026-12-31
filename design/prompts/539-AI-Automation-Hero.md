# THEME: AI Automation Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark-first AI automation SaaS; deep purple-black canvas, luminous organic/neural loop video depth, frosted glass pills
- brand: Realistic English copy for an AI automation product; zero lorem ipsum

## TOKENS
- light: `.light` / `prefers-color-scheme: light` override with dark-on-light contrast; use `#fefefe` instead of pure `#ffffff` for near-white backgrounds
- dark: Default theme; `--bg-primary: #070612`; `--text-primary: #ffffff`; `--text-secondary: rgba(255,255,255,0.8)`; `--text-muted: #9CA3AF`; `--border-default: rgba(255,255,255,0.2)`; `--glass-badge: rgba(255,255,255,0.1)`; `--glass-button: rgba(255,255,255,0.2)`; define `--primary`, `--secondary`, `--bg-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (`rounded-full` on badges/CTAs); `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS keyframes for split-text word stagger (`translateY(40px), opacity: 0` -> `translateY(0), opacity: 1`, `0.08s` per word) and blur-in (`0.4s` delay on subtitle); respect `prefers-reduced-motion` (skip/reduce transforms)

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Google Fonts modern sans (Inter or Poppins); Google Fonts serif italic (e.g., Playfair Display italic) for single accent word in hero headline
- scale: Hero headline `text-4xl` -> `text-6xl` responsive
- icons: Google Material Symbols only; Sparkles in hero badge, ArrowRight on primary CTA, check icons in pricing, Material icons in feature cards & footer social links

## COMPONENT OVERRIDES
- btn: Primary solid white (`bg-white`, `rounded-full`, dark text) + ArrowRight; secondary glass (`rgba(255,255,255,0.2)`, `backdrop-blur`, `rounded-full`)
- card: Subtle border/elevation, hover `translateY(-2px)` + shadow shift, `:focus-within` border highlight
- other: Glass badge pill (`rgba(255,255,255,0.1)`, border `rgba(255,255,255,0.2)`, blur-in)

## SECTIONS
- header: Theme toggle (`aria-pressed`, `aria-label`) in hero/top bar; smooth-scroll section anchors with focus handling
- hero: `#070612` bg, left-aligned content; abstract AI loop video (~12s, 16:9, luminous organic/neural/data waves via public HLS/MP4 CDN URL + `poster` fallback); desktop video shifted `margin-left: 200px` and `scale(1.2)` (`transform-origin: left`), mobile `margin-left: 0` and `scale(1)`; ~160px (`h-40`) bottom fade overlay (`transparent` -> `#070612`); Sparkles glass badge; split-text headline with serif italic accent word; blur-in subtitle (`0.4s` delay); dual CTAs; theme toggle
- features: 3 interactive `.card`s (Material icon, title, description)
- how_it_works: 3 numbered steps (`01`/`02`/`03`) in flex row (column on mobile), connected by borders/dividers
- testimonials: >=2 cards with initials-in-circle avatar placeholder (no external images), quote, name, role
- pricing: 3 tiers: Starter, Pro (featured: distinct border, "Most Popular" badge, white solid CTA), Enterprise (glass CTA); price, check-icon feature list, CTA
- faq: 4-5 Q&As in `<details>`/`<summary>` or ARIA custom disclosure (`aria-expanded`)
- cta: Full-width band with headline, subtext, primary CTA (optional newsletter input with `aria-live` feedback)
- footer: Brand, secondary nav (Features, Pricing, FAQ, Testimonials), Material icon social links, copyright

## DO / DONT
- do: Implement animations in CSS/vanilla JS; degrade gracefully if hero video fails; support Tailwind or clean custom CSS mapped to tokens
- dont: Use React/Framer Motion; allow horizontal overflow from shifted hero video on mobile; use pure `#ffffff` as light-mode background; emit raw inline SVGs or local icon files
