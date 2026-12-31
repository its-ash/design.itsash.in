# THEME: Kawaii Pastel Pop
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful, whimsical, cute Harajuku Pop; rainbow gradients, fluffy CSS clouds, twinkling sparkles, cute CSS mascot, soft airbrushed radial gradients, glossy highlights; sweet encouraging kawaii English copy
- brand: Fictional cute product (suggested: "PuffyPal", cute habit-tracker & digital sticker-book app); CSS cloud logo mark + `--font-display` wordmark

## TOKENS
- light: "Daydream" (DEFAULT); `--bg-primary:#FFD1DC`; `--bg-secondary:#FFF9C4`; `--bg-surface:#fefefe` (never `#ffffff`); `--text-primary:#222222`; `--text-secondary:#6B5573`; `--primary:#9D84B6`; `--primary-strong:#7B5F96` (filled buttons, white text); `--secondary:#FFB7C9`; `--accent-blue:#B3E5FC`; `--accent-mint:#B9F6CA`; `--accent-cream:#FFF9C4`; `--text-success:#2E7D4F`; `--text-error:#C13A56`; `--border-default:#F2B8CE`; `--border-success:#2E7D4F`; `--border-error:#C13A56`; `--shadow-sm:0 2px 6px rgba(255,105,180,0.20)`; `--shadow-md:0 4px 10px rgba(255,105,180,0.30)`; `--gloss:linear-gradient(180deg,rgba(255,255,255,0.55),rgba(255,255,255,0.15) 45%,rgba(255,255,255,0) 60%)`
- dark: "Kawaii Night" (mandatory despite source omission; `.dark` + `@media (prefers-color-scheme: dark)`, `localStorage` key `kawaii-theme`); `--bg-primary:#2E2238`; `--bg-secondary:#3B2C4A`; `--bg-surface:#473658`; `--text-primary:#FFF0F6`; `--text-secondary:#DCC6E6`; `--primary:#C9ADE8`; `--primary-strong:#C9ADE8` (inverted fill + `#2E2238` text); `--secondary:#F2A9C4`; `--accent-blue:#A8DFF7`; `--accent-mint:#A9F0C3`; `--accent-cream:#FFE9A8`; `--text-success:#7BE8A6`; `--text-error:#FF8FA8`; `--border-default:#57426A`; `--border-success:#7BE8A6`; `--border-error:#FF8FA8`; `--shadow-sm:0 2px 6px rgba(0,0,0,0.35)`; `--shadow-md:0 4px 10px rgba(0,0,0,0.45)`; reduced-alpha `--gloss`
- shape: `--radius-sm:12px`; `--radius-md:20px`; `--radius-lg:32px`; `--radius-pill:999px`; `--spacing-gap:1.5rem`; max-width `1140px`; `--z-dropdown:10`; `--z-modal:100`; `--z-toast:200`; `--gradient-rainbow:linear-gradient(100deg,#FF9EC4,#FFD1DC 30%,#FFF9C4 50%,#B9F6CA 65%,#B3E5FC 80%,#9D84B6)`; `--gradient-rainbow-text` (light `linear-gradient(90deg,#C2185B,#B26A00 28%,#2E7D4F 52%,#1E7FA0 74%,#7B5F96)`; dark `linear-gradient(90deg,#FF7EB3,#FFC24B 28%,#7BE8A6 52%,#7CD1FF 74%,#C9ADE8)`)
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)` (bouncy); keyframes `float` (8-12s alternate clouds), `twinkle` (sparkles), `wiggle` (mascot), `shimmer` (skeleton); disabled/opacity-only under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"Varela Round",sans-serif`; `--font-display:"Baloo 2",sans-serif` (hero H1, section titles, prices)
- scale: hero H1 `clamp(2.5rem,6vw,4.5rem)` with `--gradient-rainbow-text` `background-clip:text` (solid `--text-primary` fallback)
- icons: Google Material Symbols Rounded only; glyphs: `auto_awesome`/`star`, `cloud`, `favorite`, `check`, `close`, `menu`, `expand_more`, `progress_activity`, `face`, `clear_day`/`bedtime` (theme toggle)

## COMPONENT OVERRIDES
- btn: pill radius; `::before` glossy `--gloss` overlay; hover `brightness(1.05)` + `translateY(-2px)` + `--shadow-md`; focus `outline:3px solid var(--primary); outline-offset:2px`; `.btn--loading` rotating `progress_activity`; `.btn--danger` soft red fill distinct in both themes
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; `.card--pink`/`.card--blue`/`.card--mint` accent variants; `.card--skeleton` shimmer + `.card--empty`
- other: `.input-group` uses `--bg-surface`, `--radius-md`, 2px border, `aria-live="assertive"`; `.modal` plan-confirmation dialog triggered by Pricing CTAs (`rgba(46,34,56,0.6)` backdrop, CSS transitions for opening/open/loading/success/closing); `.toast` bottom-center (`--z-toast`, ~4s auto-dismiss); BEM naming (Tailwind Play CDN optional for layout utilities mapped to tokens, or custom CSS `@layer`/`@apply`)

## SECTIONS
- header: sticky translucent (`rgba(255,209,220,0.85)` light / `rgba(46,34,56,0.85)` dark) + `backdrop-filter:blur(10px)`; CSS cloud logo + wordmark; nav links with `text-decoration:underline wavy` hover/focus; `clear_day`/`bedtime` toggle; primary CTA; <768px hamburger panel (`--z-dropdown`)
- hero: layered soft radial-gradient airbrushed bg; `--gradient-rainbow-text` H1; subheadline; `.btn--primary` + `.btn--ghost`; CSS-only mascot (blob `border-radius`, blush radial-gradients, dot eyes, arc smile, `wiggle` keyframe), floating CSS clouds (rounded rects + circular pseudo-elements, 8-12s `float`), twinkling `auto_awesome` sparkles (all `aria-hidden`)
- features: 3 `.card`s (1->3 cols >=768px); `.card--pink`/`.card--blue`/`.card--mint`; 56px circular icon badge with darkened high-contrast icon, `--font-display` title, copy
- how_it_works: 3 step cards; `01`/`02`/`03` chips in `--gradient-rainbow` + `#222222` text, icon, title, copy; desktop dashed rainbow connector line (hidden/stacked mobile)
- testimonials: 3 `.card--testimonial`s; accent CSS circle avatar with initial or `face`, 5 `star` symbols, quote, name, role
- pricing: 3 tiers; middle `.pricing-card--featured` (2px `--primary` border, `--shadow-md`, desktop `scale(1.03)`, absolute "Most Popular" pill in `--gradient-rainbow` + `#222222` text, `.btn--primary`); others `.btn--secondary`/`.btn--ghost`; `check` (`--text-success`) feature lists; CTAs open plan-confirmation `.modal`
- faq: centered `max-width:800px`, 5-6 items, single-panel-open-at-a-time, rotating `expand_more`
- cta: full-width `--gradient-rainbow` banner (`--radius-lg`, gloss overlay, sparkles); `--font-display` H2, copy, inline email `.input-group` + `.btn--primary` (row desktop, col mobile); submit runs loading -> success + `.toast`
- footer: bg `#FBC9D8` (light) / `#261B30` (dark), text `#222222` / `#FFF0F6`; brand + tagline, links (About, Help Center, Privacy Policy, Terms of Service, Contact), Material Symbol social icons, copyright; wavy-underline link hover

## DO / DONT
- do: compose all clouds, sparkles, and mascot via pure CSS or Material Symbols (`aria-hidden="true"; pointer-events:none`); use darkened text/accent stops so pastel-on-pastel never occurs for body text
- dont: never use `#ffffff` (`#fefefe` for `--bg-surface`); no image assets, inline SVGs, local icons, or emojis
