# THEME: Zero Interface
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Invisible, ambient, voice-driven, AI-era (2020s) with Minimalism & Swiss discipline; near-zero chrome, generous negative space, hairline structure, oversized grotesque type, progressive disclosure (controls materialize on hover/focus/intent), voice-first + gesture + predictive AI reveals
- brand: "Aura" (wordmark, footer, concise real English copy)

## TOKENS
- light: `--bg-primary:#FAFAFA`; `--bg-secondary:#F0F0F0`; `--bg-tertiary:#F5F1E8` (How It Works & Final CTA); `--text-primary:#1A1A1A`; `--text-secondary:#6E6E6E`; `--primary:#1A1A1A` (Swiss black); `--primary-contrast:#FAFAFA`; `--secondary:#F0F0F0`; `--text-success:#3E7C4F`; `--text-error:#C0453E`; `--border-success`; `--border-error`; `--accent-listen:#5E9B71` (voice-listening ring); `--border-default:rgba(26, 26, 26, 0.10)` (hairlines); near-white `#FAFAFA`/`#F5F5F3` (never `#ffffff` or `#000000`)
- dark: `@media (prefers-color-scheme: dark)` + `.dark`/`.light` on `<html>` (`localStorage` key `theme`); `--bg-primary:#101010`; `--bg-secondary:#1A1A1A`; `--bg-tertiary:#221F1A`; `--text-primary:#F2F2F0`; `--text-secondary:#A8A8A4`; `--primary:#F2F2F0`; `--primary-contrast:#101010`; `--text-success:#8FC79E`; `--text-error:#E58880`; `--accent-listen:#8FC79E`; `--border-default:rgba(242, 242, 240, 0.12)`
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:20px`; `--shadow-sm:0 1px 2px rgba(0,0,0,0.05)`; `--shadow-md:0 12px 32px rgba(0,0,0,0.10)` (dark adjusts opacity); `--spacing-gap:1.5rem`; `.container` max-width 1160px, section `padding-block:clamp(4rem, 10vw, 8rem)`, left-aligned Swiss axis; `--z-header:40`; `--z-dropdown:60`; `--z-modal:100`; `--z-toast:200`
- motion: `--transition-fast:150ms`; `--transition-normal:320ms`; `--ease-standard:cubic-bezier(0.22, 1, 0.36, 1)` (ambient ease-out)

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk'` (500/700); `--font-base:'Inter'` (400/500/600); `--font-mono:'IBM Plex Mono'` (400: transcripts, eyebrows, step numerals)
- scale: `h1` `clamp(2.75rem, 6vw, 4.5rem)`, line-height `1.05`, letter-spacing `-0.02em`; `h2` `clamp(2rem, 4vw, 3rem)`; body `1rem`/`1.6`
- icons: Google Material Symbols Rounded: `mic`, `mic_off`, `graphic_eq`, `touch_app`, `waving_hand`, `auto_awesome`, `psychology`, `arrow_forward`, `chevron_left`, `chevron_right`, `close`, `check`, `add`, `remove`, `progress`, `light_mode`, `dark_mode`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary`/`--primary-contrast`), `.btn--ghost` (hairline border), `.btn--icon` (44x44), `.btn--danger` (soft red, distinct both modes); loading sets `aria-busy="true"` + spinning `progress` icon + fixed `min-width`
- card: `--bg-secondary`, hairline `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md` + border brightening; `.card--featured`; `.skeleton` shimmer; `.empty-state`
- other: Tailwind layout/spacing utilities only + BEM `@layer components` (`@apply` + `var()`); `.voice-orb` pure-CSS concentric `50%` rings (no SVG) around mic (`aria-pressed`), states `--idle` (4s breathing), `--listening` (faster pulse, `--accent-listen`), `--processing` (rotating ring), `--responding` (CSS equalizer bars), `--error` (soft red ring), announced via `aria-live`, static opacity under reduced motion; `SpeechRecognition`/`webkitSpeechRecognition` with simulated fallback + `.empty-state` (`mic_off` + "I didn't catch that. Try again."); `.transcript` mono typed demo (`steps()`/char-by-char caret, "Dim the lights and play some jazz." -> "Done. Lights at 40%. Playing 'Evening Jazz'.", re-triggerable, `aria-live="polite"`); `.chips` hidden (`opacity:0; translateY(4px); pointer-events:none`) until `:hover`, `:focus-within`, or touch-fallback class, clicking `<button>` runs transcript demo; `.modal` ambient demo (`rgba(0,0,0,0.5)` + blur, scale `0.96->1` + fade, orb cycles processing->responding, body scroll lock, returns focus); `.reveal` + IntersectionObserver `.is-visible` (visible without JS, hidden only under `html.js`)

## SECTIONS
- header: `.header` fixed transparent, hairline bottom border + bg fade in on scroll; "Aura" left, nav links (Features, How it works, Pricing, FAQ) hidden `<768px`, theme toggle (dynamic `aria-label`) + ghost "Get started" right; `--z-header`
- hero: 2-col flex `>=1024px` (copy left, orb right), stacked centered below; mono eyebrow ("VOICE-FIRST · CONTEXT-AWARE · INVISIBLE"), `h1` ("Technology that disappears."), 1-sentence subcopy, primary "Start listening" + ghost "See it in action" (opens modal), `.voice-orb`, `.transcript`, `.chips` ("Play jazz", "Dim the lights", "Start a focus session")
- features: 3 cards: Voice-first control (`mic`/`graphic_eq`), Gestures & presence (`waving_hand`/`touch_app`), Predictive intelligence (`auto_awesome`/`psychology`); "Learn more ->" revealed on card hover/focus-within
- how_it_works: `--bg-tertiary`, col->row `>=768px`; oversized mono `01`/`02`/`03` + `h3` + copy ("Speak naturally" / "It reads the context" / "It acts before you ask"); 1-line mono quoted command revealed on hover/focus-within
- testimonials: swipeable carousel (3 quotes, name + role); ~800ms `.skeleton` shimmer on load; `chevron_left`/`chevron_right` + dots, touch swipe (~40px), keyboard arrows, `aria-live` ("Testimonial 2 of 3"), no auto-advance
- pricing: 3 tiers: "Ambient" (Free, 3 features, ghost CTA), "Pro" ($12/mo, `.card--featured`, "Most popular", 4 features, primary CTA), "Studio" ($39/mo, 4 features, ghost CTA); `check` icons; CTAs simulate loading->`check` + confirmation (`aria-live`); footnote "Prices in USD. Cancel anytime."
- faq: 5 items (voice privacy, offline use, gesture support, device compatibility, cancellation); first open by default, one open at a time, `add`->`remove` rotation, `grid-template-rows: 0fr -> 1fr`
- cta: `--bg-tertiary`; `h2` ("Ready to stop tapping?"), subcopy, email `.input-group` (button shows `check` + "You're in." via `aria-live`), chips ("Get early access", "Book a demo") on input focus
- footer: hairline top border, "Aura", Product (Features, Pricing, FAQ), Company (About, Blog, Careers), Legal (Privacy, Terms) with hover underline-reveal, copyright + tagline + "Back to top" (`href="#"` allowed only here)

## DO / DONT
- do: guarantee pointer + keyboard + touch parity for every progressive-disclosure control; verify 320px/768px/1440px, both themes, reduced motion
- dont: use `#ffffff` or `#000000`; use SVGs for orb or icons; auto-advance carousel; hide primary CTAs; break without JS or Web Speech API
