# THEME: WORDS IN MOTION
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2010s Web Brutalism fused with modern glassmorphism and motion; oversized uppercase type, exposed grid, hard 2px borders, hard offset shadows, raw mono labels, `backdrop-filter` blur, drifting translucent gradient blobs, 3D tilt/parallax; light hero default (dark mandatory)
- brand: "WORDS IN MOTION" kinetic typography stage, web tool to choreograph animated kinetic type and export to the web; real English marketing copy, zero lorem ipsum

## TOKENS
- light: `--bg-primary:#F4F1EA`; `--bg-secondary:#fefefe` (never `#ffffff`); `--primary:#FF3B00` (pair with ink `#141210` text only, ~4.9:1 AA, never white text); `--secondary:#141210`; `--text-primary:#141210`; `--text-secondary:#57504A`; `--text-success:#0E7A3C`; `--text-error:#C81E1E`; `--border-default:#141210`; `--glass-bg:rgba(254,254,254,0.55)`; `--glass-border:rgba(20,18,16,0.65)`; `--glass-blur:14px`; `--gradient-accent:linear-gradient(100deg, #FF3B00 0%, #FF9A3D 100%)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- dark: `.theme-dark`/`.theme-light` + `@media (prefers-color-scheme: dark)` fallback (class wins); `--bg-primary:#141210`; `--bg-secondary:#1E1B17`; `--primary:#FF4D1A` (brightened for ~5:1 AA on `#141210`); `--secondary:#F4F1EA`; `--text-primary:#F4F1EA`; `--text-secondary:#B3ABA1`; `--text-success:#4ADE80`; `--text-error:#FF6B6B`; `--border-default:#F4F1EA`; `--glass-bg:rgba(20,18,16,0.6)`; `--glass-border:rgba(244,241,234,0.25)`
- shape: `--radius-sm:0px` (brutalist sharp default); `--radius-md:4px`; `--radius-lg:20px` (glass panels only); `--shadow-sm:3px 3px 0 var(--border-default)`; `--shadow-md:6px 6px 0 var(--border-default)` (hard offset, no blur); 2px solid `--border-default`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.22,1,0.36,1)`; `--ease-spring:cubic-bezier(0.34,1.56,0.64,1)` for kinetic entrances; keyframes: marquee scroll, staggered letter blur-in (`filter:blur(14px)`), blob drift, caret blink, shimmer, spinner; IntersectionObserver reveals (80ms stagger, gated via JS class on `<html>`); rAF hero parallax; reduced motion freezes marquees, strips tilt/parallax/loops, collapses reveals to opacity fades

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Archivo Black'` (massive uppercase headlines, tight tracking); `--font-base:'Space Grotesk'` (body/UI); `--font-mono:'Space Mono'` (eyebrows, labels, prices meta, footer meta); hand-authored CSS in `@layer tokens, base, layout, components, utilities` (no framework CDN)
- scale: fluid `clamp()` scale; hero display up to `clamp(2.75rem, 9vw, 7.5rem)`
- icons: Google Material Symbols via Google Fonts `<link>` (sun/moon theme icons, check, chevron); zero inline SVGs, local icons, or emoji icons; footer social links are uppercase mono text links

## COMPONENT OVERRIDES
- btn: uppercase display/mono, 2px solid `--border-default`, hard offset shadow; `.btn--primary` (`--primary` bg, `--secondary` ink text in light); `.btn--secondary` (transparent, ink border/text, hover fills ink + paper text); hover `translate(-2px,-2px)` + `--shadow-sm`->`--shadow-md`; focus 3px `--primary` outline + 2px offset doubled against `--border-default`; `.btn--danger` distinct in both modes
- card: `.card--brutal` (`--bg-secondary`, 2px `--border-default`, `--shadow-sm`, `--radius-sm`); `.card--glass` (`--glass-bg`, `backdrop-filter:blur(var(--glass-blur)) saturate(1.4)` + `-webkit-`, `@supports` solid fallback, `--radius-lg`); hover `translateY(-2px)` + shadow growth + optional `<=5deg` 3D tilt; `:focus-within` shifts border to `--primary`; `.skeleton` + `.card--empty`
- other: strict BEM with `is-` state classes (`is-open`, `is-visible`); marquee bands use `overflow:hidden` + duplicate `aria-hidden="true"` track

## SECTIONS
- header: sticky glass bar (`--glass-bg`, `backdrop-filter`, `--z-dropdown`); left `WORDS IN MOTION` display wordmark; mono uppercase links (FEATURES, HOW IT WORKS, PRICING, FAQ) with hover underline-slide; theme toggle (`aria-pressed`, dynamic `aria-label`, sun/moon icons); mobile menu button (`aria-expanded`, `aria-controls`) opening stacked glass panel
- hero: full-viewport flex col; mono eyebrow `A KINETIC TYPOGRAPHY STAGE`; H1 `WORDS IN MOTION` split into per-letter spans with mandatory staggered entrance (`filter:blur(14px); translateY(40px) rotate(6deg); opacity:0` -> sharp); `MOTION` uses `--gradient-accent` `background-clip:text`; 1-sentence subcopy; `.btn--primary` "Take the Stage" + `.btn--secondary` "See How It Works"; bg: 2-3 drifting `filter:blur()` orange/ink translucent blobs; floating `.card--glass` 3-stat mono strip with subtle 3D perspective tilt; bottom infinite marquee (pause on hover); rAF scroll parallax
- features: mono eyebrow `FEATURES`; 3 `.card--brutal` cards in flex row -> col; bordered square icon chip (orange Material icon), display title, copy (kinetic presets, variable-font motion axes, one-click export); staggered reveal
- how_it_works: 3 steps in flex row connected by horizontal rule (vertical mobile); oversized orange display numerals `01`/`02`/`03`, mono titles (`WRITE`, `CHOREOGRAPH`, `PERFORM & EXPORT`), short copy
- testimonials: 3 consistent cards (`.card--brutal` or `.card--glass`); oversized quote mark, base-font quote, circular `--gradient-accent` initials avatar (ink initials, no photos), mono name + role
- pricing: 3 tier cards (e.g. BACKSTAGE / STAGE / TOUR) in flex row -> col; middle featured with `--primary` 2px border, `MOST POPULAR` mono badge, larger hard shadow; display names/prices + mono billing label; Material `check` lists; footer microcopy line
- faq: 5-6 Q&A `<button>` accordion (`aria-expanded`, `aria-controls`, rotating 180deg chevron) + `role="region"` panels animated via `grid-template-rows: 0fr -> 1fr`; one open at a time
- cta: token-inverting high-impact panel (light: `#141210` ink bg + paper text; dark: `--gradient-accent` orange bg + ink text); blur-in staggered kinetic H2, supporting line, email form (loading -> success `aria-live`), privacy microcopy
- footer: ink bg in light (paper bg + hard top border in dark); giant outlined display watermark of wordmark; 3 mono uppercase cols (PRODUCT, RESOURCES, COMPANY); mono text social links (X / INSTAGRAM / DRIBBBLE); repeating theme toggle or `BACK TO TOP` anchor; mono copyright

## DO / DONT
- do: keep sharp `0px` corners on brutalist elements and `20px` only on glass panels; enforce `filter:blur()` on hero letter entrance and background blobs
- dont: never place white text on `#FF3B00`; never use inline SVGs, emojis, or drawn SVG brand logos; never hide reveal elements in CSS without a JS gate class on `<html>`
