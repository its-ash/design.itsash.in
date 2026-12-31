# THEME: Frosted Glass
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Calm, legible, uniform translucent frosted panes over a subdued photo-toned slate gradient; NOT vivid glassmorphism (no saturated blobs, no tinted gradients inside panels, no refraction, no edge highlight lines).
- brand: Realistic English product copy across all sections; credit `references/00-flagship-implementation-specs/frosted-glass.md` in `style.css` header comment.

## TOKENS
- light: `--color-bg:#7c8a99`; `--color-bg-photo-a:#93a2b0`; `--color-bg-photo-b:#5c6b7a`; `--bg-image:linear-gradient(160deg, var(--color-bg-photo-a) 0%, var(--color-bg-photo-b) 100%)` on `body` (`background-attachment:fixed`); `--color-surface:rgba(255,255,255,0.55)`; `--color-surface-strong:rgba(255,255,255,0.72)`; `--color-border:rgba(255,255,255,0.4)`; `--color-text:#16202b`; `--color-text-muted:#3d4a58`; `--color-primary:#1f6feb`; `--color-accent:#1a1f26`; `--text-success:#1a7f37`; `--text-error:#d1242f`; dark surfaces (`.badge`, dark scrim, primary) pair w/ `#ffffff` text.
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; deep slate backdrop `#232c36` -> `#141a21`; scrim surfaces `rgba(20,26,33,0.6)` / `rgba(20,26,33,0.78)`; `--color-text:#e8edf3`; `--color-text-muted:#aeb9c6`; `--color-border:rgba(255,255,255,0.14)`; keep `--color-primary:#1f6feb` w/ `#ffffff` text; dark-safe `--text-success`/`--text-error`.
- shape: `--radius-sm:8px`, `--radius-md:14px`, `--radius-lg:20px`, `--radius-pill:999px`; `--shadow-sm:0 2px 8px rgba(10,16,24,0.18)`, `--shadow-md:0 6px 20px rgba(10,16,24,0.22)`, `--shadow-lg:0 14px 36px rgba(10,16,24,0.26)`; `--blur-backdrop:12px`; `--space-1`..`--space-24` (4/8/12/16/24/32/48/64/96px); `--z-dropdown:100`, `--z-modal:200`, `--z-toast:300`.
- motion: `--ease-standard:cubic-bezier(0.2, 0, 0, 1)`; `--transition-fast:.18s`; `--transition-normal:.28s`.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Sora` or `Poppins` (`--font-display`) and `Inter` (`--font-base`); do not use SF Pro system stack as primary font.
- scale: fluid `clamp()` across `--text-xs`..`--text-5xl`; breakpoints ~640px and ~1024px.
- icons: Google Material Symbols (`light_mode`, `dark_mode`, `star`, `check`, `check_circle`, `error`, `expand_more`, etc.).

## COMPONENT OVERRIDES
- btn: `--radius-pill`, frosted scrim, `--shadow-sm`; hover `--color-surface-strong` + `--shadow-md`; focus `outline:2px solid var(--color-primary); outline-offset:2px`; active `scale(0.97)`; `.btn--primary`, `.btn--ghost`, `.btn--danger`, `.is-loading`, `.is-success`, `.is-error`.
- card: uniform frosted pane (`background:var(--color-surface)`, `border:1px solid var(--color-border)`, `backdrop-filter:blur(12px)` + `-webkit-`), `--radius-lg`, `--shadow-md`, `--space-6` padding; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` border `--color-primary`; `.card--skeleton`.
- other: Tailwind CDN or clean custom CSS mapped to `.btn`, `.card`, `.input`, `.badge`, `.nav`; identical frosted pane material across nav, cards, buttons, inputs (`--color-surface-strong` for inputs, focus `0 0 0 3px rgba(31,111,235,0.28)`); solid fallbacks `@supports not (backdrop-filter:blur(1px))` & `@media (prefers-reduced-transparency:reduce)` -> `#eef2f6` light / `#232c36` dark (`backdrop-filter:none`); modal backdrop `rgba(10,16,24,0.5)` + blur (for "Try demo" or plan comparison).

## SECTIONS
- header: sticky frosted nav, Material Symbol logo + wordmark, links, `light_mode`/`dark_mode` toggle, `.btn--primary`.
- hero: headline, subheadline, primary + ghost CTAs, frosted glass styled mock UI product panel (not an image), trust badges row.
- features: 3 frosted `.card`s w/ Material Symbol icon, title, description; hover lift + shadow shift.
- how_it_works: 3 numbered steps in vertical-then-horizontal flex layout, each in a frosted card.
- testimonials: 2-3 frosted cards w/ quote, initials `.badge` circle avatar, name, role, `star` Material Symbols.
- pricing: 3 tiers (Free / Pro / Enterprise); Pro highlighted w/ `--color-primary` accent border & `.badge` "Most Popular"; feature lists w/ `check` icons.
- faq: native `<details>`/`<summary>` frosted accordion rows, rotating `expand_more` icon on `[open]`.
- cta: full-width frosted panel w/ headline, email `.input` + `.btn--primary`, `aria-live="polite"` feedback.
- footer: secondary columns (Product, Company, Resources), Material Symbol social links, copyright, muted text.

## DO / DONT
- do: repeat identical flat frosted scrim + `blur(12px)` across all raised surfaces; include `@supports not` and `prefers-reduced-transparency` fallbacks; include `frosted-glass.md` credit comment in `style.css`.
- dont: no tinted panel gradients, edge highlight lines, refraction, or vivid glassmorphism gradients; no SF Pro as primary font; no inline SVG, local icon files, or emoji icons.
