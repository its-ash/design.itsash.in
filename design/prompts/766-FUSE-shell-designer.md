# THEME: FUSE - Shell Designer
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism (2020s Digital Studio); translucent floating glass panels over soft radial "firework" gradient blooms; 1px translucent glass borders, layered soft shadows, smooth gradients; keywords: firework, shell, studio, glass, translucent, gradient, blur
- brand: FUSE; browser-based studio to craft, preview, and export custom terminal shell themes (prompt segments, colors, glyphs) for zsh, fish, PowerShell, Starship; real English product copy only

## TOKENS
- light: default first-visit presentation (loads Light even if OS prefers dark until user explicitly toggles and persists); bg built from `#e8eef8` gradients (never `#ffffff`; use `#fefefe` for near-white); icy tones `#d8e2f0`, `#e8eef8`; `--text-primary: #060a14`; `--text-secondary` / muted steel-blue accent: `#6a82a8`; dark navy anchors (`#060a14`, `#0a1020`, `#0c1424`) for accents, blooms, primary buttons; white-based translucent `rgba()` for `--glass-bg`, `--glass-border`, `--glass-highlight`; `--primary`, `--secondary`, `--bg-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` overrides; `--bg-primary: #060a14`; elevated `--bg-secondary: #0a1020` / `#0c1424`; `--text-primary: #e8eef8`; `--text-secondary: #d8e2f0`; muted accent: `#6a82a8`; dark-navy translucent `rgba()` for `--glass-bg`, `--glass-border`, `--glass-highlight`
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`; `--shadow-sm`, `--shadow-md`; `--spacing-gap`; `--backdrop-blur` (12-24px for panels, up to ~80px for `.bg-blooms` only); `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; slow subtle transform animations on 3-4 `.bg-blooms` orbs; subtle idle float on hero terminal preview; `prefers-reduced-motion` disables orb animations, transforms, and shimmer (opacity-only fades kept)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display`: Space Grotesk; `--font-base`: Inter
- scale: bound via `body` and heading selectors; Flexbox layout with `items-center` default; zero horizontal overflow at 320px
- icons: Google Material Symbols (Rounded) exclusively; sun/moon theme toggle, `star` rating icons (+ accessible label), pricing `check` icons, FAQ chevron, modal close, footer social icons

## COMPONENT OVERRIDES
- btn: `.btn` variants `.btn--primary` (light: navy-to-steel gradient; dark: icy gradient), `.btn--glass`, `.btn--danger` (distinct in both modes); active `scale(0.97)`; loading CSS spinner or animated Material icon reserving space; Final CTA submit cycles `idle -> loading -> success`
- card: `.glass-card`, `.glass-card--featured`; `var(--glass-bg)` + `backdrop-filter: blur(var(--backdrop-blur))` (`-webkit-` prefix) + 1px `var(--glass-border)` + `--radius-lg` + `--shadow-md` on `--bg-secondary` tone; hover `translateY(-2px)` + elevation shift; `.skeleton` shimmer variant; `@supports` fallback to more opaque solid background
- other: Tailwind CSS (`@layer components` / `@apply`) + BEM classes (`.glass-panel`, `.input-group`, `.input-group__error`, `.chip`, `.nav`); fixed `.bg-blooms` layer (3-4 large blurred radial-gradient orbs, `aria-hidden="true"`, `pointer-events: none`); Export demo modal ("Export your theme" from Hero/Pricing CTAs, blurred overlay); accessible FAQ accordion (`<button aria-expanded>`, height/opacity reveal, rotating chevron)

## SECTIONS
- header: sticky glass top bar (`z-index: var(--z-dropdown)`), FUSE wordmark, anchor links (Features, How It Works, Pricing, FAQ), sun/moon toggle (`aria-pressed`, dynamic `aria-label`), small primary CTA; mobile stacked or disclosure menu (`aria-expanded`) keeping logo, toggle, CTA reachable
- hero: glass badge chip ("New: Firework engine"), `<h1>` (e.g. "Design your shell like a studio piece"), subheadline, `.btn--primary` "Start designing" (opens Export modal) + `.btn--glass` "How it works" (scrolls to steps), short trust line; floating glass "terminal preview" panel with colored prompt segments over firework blooms
- features: 3 equal-height flex `.glass-card` items (3 cols -> stacked): Material icon in glass icon tile, title, 2-line copy (Live prompt preview, Segment & theme controls, One-click export for zsh, fish, PowerShell, Starship)
- how_it_works: 3 steps horizontal flex with connecting line on desktop, left-aligned number rail on mobile; numbered glass tokens `01` / `02` / `03` + title + copy (Pick a base shell -> Compose segments in the studio -> Export & fuse into your terminal)
- testimonials: 3 glass quote cards: CSS radial-gradient letter avatar (initials, no images), 5 `star` icons + accessible rating label, quote, name, role/company; `.skeleton` shimmer CSS variant
- pricing: 3 tiers: Spark (Free), Ignite (Pro, `.glass-card--featured`, "Most popular" chip, elevated glass, `.btn--primary`), Studio (Team); `.btn--glass` on outer tiers; 4-5 `check` features; "Cancel anytime" note; accessible monthly/yearly switch (`role="switch"`, `aria-checked`) swapping prices in `script.js`
- faq: 4-6 accordion items with real answers (supported shells, export formats, refunds, theme options, team plans)
- cta: large centered glass panel: `<h2>`, motivating copy, email `.input-group`, submit button (`idle -> loading -> success`, `aria-live`, `--border-success`/`--text-success`), privacy note
- footer: multi-column flex layout (stacks on mobile): FUSE blurb, 3 link groups (Product, Resources, Company), Material Symbols social icons (`aria-label`), copyright line

## DO / DONT
- do: default first visit to Light mode even when OS prefers dark (honor persisted `localStorage` once toggled); wrap `backdrop-filter` in `@supports`; keep panel blur 12-24px (~80px on `.bg-blooms` only); verify text contrast on glass over blooms in both modes
- dont: never use pure white `#ffffff` (use `#fefefe` / `#e8eef8`); never apply `backdrop-filter` on scrolling containers; no inline styles, inline scripts, inline SVGs, emoji icons, or lorem ipsum
