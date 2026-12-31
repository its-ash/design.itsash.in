# THEME: Organic Biophilic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: nature-inspired, sustainable, calming 2020s eco-wellness aesthetic; warm beige and deep soil surfaces, natural leaf greens, subtle CSS paper/stone textures, organic blobs
- brand: single cohesive fictional eco-wellness/plant-care brand (original name, wordmark, voice); English copy; zero external image files

## TOKENS
- light: `--primary:#228B22` (Forest Green); `--primary-strong:#1E7A1E` (required for normal-size white text on green fills to pass AA vs 4.4:1); `--secondary:#8B4513` (Earth Brown); `--accent:#87CEEB` (Sky Blue, dark text only); `--bg-primary:#F5F5DC` (Beige, never pure white); `--bg-secondary:#EDE8D3`; `--text-primary:#22301D`; `--text-secondary:#5A6650`; `--text-success:#1F6B24`; `--text-error:#A63D2F`; `--border-default:#D9D3BD`; `--border-success:#1F6B24`; `--border-error:#A63D2F`; `--on-primary:#FEFEFE`
- dark: `--primary:#7FC97F` (light leaf green); `--secondary:#C89B7B` (lightened earth); `--accent:#87CEEB`; `--bg-primary:#10190F` (deep soil); `--bg-secondary:#1A2919`; `--text-primary:#F1EEDC`; `--text-secondary:#B7C2A5`; `--text-success:#8FE396`; `--text-error:#F2A08E`; `--border-default:#33422F`; `--on-primary:#14261A`; `localStorage` key `biophilic-theme`
- shape: `--radius-sm:12px`; `--radius-md:16px`; `--radius-lg:24px`; `--spacing-gap:1.5rem`; `--shadow-sm`/`--shadow-md` soft green-tinted natural shadows (e.g. `0 8px 24px rgba(34,139,34,0.12)` light, deeper dark); CSS layered radial/repeating gradients for paper/stone textures; CSS `border-radius` blobs (`60% 40% 30% 70% / 60% 30% 70% 40%`) preferred over non-interactive `aria-hidden` SVG blobs
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; breakpoints ~480/768/1024px; `scroll-padding-top` for sticky header

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Quicksand` (`500-700`, `--font-heading` for headings) + `Inter` (`--font-base` for body)
- scale: body `>=16px`; fluid heading sizes via `clamp()`
- icons: Google Material Symbols Rounded exclusively (leaf icon, sun/moon toggle, `check`, modal close, social icon buttons)

## COMPONENT OVERRIDES
- btn: `.btn` variants `--primary`, `--secondary`, `--ghost`, plus `.btn-danger` defined for both themes; `--radius-md` (16px); `--on-primary` text; active `scale(0.97)`; `.btn--loading` pure-CSS spinner with fixed dimensions
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg` (24px), `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `.card--skeleton` shimmer; empty state with Material icon + guidance
- other: accessible modal triggered ONLY by featured pricing CTA (`role="dialog"`, `aria-modal="true"`, `aria-labelledby`, `--z-modal` backdrop, Material close button, plan name + price summary + confirm button with loading->success state); FAQ `<button>` triggers + `aria-expanded`/`aria-controls` animated panels

## SECTIONS
- header: sticky translucent `backdrop-filter` surface; brand wordmark, anchor links, sun/moon toggle, primary CTA, mobile hamburger menu
- hero: 2-col flex (stacks `<768px`); eyebrow badge with leaf icon; H1/subcopy; primary CTA + ghost secondary CTA ("See how it works" -> `#how`); decorative layered organic CSS gradient blobs (`aria-hidden`)
- features: 3 flex-wrapped `.card`s, each with Material icon inside tinted blob-shaped container, title, copy
- how_it_works: 3 numbered steps with organic circular number badges + connecting curved/dashed CSS line (horizontal desktop, vertical mobile)
- testimonials: 3 cards with quote, Material `star` rating + sr-only "Rated 5 out of 5", gradient initial-circle avatar (no images), name, role
- pricing: 3 tiers; middle featured tier elevated with `--border-success` ring, "Most Popular" text badge, CTA opens confirmation modal; outer CTAs smooth-scroll; feature lists with `check` icons
- faq: min 5 items; native `<button>` triggers + `aria-expanded`/`aria-controls` CSS-animated panels
- cta: banner with newsletter `.input-group` email form (validates email on submit, `.btn--loading` -> success state + inline `aria-live` confirmation)
- footer: multi-column flex (stacks mobile): brand blurb, secondary link columns, Material Symbol social icon buttons (`aria-label`), copyright/legal line

## DO / DONT
- do: use `--primary-strong` (`#1E7A1E`) for normal-size white text on green fills; pair `--accent` (`#87CEEB`) only with dark text; disable parallax blobs/transforms/smooth scroll under `prefers-reduced-motion`; use BEM (`.card--featured`, `.btn__spinner`)
- dont: never use pure white `#ffffff` for beige bg, never put light text on `#87CEEB`, never load external images/icon files, never use inline SVG icons (blobs only if decorative/`aria-hidden`)
