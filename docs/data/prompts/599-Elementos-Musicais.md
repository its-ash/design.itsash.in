# THEME: Elementos Musicais
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Creative Musical infographic; vibrant, rhythm-driven, dynamic flow; musical notes, sound waves, instrument silhouettes, audio frequency bars, beat-inspired spacing
- brand: "Elementos" music learning/production platform; creative, energetic English copy; no lorem ipsum

## TOKENS
- light: `--primary:#E74C3C` (red); `--secondary:#3498DB` (blue); `--accent-purple:#9B59B6`; `--accent-amber:#F39C12`; `--accent-green:#27AE60`; `--dark-slate:#34495E`; `--bg-primary:#FEFEFE` (never `#FFFFFF`); `--bg-secondary:#F4F6F9`; `--text-primary:#2C2C2C`; `--text-secondary:#5D6D7E`; `--text-success:#1E8449`; `--text-error:#C0392B`; `--border-default:#DCE1E8`; `--border-error:#E74C3C`; `--border-success:#27AE60`
- dark: `--bg-primary:#1B2631`; `--bg-secondary:#24313D`; `--text-primary:#FEFEFE`; `--text-secondary:#AEBBC9`; `--text-success:#2ECC71`; `--text-error:#FF8A80`; `--border-default:#3B4A5A`; keep accents vibrant, lightening any accent failing AA contrast; deepen `--shadow-sm`/`--shadow-md` so elevation stays visible; `localStorage` key `theme`
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:20px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap:1.5rem`; beat scale `--beat-1:8px` through `--beat-6:48px` (8px multiples for padding, gaps, stagger delays); `--z-dropdown:1000`; `--z-modal:2000`; `--z-toast:3000` (sticky header below `--z-dropdown`)
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes float` (translateY + slight rotation, 4-8s, varied delays); `@keyframes eq` (scaleY bounce); beat-synced staggered scroll reveals via `IntersectionObserver` adding `.is-visible`; freeze/disable float, equalizer, canvas waveform, and scroll-reveals under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Montserrat'` (700, 800); `--font-base:'Inter'` (400, 500, 600); Google Fonts `<link>`
- scale: bold dynamic `h1` in `--font-display`; body in `--font-base`; fluid mobile-first sizing from 320px up
- icons: Google Material Symbols Rounded (`music_note`, `graphic_eq`, `piano`, `queue_music`, `album`, `headphones`, `mic`, `star`, `check`, `close`, `arrow_forward`, `play_circle`, `dark_mode`, `light_mode`, `menu`); inline SVG allowed ONLY for decorative musical artwork (instrument silhouettes, floating note ornaments) with `aria-hidden="true"` and `pointer-events:none`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--secondary`, `.btn--ghost`, `.btn--danger` (distinct in light/dark); `44x44px` min; active `scale(0.97)`
- card: `.card`, `.card--featured`, `.card__title`; `--bg-secondary`, `--border-default`, `--shadow-sm`, `--radius-md`; hover `translateY(-2px)`
- other: `@layer` CSS (`tokens, base, layout, components, utilities`); Tailwind CDN permitted for layout utilities only without mixing conventions; demo/contact modal (`--z-modal`) with buffering state while demo visualization loads; `.input-group` email capture in Final CTA; optional toast at `--z-toast`

## SECTIONS
- header: sticky below `--z-dropdown`; solid `--bg-primary` or translucent blur; `music_note` + "Elementos" wordmark; anchors (Features, How It Works, Testimonials, Pricing, FAQ); `dark_mode`/`light_mode` toggle; mobile `menu` button opening flex-column dropdown at `--z-dropdown`
- hero: full-viewport centered flex column; `h1` with one word in red->blue->purple gradient; subheadline; `.btn--primary` "Start free trial" + `.btn--ghost` (`play_circle`) "Watch demo" -> modal; animated `<canvas>` layered sine-wave sound wave reading CSS variables via `getComputedStyle` (pauses when tab hidden); `aria-hidden="true"` floating notes; bottom-edge CSS-grid equalizer strip (12-24 thin bars with staggered `@keyframes eq`)
- features: 3 `.card` blocks (row->column); each themed Red, Blue, or Purple on Material Symbol (`graphic_eq`, `piano`, `queue_music`), title, description; beat-synced stagger reveal
- how_it_works: 3 steps (row->column); numbered beat badges (1, 2, 3 styled as rhythm markers), Material Symbol, title, text; connected by dotted sound-wave CSS border/background path (stacks vertically on mobile); beat-interval `transition-delay` via `.is-visible`
- testimonials: 3 `.card` blocks; avatar circle (initials or `person` icon on accent bg, no external images), 5 `star` icons, quote, name, role; subtle floating-note decoration; staggered reveal
- pricing: 3 tiers (row->column); middle `.card--featured` with "Most Popular" badge (text + color), `--primary` border, slight elevation/scale; name, price, `check` list, CTA (featured `.btn--primary`, others `.btn--secondary`/`.btn--ghost`); click triggers ~1.5s loading then success state
- faq: 5-6 items accordion (`grid-template-rows: 0fr -> 1fr`, rotating chevron, `aria-expanded`/`aria-controls`); closing note with "Still have questions?" link opening demo/contact modal
- cta: full-width band; dark mode: dark slate surface + red->blue->purple gradient glow; light mode: vibrant gradient over `--bg-secondary`; floating notes; email `.input-group` + `.btn--primary` subscribe -> validate -> loading -> success (`aria-live` + optional toast)
- footer: `--bg-secondary` flex wrap of Product/Company/Resources link groups + Material Symbol social icons + copyright; stacks on mobile

## DO / DONT
- do: read `<canvas>` waveform colors from CSS vars via `getComputedStyle` and pause when tab hidden; enforce 8px beat-scale spacing and `align-items:center` flex default
- dont: never use `#FFFFFF` for `--bg-primary` (`#FEFEFE` only); no external image files; no inline SVGs for functional icons (decorative musical artwork only)
