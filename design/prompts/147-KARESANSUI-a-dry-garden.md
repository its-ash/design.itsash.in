# THEME: KARESANSUI - A Dry Garden
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Minimalist Swiss zen dry-garden (2020s contemporary); raked gravel, weathered stone, stillness, strict grid, generous whitespace, 1px hairline decoration; short declarative zen English copy (e.g. "Stillness, raked into form.", "Ma (間) - The Space Between")
- brand: KARESANSUI (枯山水); CSS-drawn enso ring mark (circle with border + gradient mask, no SVG) + wordmark "KARESANSUI"

## TOKENS
- light: DEFAULT; `--bg-primary:#F4EEE1`; `--bg-secondary:#EDE5D3`; `--text-primary:#2B2721`; `--text-secondary:#6B6154`; `--primary:#2B2721`; `--on-primary:#F4EEE1`; `--secondary:#C2AE8B`; `--accent-soft:#E8DCC8`; `--border-default:rgba(43,39,33,0.12)`; `--text-success:#4A6B4F`; `--text-error:#A04B38`; `--border-success:rgba(74,107,79,0.5)`; `--border-error:rgba(160,75,56,0.5)`; `--glass-bg:rgba(244,238,225,0.55)`; `--glass-border:rgba(255,255,255,0.45)`; `--shadow-neu-light:rgba(255,255,255,0.85)`; `--shadow-neu-dark:rgba(107,97,84,0.18)`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)`; `--bg-primary:#1B1814`; `--bg-secondary:#241F1A`; `--text-primary:#F4EEE1`; `--text-secondary:#A79C8B`; `--primary:#E8DCC8`; `--on-primary:#26221C`; `--secondary:#D3BF9C`; `--accent-soft:#3A332B`; `--border-default:rgba(244,238,225,0.14)`; `--text-success:#8FB58A`; `--text-error:#D98B78`; `--glass-bg:rgba(36,31,26,0.55)`; `--glass-border:rgba(244,238,225,0.10)`; `--shadow-neu-light:rgba(255,255,255,0.04)`; `--shadow-neu-dark:rgba(0,0,0,0.5)`
- shape: `--radius-sm:8px`; `--radius-md:16px`; `--radius-lg:28px`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem,10vw,7.5rem)`; max-width `72rem`; `--shadow-sm`, `--shadow-md`; `--z-dropdown:50`; `--z-modal:100`; `--z-toast:150`; glass `backdrop-filter:blur(14px) saturate(1.1)` + 1px `--glass-border`; subtle dual-shadow neumorphism on sand surfaces
- motion: `--transition-fast:150ms`; `--transition-normal:320ms`; `--ease-standard:cubic-bezier(0.25,0.8,0.25,1)`; card hover `translateY(-2px)`; hero scroll cue 2s float; IntersectionObserver `.is-visible` scroll-reveal gated under `.js` on `<html>`

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Cormorant Garamond",serif` (400, 500, 600); `--font-base:"Inter",sans-serif` (400, 500, 600); optional `Noto Serif JP` (400) for hero kanji `枯山水`
- scale: hero H1 `clamp(2.5rem,6vw,4.5rem)`; eyebrows uppercase `font-size:0.75rem`, `letter-spacing:0.2em`; body `1rem-1.125rem`, `line-height:1.7`
- icons: Google Material Symbols Outlined only (`<span class="material-symbols-outlined">`); glyphs: `grain`, `spa`, `water_drop`, `format_quote`, `check`, `expand_more`, `arrow_downward`, sun/moon toggle, `language`-style social icons

## COMPONENT OVERRIDES
- btn: `.btn--primary`, `.btn--ghost`, `.btn--block`; `--radius-md`; subtle neumorphic/brightness hover; `.is-loading` ~1.2s simulated newsletter submit; `.is-success`/`.is-error` via `--text-success`/`--text-error`; `.btn-danger` omitted
- card: `--bg-secondary` or glass over gradient; `--radius-lg`; 1px `--border-default`; `:focus-within` border shifts to `--secondary`; no skeleton or empty states
- other: `.theme-toggle` neumorphic pill/circle; `.faq` single-open-at-a-time accordion with 180deg `expand_more`; pure-CSS raked-sand bg: `--bg-primary` + `repeating-linear-gradient` 2px lines `rgba(194,174,139,0.10)` spaced ~18px + 2-3 blurred `radial-gradient` stones (`#E8DCC8`/`#C2AE8B`, `filter:blur(60px)`); custom CSS + BEM exclusively (no Tailwind)

## SECTIONS
- header: sticky glass bar (`--z-dropdown`); CSS enso ring + "KARESANSUI"; nav (Features, Process, Testimonials, Pricing, FAQ); theme toggle; compact `.btn--primary` "Begin"; <768px hamburger slide-down glass panel
- hero: `min-height:90vh` centered flex column over full raked-sand + stone-blur composition; eyebrow "枯山水 · KARESANSUI"; serif H1; <=60w subcopy; `.btn--primary` "Enter the Garden" + `.btn--ghost` "View Pricing"; scroll cue `arrow_downward` in neumorphic circle (2s float)
- features: centered section header (eyebrow + serif H2 + intro, repeated across sections); 3 glass `.card`s; neumorphic circular disc (`grain`, `spa`, `water_drop`), H3, copy, hairline divider
- how_it_works: `.steps` on `--bg-secondary` with soft neumorphic elevation; 3 steps joined by 1px hairline connector (horizontal desktop, vertical mobile); oversized serif "01"/"02"/"03" in `--secondary`, H3, description
- testimonials: 3 glass cards; `format_quote` in `--secondary`, quote, hairline, CSS-gradient initials avatar circle, name (`--text-primary`), role (`--text-secondary`)
- pricing: 3 `.card` tiers; middle tier featured (larger padding, `--shadow-md`, `--secondary` border or ink header, "Most Chosen" badge, `.btn--primary`); others `.btn--ghost`; `check` feature lists; CTAs anchor to Final CTA
- faq: centered single column (`max-width:48rem`), 5-6 items separated by hairlines on glass/gradient band
- cta: full-width glass panel over strongest ambient gradient; serif H2, copy, newsletter `.input-group` + `.btn`, one-line privacy microcopy (`--text-secondary`)
- footer: inverted band (`--primary` bg + `--on-primary`/`--bg-primary` text; `--bg-secondary` in dark if contrast requires); enso + tagline, 3 link groups (Product, Company, Resources), social Material Symbols in neumorphic circles, copyright, "Back to top", repeated theme toggle

## DO / DONT
- do: enforce BEM + pure custom CSS; place glass panels over gradients so blur is visible; repeat theme toggle in header and footer
- dont: never use `#ffffff` (use `#fefefe` max); no modals, popups, dropdown menus, toasts, skeleton/empty cards, `.btn-danger`, images, inline SVGs, or emojis
