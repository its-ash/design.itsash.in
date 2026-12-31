# THEME: AI-NATIVE UI
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: intelligent, adaptive, conversational, modern 2020s AI-era; minimal chrome, generous whitespace, quiet neutrals w/ 1 decisive indigo accent, ambient status pulse & live streaming text
- brand: invent one coherent fictional AI assistant product name in English (no lorem ipsum)

## TOKENS
- light: default; `--primary: #6366F1` (AI Purple, large text/icons/borders); `--primary-strong: #4F46E5` (hover + small accent text); `--bg-primary: #F5F5F5` (never `#ffffff`); `--bg-secondary: #fefefe`; `--text-primary: #17171B`; `--text-secondary: #52525B`; `--text-success: #047857`; `--success: #10B981`; `--text-error: #DC2626`; `--border-default: #E4E4E7`; `--border-success: #10B981`; `--border-error: #DC2626`; `--accent-soft: rgba(99, 102, 241, 0.10)`; `--stream-highlight` (temporary soft indigo tint fading to transparent after streaming)
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--bg-primary: #0C0C10`; `--bg-secondary: #17171E`; `--text-primary: #F5F5F5`; `--text-secondary: #A1A1AA`; `--primary: #818CF8`; `--primary-strong: #6366F1`; `--text-success: #34D399`; `--border-default: #26262E`; darker/subtler shadows; single minimal inline `<head>` theme-bootstrap snippet allowed to prevent flash
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown` (sticky header), `--z-modal`, `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `IntersectionObserver` adds `.is-visible` for section fade+translate reveals (fully visible w/o JS); reduced-motion renders streaming, typing pulses, ambient pulses, and reveals instantly

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Inter'` (body/UI); `--font-display: 'Space Grotesk'` (headings only) via Google Fonts
- scale: fluid `clamp()` sizing; stack rows `<=768px`
- icons: Google Material Symbols (Outlined); glyphs: `light_mode`, `dark_mode`, `check`, `expand_more` (no inline SVGs or local files, including 3-dot typing indicator built w/ pure CSS divs + keyframes)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (solid `--primary` -> `--primary-strong`, white text), `.btn--ghost` (transparent, `--border-default`), `.btn--danger` (distinct in light & dark)
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md`; `.skeleton` shimmer for initial assistant placeholder; `.card--empty` in chat panel pre-message; `.context-card` (`border-left: 3px solid var(--primary)`, compact fact chip); `.pricing-card--featured` (`--primary` border, "Most popular" badge, stronger elevation); `.testimonial-card` (quote icon, copy, initials avatar)
- other: `.chat-panel` (`flex-direction: column`, scrolling messages, sticky bottom `.chat-panel__input` row w/ "Ask anything..." input + Enter submit); `.chat-bubble--user` (right, `--primary` bg, white text, max-width ~75%) & `.chat-bubble--assistant` (left, `--bg-secondary`, border, `--text-primary`, max-width ~75%); `.typing-indicator` (3 pure-CSS dots pulsing `0 / .15s / .3s` in assistant bubble); `.streaming-text` (`overflow: hidden` width/clip-path/typewriter or JS char stream + `--stream-highlight` fadeout, `aria-busy="true"`, single final `aria-live="polite"` announce); hero ambient orb / green "Online" dot infinite `box-shadow` ripple pulse; `.toast` at `--z-toast` fixed bottom auto-dismiss; `.modal` CSS w/ backdrop blur shipped; flex exceptions: chat message list `flex-start` w/ `align-self` bubbles, step/list columns; Tailwind `@layer`/`@apply` or plain CSS mapped to tokens w/ BEM + `.is-*`

## SECTIONS
- header: sticky minimal-chrome bar w/ blurred `--bg-primary` backdrop, wordmark, anchor links, `light_mode`/`dark_mode` toggle (`aria-pressed`, `aria-label`, `localStorage` persistence)
- hero: conversational layout; `h1` w/ `.streaming-text` on 1 key phrase, subheadline, 2 CTAs (primary + ghost), pulsing green "Online" dot / ambient orb, interactive `.chat-panel` demo (welcome bubble -> typing indicator -> `.context-card` -> streamed answer -> sticky input; JS submit appends user bubble -> ~900ms typing -> streams 1 of 2-3 English product pitches -> clears input, keeps focus)
- features: 3 `.card--feature` cards w/ Material Symbol in tinted container, title, 1-2 sentences (e.g. Conversational by default, Context-aware, Agentic actions)
- how_it_works: 3 numbered steps w/ connecting line on desktop, stacked column on mobile
- testimonials: 3 `.testimonial-card` cards w/ attributed quotes, initials avatars, varied copy lengths
- pricing: 3 tiers (Free / Pro featured / Team), prices, check-icon feature lists, CTAs demonstrating full button state machine (loading >=1s -> success + `.toast`)
- faq: 5-6 real questions as native `<details>`/`<summary>` accordions w/ rotating `expand_more` symbol (zero JS)
- cta: full-width soft indigo `--accent-soft` wash panel (valid in both themes), `h2`, 1-line pitch, primary button
- footer: 3-4 flex link columns collapsing to 1 on mobile, tagline, copyright, hover + `:focus-visible` states

## DO / DONT
- do: use `--primary-strong` for small accent text on light to satisfy WCAG AA; announce final streamed message once via `aria-live="polite"`; ship complete `.modal` CSS
- dont: never use `#ffffff` background, raw inline SVGs (even for typing dots), inline `<script>` beyond the minimal `<head>` theme-bootstrap snippet, or character-by-character `aria-live` announcements
