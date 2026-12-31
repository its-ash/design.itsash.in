# THEME: Weblex Dark Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 modern website builder aesthetic; dark-only full-viewport ambient video hero, electric lime-green accents, bottom-aligned hero lockup, pill CTAs, fully transparent navbar
- brand: "Weblex"; realistic benefit-driven English copy only (no lorem ipsum)

## TOKENS
- light: none (dark-only theme; light mode Not Recommended, omit light palette, theme toggle, localStorage persistence, and `prefers-color-scheme: light` overrides)
- dark: `:root` HSL channel tokens consumed as `hsl(var(--token))` or `hsl(var(--token) / alpha)`; `--background`/`--bg-primary`: `240 67% 1%`; `--foreground`/`--text-primary`: `0 0% 100%`; `--primary`: `73 98% 57%`; `--primary-foreground`: `240 67% 1%`; `--secondary`: `0 0% 100%`; `--muted`/`--bg-secondary`: `240 10% 12%`; `--muted-foreground`/`--text-secondary`: `0 0% 82%` (`/ 0.8` alpha); `--border`/`--border-default`: `0 0% 100%` (`/ 0.1` alpha); `--text-success`: `142 71% 45%`; `--text-error`: `0 84% 60%`; `--border-success` & `--border-error` (matching hue); pairings: lime bg -> near-black text, dark bg -> white/light text, white bg -> near-black text
- shape: `--radius-sm`: `8px`; `--radius-md`: `12px`; `--radius-lg`: `20px`; `--radius-pill`: `9999px`; `--shadow-sm` & `--shadow-md` (soft low-opacity dark-UI glows); `--spacing-gap`; tokenized hero specs (`603px` max-width, `100px` bottom padding, `62px` headline); `--z-video`, `--z-navbar`, `--z-dropdown: 1000`, `--z-modal: 1100`, `--z-toast: 1200`
- motion: `--transition-fast`: `150ms`; `--transition-normal`: `300ms`; `--ease-standard`: `cubic-bezier(0.4, 0, 0.2, 1)`; rAF hero video loop (`FADE_IN: 1s`, `FADE_OUT: 1.5s`) updating `--video-fade` (`opacity: var(--video-fade, 1)`), skipped when `duration` is `Infinity`/`NaN` or under `prefers-reduced-motion` (no autoplay, show poster/gradient)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>` + `preconnect`; `--font-display`: Space Grotesk or Sora; `--font-base`: Inter
- scale: hero `h1` `62px` desktop / `48px` tablet / `36px` mobile, `line-height: 1.1`, tight letter-spacing
- icons: Google Material Symbols (Outlined) stylesheet only (no inline SVGs or local icon files); `arrow_outward` (fallback `north_east`) for ArrowUpRight; `auto_awesome` (badge); `bolt`, `design_services`, `devices` (features); `star` (testimonials); `check` (pricing); `check_circle`, `error` (form); `expand_more` (FAQ); `menu`, `close` (mobile nav)

## COMPONENT OVERRIDES
- btn: `--radius-pill`, `44x44px` min target, `--transition-fast`; `.btn--primary`: lime bg, near-black text, `arrow_outward` icon (hover: brightness lift/lime glow + icon `translate(2px, -2px)`, focus-visible: offset lime outline ring, active: `scale(0.97)`); `.btn--secondary`: white bg, near-black text; `.btn--outline`: transparent, `1px hsl(var(--border) / 0.2)` border, white text; `.btn--danger` only if destructive action added
- card: `hsl(var(--bg-secondary))` or transparent + `1px hsl(var(--border) / 0.1)` border, `--radius-lg`; hover: `translateY(-2px)` + border alpha `0.1 -> 0.25`; focus-within: lime-tinted border
- other: `.badge` 1px bordered pill; `.input-group` pill `<input type="email">` with lime focus ring, `check_circle` valid and `error` invalid feedback; FAQ uses CSS `grid-template-rows: 0fr -> 1fr` + 180deg `expand_more` rotation; testimonial avatars use CSS gradient + initials (no external images)

## SECTIONS
- header: fully transparent navbar over hero (no background fill; optional 1px bottom hairline via `.is-scrolled` past hero); mobile drawer with `menu`/`close` icons; `scroll-margin-top` on target sections
- hero: `min-height: 100svh` (`100vh` fallback); full-bleed `object-fit: cover` abstract dark organic/gradient video (`autoplay muted loop playsinline`, `aria-hidden="true"`, `pointer-events: none`, `poster`, single commented `<source src="...">` placeholder allowed); NO dark overlay layer (plays at full opacity); layered near-black radial gradient + subtle lime glow fallback behind video (shown on `error`/`stalled` or reduced motion); rAF loop drives `--video-fade` (paused on pause/hidden tab); bottom-aligned flex column (`padding-bottom: 100px`), centered `max-width: 603px` block; 1px-bordered pill badge (lime dot or `auto_awesome` + e.g. "New · AI Builder 2.0"); 62/48/36px `h1`; CTA row (`.btn--primary` with `arrow_outward` + `.btn--secondary`)
- features: 3 cards; lime Material icons (`bolt`, `design_services`, `devices`), title, concise description
- how_it_works: 3 numbered steps (`01 / 02 / 03`), icon, title, description, optional connector line
- testimonials: 3 cards; 5 lime `star` icons, quote, CSS-gradient initials avatar circle, name, role
- pricing: 3 tiers; middle tier highlighted with lime border, "Most popular" pill badge, and `.btn--primary` (others `.btn--secondary`/`.btn--outline`); lime `check` icons on feature lists
- faq: 5-6 item single-open accordion; native button + `expand_more` rotating 180deg + CSS `grid-template-rows: 0fr -> 1fr`
- cta: Final CTA headline + `.input-group` pill email-capture form (~1s loading submit -> `check_circle` success or `error` validation)
- footer: secondary link columns + copyright

## DO / DONT
- do: build all 8 sections in exact order; keep `:root` dark-only in HSL channels; drive `--video-fade` via rAF (`1s` in / `1.5s` out) with layered near-black/lime radial-gradient fallback; map ArrowUpRight to `arrow_outward` (`north_east` fallback); tokenize `603px`, `100px`, `62px`, `9999px`
- dont: add any dark overlay over hero video; add light mode, theme toggle, or `prefers-color-scheme: light` overrides; use inline SVGs, local icon files, or external avatar photos; include placeholders beyond the single commented `<source>` video asset
