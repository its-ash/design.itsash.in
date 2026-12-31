# THEME: Seapunk (2011-2013)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: aquatic teal/cyan, dolphins, waves, 90s CGI/Web 1.0 nostalgia, yin-yang, glitch, holographic, watery, kitschy, ironic retrofuturism (Tumblr seapunk, Rihanna 2012 SNL visuals)
- brand: kitschy, ironic English copy ("dive in", "surf the net", "totally holographic", "as seen on your dad's 1998 screensaver"); no lorem ipsum

## TOKENS
- light: `@media (prefers-color-scheme: light)` + `.light` override; pale aquatic bg (never `#ffffff`, e.g. `#e6f7f7` or `#d8f0ee`), dark teal text (`#062c31`/`#0d4750`); retain cyan/pink/lime accents (darken cyan for light-mode text AA)
- dark: default theme (`:root`): `--color-bg:#062c31`; `--color-surface:#0d4750`; `--color-surface-strong:#135b66`; `--color-border:#00e5ff`; `--color-text:#eafffc`; `--color-text-muted:#9fd9d4`; `--color-primary:#00e5ff`; `--color-accent:#ff6ec7`; `--color-lime:#a6ff3d`; `--holo-gradient:linear-gradient(120deg, #00e5ff, #ff6ec7, #a6ff3d, #00e5ff)`; `--wave-bg:radial-gradient(120% 90% at 20% 0%, rgba(0,229,255,0.18), transparent 55%), radial-gradient(100% 80% at 90% 100%, rgba(255,110,199,0.14), transparent 55%)` over `--color-bg` (`background-attachment:fixed`)
- shape: `--radius-sm:4px`; `--radius-md:12px`; `--radius-lg:24px`; `--radius-pill:999px`; `--shadow-sm:0 2px 8px rgba(0,229,255,0.25)`; `--shadow-md:0 8px 20px rgba(0,229,255,0.28)`; `--shadow-lg:0 18px 40px rgba(0,229,255,0.32)`; `--space-1:4px`, `--space-2:8px`, `--space-3:12px`, `--space-4:16px`, `--space-6:24px`, `--space-8:32px`, `--space-12:48px`, `--space-16:64px`, `--space-24:96px`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; signature 2px holographic border (`background-clip: padding-box, border-box` over `--holo-gradient`)
- motion: `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `transition: var(--ease-standard) .2s`; CSS-only glitch (`text-shadow` cyan/pink offsets animated on hover/load); disable transforms/animations under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Orbitron` or `VT323`/`Press Start 2P` for `--font-display` (substituting non-web-safe `'Papyrus', 'Herculanum', 'Verdana', sans-serif`), `Inter` or `Roboto Mono` for `--font-sans` (`'Verdana', 'Geneva', sans-serif`) and `--font-mono` (`'Courier New', monospace`)
- scale: `--text-xs:0.75rem`; `--text-sm:0.875rem`; `--text-base:1rem`; `--text-lg:1.125rem`; `--text-xl:1.375rem`; `--text-2xl:1.75rem`; `--text-3xl:2.25rem`; `--text-4xl:3rem`; `--text-5xl:4rem`; fluid `clamp()` display sizes
- icons: Google Material Symbols only (wave, check, error, sun/moon, social); zero inline SVGs, local icon files, or emoji as icons

## COMPONENT OVERRIDES
- btn: gap `var(--space-3)`; 2px `--holo-gradient` border on `.btn--primary`; hover `translateY(-2px)` + `--shadow-md`; focus-visible 2px `--color-accent` outline, offset 2px
- card: `--color-surface` + 2px `--holo-gradient` border (`background-clip: padding-box, border-box`); hover `translateY(-2px)` + shadow shift
- other: Tailwind CDN or custom CSS with BEM-lite classes (`.nav`, `.btn`, `.btn--primary`, `.card`, `.input`, `.badge`, `.section-hero`, `.pricing-tier`); `.input` valid `--color-lime` border, invalid `--color-accent` pink border + error text/icon; `<details>`/`<summary>` FAQ with `--color-surface` and open-state accent border; CSS-only wave dividers between sections (repeating radial-gradient or border-radius scallop shapes); optional CSS-gradient yin-yang motif in hero or footer

## SECTIONS
- header: sticky pill `.nav` with 2px `--holo-gradient` border, logo (text + wave Material Symbol), anchor links, sun/moon theme toggle (`aria-label="Toggle dark mode"`)
- hero: display headline with cyan/pink `text-shadow` glitch effect, subheading, `.btn--primary` ("Dive In") + secondary `.btn`, `.badge` ("EST. 2012 · STILL WET"), optional CSS yin-yang
- features: 3 `.card`s with Material Symbol icon, title, description; CSS wave divider between sections
- how_it_works: 3 numbered steps (`--font-mono` numbers) in flex row->col connected by dashed cyan lines
- testimonials: 2-3 quote cards with CSS circle initial avatars, name, ironic seapunk quotes
- pricing: 3 tiers; middle tier highlighted with `--holo-gradient` border + "MOST HOLY" `.badge`; price, `check` icon feature list, `.btn` CTA
- faq: `<details>`/`<summary>` accordion (no JS), `--color-surface`, open-state accent border, rotating chevron
- cta: full-width band with `--holo-gradient` border, headline, `.btn--primary` (plus newsletter input)
- footer: secondary link columns, Material Symbol social icons, small print, optional CSS yin-yang

## DO / DONT
- do: preserve exact CSS token names (`--color-*`, `--holo-gradient`, `--wave-bg`); keep `background-attachment:fixed` on `--wave-bg`; darken `#00e5ff` for light-mode text; limit `script.js` to theme toggle + smooth scroll
- dont: use `#ffffff` in light mode; use inline SVGs, local icon files, image assets for waves/yin-yang, or emoji as icons; write JS for FAQ accordion
