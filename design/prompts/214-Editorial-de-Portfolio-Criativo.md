# THEME: Creative Portfolio Editorial
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Magazine-like editorial graphic design portfolio; sophisticated, curated, expressive, artistic, detailed; flexible magazine spreads, generous whitespace, sharp cyan/magenta accents.
- brand: Graphic design portfolio / creative studio in English; curated, expressive, sophisticated studio voice.

## TOKENS
- light: `--primary: #2D2D2D`; `--secondary: #00FFFF`; `--accent-magenta: #FF00FF`; `--accent-yellow: #FFFF00`; `--accent-lime: #32CD32`; `--accent-blue: #00BFFF`; `--bg-primary: #fefefe`; `--bg-secondary: #F4F4F4`; `--text-primary: #2D2D2D`; `--text-secondary: #6B6B6B`; `--text-success: #32CD32`; `--text-error: #FF0055`; `--border-default: #E0E0E0`; `--border-error: #FF0055`; `--border-success: #32CD32`. Light bg pairs with `--text-primary`; dark/vibrant accent bg pairs with white text.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` class, `localStorage` persistence; `--bg-primary: #1A1A1A`; `--bg-secondary: #2D2D2D`; `--text-primary: #F5F5F5`; `--text-secondary: #A0A0A0`; `--border-default: #3D3D3D`; cyan/magenta accents preserved; never `#000000` bg.
- shape: `--radius-sm: 2px`; `--radius-md: 4px`; `--radius-lg: 8px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`.
- motion: `--transition-fast: 0.2s ease`; `--transition-normal: 0.4s ease-in-out`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables page-turn transforms and shimmer animations.

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Bodoni Moda', serif` (display/headlines); `--font-base: 'Inter', sans-serif` (body/UI).
- scale: oversized `Bodoni Moda` headlines with tight tracking contrasting `Inter` body text; rows collapse <768px.
- icons: Google Material Symbols.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-danger`; hover brightness/shadow shift; active `scale(0.97)`.
- card: `.card` on `--bg-secondary` with subtle borders; hover `translateY(-2px)`; `:focus-within` border highlight.
- other: `.project-spread` (asymmetric 2-col magazine spread: large image + caption col; hover reveals title/category/year + `scale(1.03)` image zoom); `.graphic-element-decor` (CSS-positioned thin rules, circles, geometric cyan/magenta shapes, `pointer-events: none`); `.gallery-page-turn` (CSS 3D `perspective`, `rotateY`, `transform-origin: left` with `--transition-normal`, prev/next buttons); `border-bottom: 2px solid #00FFFF` on section headings and nav links.

## SECTIONS
- header: sticky, `#fefefe` bg, `border-bottom: 2px solid #00FFFF`, `Bodoni Moda` logo, nav links with cyan underline hover, theme toggle, mobile hamburger.
- hero: magazine cover style: oversized `Bodoni Moda` headline, kicker label, large project image, `.graphic-element-decor` magenta/cyan shapes, primary CTA.
- features: 3 `.card`s with Material Symbols, hover `translateY(-2px)`, `:focus-within` highlight.
- how_it_works: 3 numbered editorial steps with large serif numerals, connecting decorative lines, alternating layout.
- extra: Project Gallery (between How It Works and Testimonials): `.project-spread` showcase with `.gallery-page-turn` 3D transitions across 3-4 projects, prev/next controls, hover metadata reveal + image zoom.
- testimonials: editorial pull-quote style, serif quotes, attribution, subtle decorative quotation marks.
- pricing: 3 tiers, middle tier highlighted (magenta `#FF00FF` border, "Most Popular" badge), feature lists, CTAs.
- faq: accessible accordion (`<details>`/`<summary>` or ARIA custom), animated open/close, rotating chevron.
- cta: full-width dark grey `#2D2D2D` band with white text, cyan `#00FFFF` accent button, decorative shapes (plus newsletter form).
- footer: secondary link columns, Material Symbols social icons, copyright, back-to-top control.

## DO / DONT
- do: enforce `pointer-events: none` on `.graphic-element-decor`; use cyan `#00FFFF` and magenta `#FF00FF` strictly as sharp accents (underlines, borders, shapes, hovers).
- dont: use `#ffffff` in light mode (`#fefefe` / `#F4F4F4` only) or `#000000` in dark mode (`#1A1A1A`); place cyan or yellow text on light/white backgrounds.
