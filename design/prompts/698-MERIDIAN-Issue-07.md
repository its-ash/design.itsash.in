# THEME: MERIDIAN: Issue 07
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Contemporary Editorial; warm paper tones, ink typography, burnt-orange accent, oversized serif display type, monospaced metadata, blurred gradient orbs, pure-CSS film-grain texture; Light default, deliberate Dark Mode
- brand: MERIDIAN (Issue 07), an independent literary/design journal; original English editorial copy; Tailwind CSS utilities for grid/spacing scaffolding + custom CSS in `style.css` organized via `@layer` (`tokens, base, components, utilities`) with strict BEM; pure CSS art only (no raster `<img>`, `aspect-ratio:3/4` for cover panels)

## TOKENS
- light: `--bg-primary:#F7F3EC`; `--bg-secondary:#EFE9DD`; `--bg-elevated:#FEFEFE` (never `#ffffff`); `--text-primary:#1C1A16`; `--text-secondary:#4A463E`; `--primary:#C4551B`; `--primary-hover:#A94615`; `--on-primary:#FEFEFE`; `--secondary:#4A463E`; `--text-muted:#8A8478` (>=24px, >=18.66px bold, or decorative meta only); `--text-success`/`--border-success:#2F6B3F`; `--text-error`/`--border-error:#B3261E`; `--border-default:rgba(28,26,22,0.16)`; `--gradient-accent:linear-gradient(135deg, #C4551B, #8A4630)`; `--blend-accent:multiply`; `--grain-opacity:0.5`
- dark: `--bg-primary:#1C1A16`; `--bg-secondary:#26231D`; `--bg-elevated:#2B2821`; `--text-primary:#F7F3EC`; `--text-secondary:#B5AE9F`; `--primary:#E8732F`; `--primary-hover:#F08A4B`; `--on-primary:#1C1A16`; `--secondary:#B5AE9F`; `--text-muted:#8A8478`; `--text-success`/`--border-success:#8FCE9A`; `--text-error`/`--border-error:#F0A49B`; `--border-default:rgba(247,243,236,0.18)`; `--gradient-accent:linear-gradient(135deg, #E8732F, #8A8478)`; `--blend-accent:screen`; `--grain-opacity:0.35`
- shape: `--radius-sm:2px`, `--radius-md:4px`, `--radius-lg:8px`; `--shadow-sm:0 1px 2px rgba(28,26,22,0.08)`, `--shadow-md:0 12px 32px rgba(28,26,22,0.14)`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem, 10vw, 8rem)`; `--z-dropdown:40`, `--z-modal:60`, `--z-toast:80`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.22, 1, 0.36, 1)`; keyframes: 18s orb drift, optional grain jitter (<=1px), ticker marquee, `.skeleton` shimmer, `rotate` spinner, `.reveal` fade-up (`.is-visible`), `grid-template-rows: 0fr -> 1fr` accordion; reduced-motion disables all keyframes (instant opacity, frozen marquee/orbs)

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Fraunces', Georgia, serif` (optical sizing + italic); `--font-base:'Inter', sans-serif`; `--font-mono:'IBM Plex Mono', monospace` (eyebrows, metadata, buttons, prices); `preconnect` + `display=swap`
- scale: fluid `clamp()` scale; mono uppercase buttons (`letter-spacing:0.08em`); restrict `--text-muted` to >=24px, >=18.66px bold, or decorative meta
- icons: Google Material Symbols Outlined (`light_mode`, `dark_mode`, `menu`, `south`, `arrow_forward`, `format_quote`, `check`, `expand_more`, `progress_activity`, `error`, `mail`, `rss_feed`, `public`, `north`); zero inline SVGs, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary`/`--on-primary`, hover `--primary-hover`), `.btn--ghost` (`--border-default`, hover `--shadow-sm`), mono uppercase `0.08em` tracking; focus `outline:2px solid var(--primary); outline-offset:2px`; active `scale(0.97)`; `.is-loading` spins `progress_activity` preserving exact dimensions; `.btn--success`/`.btn--error` revert after ~2.5s; `.btn--danger` distinct if added
- card: `--bg-elevated`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + `--primary` border shift; `focus-within` `--primary` highlight; `.card--featured` (`1.5px solid var(--primary)`, `--shadow-md`, slight desktop scale-up, mono "MOST READ" badge on `--primary`); `.skeleton` shimmer + fixed aspect ratio
- other: CSS Grid 12-col macro layouts (breakpoints 640/768/1024/1280) + Flexbox internals (`align-items:flex-start` exception for card text stacks & FAQ answers); `.input-group` 3px `color-mix(in srgb, var(--primary) 25%, transparent)` focus ring, ~900ms loading then inline success in `aria-live="polite"`; `body::before` fixed pure-CSS grain (layered `radial-gradient(rgba(28,26,22,0.4) 0.5px, transparent 0.5px)` at 3px/5px, `opacity:var(--grain-opacity)`, `mix-blend-mode:overlay`); blurred orbs (`--gradient-accent`, `blur(70px)`, `mix-blend-mode:var(--blend-accent)`); `localStorage` key `"meridian-theme"`; `color-scheme` per theme; NO modals

## SECTIONS
- header: Sticky frosted paper bar (`--bg-primary` at 80% alpha + `blur(12px)`, `z-index:var(--z-dropdown)`); Fraunces "MERIDIAN" + mono "ISSUE 07"; anchor nav (Features, Method, Pricing, FAQ); `aria-label="Toggle dark mode"` toggle; "Subscribe" `.btn--primary`; mobile `menu` disclosure panel (Esc closes, focus returns)
- hero: 12-col grid; left: mono eyebrow "ISSUE NO. 07", huge Fraunces H1 with 1 italic accent word in `--primary`, `--text-secondary` lede, `.btn--primary` + `.btn--ghost`, mono meta "184 PAGES · 12 ESSAYS · 4 INTERVIEWS"; right: `.hero__cover` (`3/4` CSS gradient panel, blurred orb, oversized italic "07" with `mix-blend-mode:var(--blend-accent)`, grain); staggered load-in + animated "SCROLL" cue (`south`)
- extra: Ticker (after Hero): full-width mono marquee `.ticker__track` ("ESSAYS - FIELD NOTES - INTERVIEWS - DISPATCHES - THE ARCHIVE") with duplicated `aria-hidden` copy, pauses on hover, frozen under reduced motion
- features: "Inside the Issue"; mono eyebrow + Fraunces H2 + hairline rule header pattern; 1->3 col `.card` grid (icon in tinted square, mono kicker, Fraunces H3, body copy, "Read more" link with `arrow_forward` translating on hover)
- how_it_works: "The Meridian Method"; 3 numbered steps with top rule line, oversized Fraunces italic "01/02/03" in `--text-muted` filling `--primary` on hover, titles + descriptions
- testimonials: "Field Notes from Readers"; 3 quote cards (large Fraunces italic quote, `format_quote` icon, mono attribution "- Name, Role"); middle card offset `translateY(2rem)` on desktop
- pricing: 3 `.card--pricing` tiers: Single Issue $14 (one-time), Annual $72/yr (featured, "MOST READ" badge, "$6 an issue" note, `.btn--primary`), Patron $180/yr; Fraunces price, `check`-icon list, mono footnote "Cancel anytime."
- faq: 5 real questions (digital/print access, frequency, cancellation, gifting, archive access); `.accordion__trigger` `<button aria-expanded aria-controls>` + `role="region"` panel, `grid-template-rows: 0fr -> 1fr`, `expand_more` rotates 180deg
- cta: `#subscribe` full-bleed panel with gradient orbs + grain, Fraunces headline, `.input-group` email form + submit btn, mono consent microcopy, `aria-live` feedback
- footer: `--bg-secondary`; brand column (wordmark, blurb, `mail`/`rss_feed`/`public` icon btns with `aria-label`); 3 link columns with slide-underline hover: Magazine (Archive, Masthead, Stockists), Company (About, Contact, Careers), Legal (Privacy, Terms, Cookies, Accessibility); bottom bar with JS year + "TOP" link (`north`)

## DO / DONT
- do: Keep all hex values inside `:root`/`.dark` tokens; set `color-scheme` per theme; limit `script.js` to theme init/toggle, mobile menu, accordion, newsletter flow, IntersectionObserver reveals, smooth scroll, footer year
- dont: Build any modals/popups; use `#ffffff`, raster `<img>`, data-URIs, inline SVGs, emoji icons, arbitrary hex Tailwind utilities, or lorem ipsum; use `--text-muted` for small body copy
