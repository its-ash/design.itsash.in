# THEME: BlockFrame
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Neo-Brutalist, Pop-Graphic, Bold, Design-Led; pastel-neon color blocks, chunky 3px black borders, hard offset shadows, dense compact grids, zero border-radius
- brand: Fictional no-code website builder / design-tool "BlockFrame"; punchy, confident English copy; Tailwind CSS (Play CDN or build before `style.css`, mapped to `:root` via `@layer components`) with BEM-only HTML (never scatter raw Tailwind utilities in markup)

## TOKENS
- light: `--primary:#FE90E8` (hot pink); `--secondary:#C0F7FE` (sky blue); `--block-green:#99E885` (lime green); `--block-yellow:#F7CB46` (golden yellow); `--block-cream:#FFDC8B` (cream); `--block-black:#000000`; `--bg-primary:#FFFDF5` (off-white, never `#ffffff`, `#fefefe` max if needed); `--bg-secondary:#FFDC8B`; `--text-primary:#000000`; `--text-secondary:#3A3A3A`; `--text-success:#1F7A33`; `--border-success:#1F7A33`; `--text-error:#C81E1E`; `--border-error:#C81E1E`; `--border-default:#000000`; `--shadow-color:#000000`; pairing: light/pastel surfaces + `#000000` text, black surfaces + `#FFFDF5` or pastel text (pastels are fills/blocks only, never text on `#FFFDF5`)
- dark: overrides "None" source spec via inverted chrome (`@media (prefers-color-scheme: dark)` and `.dark`): `--bg-primary:#121212`; `--bg-secondary:#1C1C1C`; `--text-primary:#FFFDF5`; `--text-secondary:#CFC9BD`; `--border-default:#FFFDF5`; `--shadow-color:#FFFDF5`; `--text-success:#99E885`; `--border-success:#99E885`; `--text-error:#FF6B6B`; `--border-error:#FF6B6B`; pastel block tokens (`--primary`, `--secondary`, `--block-*`) stay identical with 3px black borders and black text popping against dark page
- shape: `--radius-sm:0`; `--radius-md:0`; `--radius-lg:0` (strictly flat, rectangles/blocks only, never circles); `3px solid var(--border-default)` borders; `--shadow-sm:2px 2px 0 var(--shadow-color)`; `--shadow-md:4px 4px 0 var(--shadow-color)`; `--shadow-lg:6px 6px 0 var(--shadow-color)`; `--spacing-gap:1.2rem` (dense compact grid); slight `rotate(-2deg)`/`rotate(2deg)` sticker accents; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`
- motion: `--transition-fast:150ms` (bold pastel hover color shift); `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.2,0,0,1)`; optional black marquee keyframe loop; `prefers-reduced-motion: reduce` disables transforms, marquee, accordion animations

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Space Grotesk', sans-serif` (400 body, 500 buttons/labels/nav, 700 headlines); optional `--font-mono:'Space Mono', monospace` for eyebrows, badges, step numbers
- scale: massive Space Grotesk 700 hero `h1` with tight line-height and 1-2 words wrapped in `.hl--pink` / `.hl--yellow` pastel highlight blocks; fluid `clamp()` sizing
- icons: Google Material Symbols Outlined only (no inline SVGs, local icon files, or emoji icons); glyphs: `dark_mode`/`light_mode`, `menu`, `star` (`FILL` 1), `check`, `error`, `expand_more`, `progress_activity`

## COMPONENT OVERRIDES
- btn: 3px solid `var(--border-default)`, `box-shadow:var(--shadow-md)`, radius 0, Space Grotesk 700; `.btn--primary` (pink), `.btn--secondary` (blue), `.btn--ghost` (off-white), `.btn--dark` (black, off-white text), `.btn--danger` (light `#D92D20` bg + `#FFFDF5` text + black border/shadow; dark `#FF6B6B` bg + black text + off-white border/shadow); hover shifts to alternate pastel in 150ms + `translate(-2px,-2px)` + `--shadow-lg`; focus `outline:3px solid var(--primary); outline-offset:3px`; active brutalist press `translate(4px,4px)` + `box-shadow:none` (or `scale(0.97)` fallback); `.btn--loading` 3px-bordered rotating square/circle or `progress_activity`
- card: `--bg-secondary` or pastel block fill, 3px solid `var(--border-default)`, `--shadow-md`, radius 0; interactive hover `translateY(-2px)` (or `-2px,-2px`) + `--shadow-lg` in 150ms; `:focus-within` thickens/shifts border; `.card--skeleton` shimmer; empty state with Material icon in bordered block
- other: `.input-group` off-white fill, 3px black border, hard offset shadow collapsing on focus, valid `--border-success`+`check`, invalid `--border-error`+`error` icon+`aria-live` text; FAQ ARIA accordion (`expand_more` 180deg); optional demo modal (`--z-modal`, Esc/backdrop close, focus trap)

## SECTIONS
- header: sticky `#FFFDF5` with 3px black bottom border; "BlockFrame" 700 wordmark + small pastel block accent; anchor links (Features, How It Works, Pricing, FAQ); chunky 3px-bordered theme toggle + `.btn--primary` "Get Started"; mobile hamburger (`menu`, Esc closes)
- hero: yellow block eyebrow ("NO-CODE, ALL BOLD"); massive Space Grotesk 700 `h1` with pastel-highlighted keyword; one-sentence subcopy; `.btn--primary` + `.btn--secondary`; 3 chunky stat blocks (pink/blue/green); 2-3 slightly rotated pastel decorative rectangles (hidden/adjusted mobile without overflow); optional black marquee band below hero (off-white uppercase Space Grotesk)
- features: eyebrow + H2 + subcopy; dense 3-col grid (`1.2rem` gap); pink, blue, green cards each with Material icon in bordered square chip, H3, one-line copy, "Learn more ->" link
- how_it_works: 3 cream/yellow step cards with giant `01 02 03` Space Mono numerals in bordered blocks, H3 + copy; horizontal desktop, vertical stacked timeline with thick black connector rule on mobile
- testimonials: 3 `figure`/`blockquote`/`figcaption` cards; yellow filled `star` Material icons (`FILL` 1); author name + role + pastel bordered initial-chip avatar
- pricing: 3 tiers; blue and cream outer tiers, middle "Pro" tier featured (black fill, off-white/pastel text, `--shadow-lg`, yellow "MOST POPULAR" badge, `.btn--primary`); `check` feature lists
- faq: 6 accordion items in cream cards (`<button aria-expanded>` + `role="region"`, `expand_more` rotation)
- cta: full-width black block; pastel-highlighted off-white headline, one-line copy, inline email `.input-group` + `.btn--primary` with loading/error/success `aria-live` flow
- footer: black block with 3px top border; wordmark + tagline; 3 columns (Product, Company, Legal) + social Material icons in bordered chips; copyright; off-white links shifting pastel on hover/focus

## DO / DONT
- do: enforce 0px radius everywhere and zero-blur hard offset shadows; use rectangles/blocks only; keep pastel blocks bold with 3px black borders and black text in both modes
- dont: use `#ffffff`; use pastel hexes as text on `#FFFDF5`; add border-radius or circular shapes; scatter raw Tailwind utilities in HTML; use inline SVGs or emoji icons
