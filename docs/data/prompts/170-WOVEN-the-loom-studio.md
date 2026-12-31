# THEME: WOVEN - The Loom Studio
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism (Glass & Soft UI), 2020s Digital era; artisanal weaving studio; frosted panels over layered warm gradients, backdrop blur, soft neumorphic shadows, gentle hover motion evoking light through handwoven cloth; Light mode primary
- brand: WOVEN - the loom studio; CSS Grid for macro layouts (`repeat(auto-fit, minmax(...))`, hero split, footer columns) + Flexbox (`align-items: center` default) for component internals; Tailwind CSS (`@layer`/`@apply`) or clean custom CSS mapped to tokens; strict BEM (`block__element--modifier`)

## TOKENS
- light: `--primary: #1f1610` (deep espresso); `--secondary: #d49a4a` (ochre thread); `--bg-primary: #f2e6d0` (warm cream; never pure white, `#fefefe` only if unavoidable); `--bg-secondary: #e8dcc8`; `--text-primary: #1f1610`; `--text-secondary: #a08c6e`; `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success` (warm-harmonized AA); glass tokens `--glass-bg`, `--glass-bg-strong`, `--glass-border`, `--glass-blur`, `--glass-saturate`; neumorphic `--shadow-raised`, `--shadow-pressed`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` (mandatory warm low-luminance variant): `--bg-primary: #2c1f14`; `--bg-secondary: #1f1610`; `--text-primary: #f2e6d0`; lightened `--text-secondary` for contrast; dark translucent glass (`rgba(31,22,16,...)`, light hairline borders) and deepened ambient gradient blobs
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 24px`; `--shadow-sm`, `--shadow-md`, `--shadow-glow`; `--spacing-gap`, fluid `--spacing-section` (`clamp()`); `--z-dropdown` (sticky header), `--z-modal`, `--z-toast`; `aspect-ratio: 1` on circular avatars
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Fraunces', serif` (headings, wordmark); `--font-base: 'Inter', sans-serif` (body)
- scale: fluid `clamp()` typography
- icons: Google Material Symbols Rounded exclusively (no inline SVGs, local icon files, or emoji icons)

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary` (`--secondary` bg + `--primary` text), `.btn--ghost` (glass surface), `.btn--danger`
- card: `.glass-card` (`backdrop-filter: blur(var(--glass-blur)) saturate(var(--glass-saturate))`, `--glass-bg`, `1px` `--glass-border`, `--radius-lg`, `--shadow-md`, `@supports not (backdrop-filter...)` opaque fallback); hover `translateY(-2px)` + shadow/border brightening; `:focus-within` accent highlight
- other: ambient radial gradient backdrop (`#d49a4a`, `#a08c6e`, `#f2e6d0`) + CSS-generated woven crosshatch texture and thread lines (no external images); `.input-group` in Final CTA/footer

## SECTIONS
- header: sticky frosted glass bar (`--z-dropdown`); Fraunces "WOVEN" wordmark, nav links (Features, Process, Testimonials, Pricing, FAQ), theme toggle, primary "Book a Workshop" button; mobile hamburger opens glass slide-down panel
- hero: full-viewport over layered warm gradient backdrop with subtle CSS woven crosshatch overlay; eyebrow "The Loom Studio", large Fraunces headline ("Threads of light, woven by hand."), subcopy, primary + ghost CTAs, scroll cue, optional CSS gradient/border loom/thread motif
- features: CSS Grid row of 3 `.glass-card`s: "Handwoven Goods", "Workshops & Classes", "Bespoke Commissions" (Material symbol inside neumorphic circle, title, description, hover lift)
- how_it_works: 3 numbered steps ("01 Choose Your Thread", "02 Warp the Loom", "03 Weave & Finish") connected by dashed thread line on desktop, vertical stack on mobile
- testimonials: grid of `.glass-card` quotes with Material `star` ratings, client/student name + role, CSS gradient-initial avatars (`aspect-ratio: 1`)
- pricing: 3 tiers: "Thread" (single workshop), "Weave" (monthly membership; highlighted "Most Popular" badge, accent border/glow, subtle scale, distinct in dark mode), "Loom" (studio access / full commission); `check` feature lists, CTAs
- faq: accessible accordion (`button` + `aria-expanded`/`aria-controls` + `role="region"`, rotating chevron Material Symbol, 5-6 questions on skill level, materials, shipping, returns, gifts, class sizes)
- cta: large `.glass-card` panel over intensified gradient; headline, subcopy, email `.input-group`, primary button with loading to success `aria-live` feedback
- footer: brand block + tagline; secondary link columns (Studio: About, Journal, Contact; Support: Shipping, Returns, Care Guide; Legal: Privacy, Terms); Material social icons; copyright

## DO / DONT
- do: keep ambient layered warm gradients behind glass panels for refraction; ensure glass opacity passes >=4.5:1 text contrast; include `@supports not (backdrop-filter...)` fallback; keep strict BEM
- dont: never hardcode hex values inside component rules; no external image dependencies, pure `#ffffff`, raw SVGs, emoji icons, or lorem ipsum
