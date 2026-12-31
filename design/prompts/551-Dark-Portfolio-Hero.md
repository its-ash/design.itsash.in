# THEME: Dark Portfolio Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 creative-developer portfolio; contemplative, dark-only, editorial-premium; steel-blue dual-stop gradient glow, Instrument Serif italic display type, blurred dark pill navbar, looping dark fluid HLS video
- brand: fictional creative developer portfolio in English; vanilla HTML/CSS/JS (no Tailwind, no build step), custom CSS with `@layer tokens, base, layout, components, utilities` + BEM; GSAP 3 + ScrollTrigger CDN; hls.js CDN

## TOKENS
- light: none (explicit dark-only exception: source marks light mode "Not Recommended"; omit `.dark` class, `prefers-color-scheme` light/dark branching, theme toggle, and `localStorage` theme persistence)
- dark: `:root` global default: `--primary: #89AACC`; `--secondary: #4E85BF`; `--bg-primary: #0a0a0a`; `--bg-secondary: #141414`; `--text-primary: #f5f5f5`; `--text-secondary: #888888`; `--text-success: #5fd39a`; `--text-error: #ff7a7a`; `--border-default: #1f1f1f`; `--border-error: rgba(255, 122, 122, 0.5)`; `--border-success: rgba(95, 211, 154, 0.5)`; `--accent-gradient: linear-gradient(90deg, #89AACC, #4E85BF)`; `--glow: rgba(137, 170, 204, 0.35)`; `--video-tint: #1a2a4a`; `--overlay-dark: rgba(10, 10, 10, 0.2)`; gradient-filled elements pair with dark `#0a0a0a` text
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.4)`; `--shadow-md: 0 12px 32px rgba(0, 0, 0, 0.5)`; `--spacing-gap: clamp(1.25rem, 3vw, 2rem)`; `--z-navbar: 100`; `--z-dropdown: 200`; `--z-modal: 300`; `--z-toast: 400`; `--z-loading: 500`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; GSAP 3 + ScrollTrigger (`power3.out`, hero `y: 50->0` `1.2s` staggered after loader; section reveals `y: 30->0`, `stagger: 0.1`); `gsap.matchMedia()` under `prefers-reduced-motion` sets final states immediately and disables scroll dot, role cycling, video drift, and pauses HLS video

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base: 'Inter', sans-serif` (400, 500, 600); `--font-display: 'Instrument Serif', serif` (400, italic) for all `h1`/`h2`/large numerals in italic
- scale: hero H1 `clamp(2.75rem, 8vw, 7rem)` Instrument Serif italic; fluid `clamp()` headlines; `scroll-margin-top` on section anchors; `font-variant-numeric: tabular-nums` on loader counter
- icons: Google Material Symbols Rounded ligatures (`check`, `expand_more`, `format_quote`, `menu`, `close`, `progress_activity`, `mail`, `alternate_email`, `link`, `code`, `auto_awesome`, `animation`, `devices`, `error`); zero external image files or inline SVGs

## COMPONENT OVERRIDES
- btn: `.btn--primary` uses composite gradient-border technique (`linear-gradient(var(--bg-secondary), var(--bg-secondary)) padding-box` + `--border-default` rest / `--accent-gradient` hover/focus `border-box`, `1px solid transparent`, `box-shadow: 0 0 16px var(--glow)` on hover); `.btn--ghost` (transparent, stroke border); `.btn--danger` (`--text-error`/`--border-error`); `.is-loading` swaps label for rotating `progress_activity`
- card: `.card` (`--bg-secondary`, 1px `--border-default`, `--radius-lg` 20px, `--shadow-sm` -> `--shadow-md` + `translateY(-2px)` + `--glow` border on hover); 44x44px gradient-ring icon chip
- other: composite gradient-border technique reused across `.btn--primary`, logo ring, icon chips, and featured pricing card; zero modals (do not add any modal/popup); initial hidden states for reveals applied by JS only for no-JS resilience

## SECTIONS
- header: fixed centered pill `.nav` (`rgba(20, 20, 20, 0.7)`, `backdrop-filter: blur(12px)`, 1px `--border-default`, `--radius-pill`, `--z-navbar`); 36x36px gradient-ring monogram logo + brand name; pill anchors with `IntersectionObserver` scroll-spy (`aria-current` + gradient text/pill bg); small `.btn--primary` "Say hi"; `<768px` `menu` hamburger dropdown (`--z-dropdown`); GSAP fade + `y: -20->0` after loader
- hero: `min-height: 100svh`, centered; 3 background layers: (1) HLS `<video>` (`hls.js` + Safari native `canPlayType('application/vnd.apple.mpegurl')`, `const HLS_URL = '...'; // PLACEHOLDER`, ~17s looping dark navy `#1a2a4a` fluid waves, CSS fallback layered radial gradients in `--video-tint` with slow drift), (2) `var(--overlay-dark)` 20% scrim, (3) 12rem bottom fade `linear-gradient(to top, var(--bg-primary), transparent)`; eyebrow, massive italic H1, 2s role-cycler (`["Creative Developer", "UI Designer", "Motion Artist"]`, `aria-hidden` + static `sr-only` list), sub-sentence, "View my work" (`.btn--primary`) + "Say hi" (`.btn--ghost`), vertical scroll track + 1.5s infinite `@keyframes scroll-down` dot
- features: 3 `.card`s (`flex: 1 1 320px` wrap -> col mobile), 44x44 gradient-ring icon chips (`auto_awesome`, `animation`, `devices`), ScrollTrigger reveal
- how_it_works: 3 flex columns; `01` / `02` / `03` Instrument Serif italic gradient text (`background-clip: text`); desktop gradient dashed connector pseudo-element
- testimonials: 3 `.card`s with gradient `format_quote`, quote, 44px gradient-ring initials circle (no images), name, role
- pricing: 3 equal-height (`stretch`) flex columns; middle `.pricing-card--featured` uses composite gradient border, "Most popular" gradient pill (`#0a0a0a` text), slight elevation, gradient-filled CTA button (`#0a0a0a` text); Instrument Serif italic price + gradient `check` items
- faq: 5-6 item single-open accordion (`expand_more` 180deg rotation, CSS `grid-template-rows: 0fr -> 1fr`)
- cta: soft radial `--glow` backdrop, massive italic headline, copy, email `.input-group` + `.btn--primary` "Get in touch" mailto link
- footer: left brand (logo + tagline); right columns: Company (About, Blog, Careers, Contact), Resources (Portfolio, Process, FAQ, Press), Social (44x44 icon buttons: `mail`, `alternate_email`, `link`, `code`); bottom bar with JS dynamic year + smooth "Back to top"
- extra: Loading screen `.loader` (`--z-loading: 500`, `--bg-primary`, locks body scroll): `000`->`100` `rAF` counter over ~2.2s (`tabular-nums`, large Instrument Serif italic), cross-fading rotating words "Design" -> "Create" -> "Inspire" every ~0.9s (vanilla JS + CSS transitions, no Framer Motion), `--accent-gradient` progress bar with `--glow`; exits at 2.7s via 0.6s fade/scale then removes from DOM (0.3s fade under reduced motion)

## DO / DONT
- do: apply initial reveal hidden states via JS (never CSS) so content stays visible if GSAP/JS fails; mark the HLS `.m3u8` URL `// PLACEHOLDER`; stick to CSS `@layer` + BEM
- dont: add light mode, theme toggle, modals, Tailwind, Framer Motion, inline SVGs, emojis, or external image files
