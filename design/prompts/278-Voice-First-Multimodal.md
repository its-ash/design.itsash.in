# THEME: Voice-First Multimodal
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS voice-first, multimodal AI assistant; calm ambient washes, live audio telemetry, hands-free clarity
- brand: concise invented brand (e.g. "Voxa"); polished original English SaaS copy; plausible fictional testimonial names/roles

## TOKENS
- light: `--primary:#6B8FAF` (Muted Blue); `--primary-strong:#4C7191` (accessible text/links); `--secondary:#9B8FBB` (Gentle Purple); `--secondary-strong:#7B6FA3`; `--bg-primary:#FAFAFA`; `--bg-secondary:#F2F4F8`; `--surface-card:#FEFEFE` (never `#ffffff`); `--text-primary:#1C2330`; `--text-secondary:#566072`; `--text-success:#2F8F6B`; `--text-error:#C0574F`; `--border-default:#DFE4ED`; `--border-success:#2F8F6B`; `--border-error:#C0574F`; status: `--status-idle:#8A93A6`, `--status-listening:#6B8FAF`, `--status-processing:#9B8FBB`, `--status-speaking:#8A8FC4`; ambient: `--ambient-blue:rgba(107,143,175,0.14)`, `--ambient-purple:rgba(155,143,187,0.14)`; `color-scheme:light`
- dark: `.dark` class single source of truth; `--bg-primary:#141926`; `--bg-secondary:#1B2334`; `--surface-card:#212B40`; `--text-primary:#EAEFF7`; `--text-secondary:#A6B1C6`; `--primary:#8FB4D6`; `--secondary:#BDB3DD`; `--border-default:#2C3852`; lightened status/success/error tokens; `color-scheme:dark`; `localStorage` key `voxa-theme` (fallback `prefers-color-scheme`, applied at top of `script.js`)
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--shadow-sm:0 1px 3px rgba(28,35,48,0.08)`; `--shadow-md:0 10px 28px rgba(28,35,48,0.14)`; `--spacing-gap:1.5rem`; `--spacing-section:clamp(4rem,10vw,7rem)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; breakpoints `768px`, `1024px`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `@keyframes pulse` orb rings; `requestAnimationFrame` `<canvas>` waveform paused offscreen via `IntersectionObserver`; `prefers-reduced-motion` renders static bars + opacity fades `<=200ms`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (400/500/600); `--font-heading:'Sora',sans-serif` (600/700/800)
- scale: body `16px`/1.6; headings `clamp()` with `line-height:1.15`; font-weight 600 buttons
- icons: Google Material Symbols Rounded (`.material-symbols-rounded`, filled class `'FILL' 1`); glyphs: `graphic_eq`, `mic`, `record_voice_over`, `auto_awesome`, `touch_app`, `sensors`, `hearing`, `check_circle`, `error`, `star`, `close`, `menu`, `arrow_forward`, `expand_more`, `dark_mode`, `light_mode`

## COMPONENT OVERRIDES
- btn: `--radius-md`, `transition:var(--transition-fast)`; `.btn--primary` (`--primary` bg, white text), `.btn--secondary` (outlined ghost), `.btn--danger`, `.btn--icon`; 2px `--primary` outline + 2px offset focus ring; `.btn--loading` CSS ring spinner
- card: `.card` `--surface-card`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; `--primary` border on `focus-within`; `.skeleton` shimmer (demo modal); `.empty-state` (when browser lacks voice input)
- other: `.voice-orb` (`>=72px` circular `mic` button, concentric `.voice-orb__ring` pulse by status token, `aria-pressed`, "Start/Stop listening"); `.waveform` (`<canvas aria-hidden="true" role="presentation">` multi-sine bars in `--primary`/`--secondary`, Web Audio `AnalyserNode` on mic grant or simulated, CSS equalizer fallback); `.status-pill` (dot + text "Idle"/"Listening..."/"Processing..."/"Speaking..." in `aria-live="polite"`); `.spinner` (`--status-processing`); `.field` (reserved `.field__error` min-height, blur/submit email validation); `.modal__panel` (`max-width:560px`, `close` icon); `.toast` (`--z-toast`, 4s auto-dismiss)

## SECTIONS
- header: sticky translucent + backdrop blur + bottom border; `graphic_eq` + wordmark; smooth-scroll anchors (Features, How It Works, Pricing, FAQ); icon-only theme toggle (`aria-pressed`, dynamic `aria-label` "Switch to dark/light theme"); "Get Started" `.btn--primary`; mobile `menu` dropdown (`--z-dropdown`)
- hero: 2-col (copy | live voice demo) stacking on mobile; ambient radial gradient (`--ambient-blue`/`--ambient-purple`); eyebrow ("Voice-first · Multimodal · Hands-free"), H1, subheadline, "Start talking — it's free" (scrolls to CTA) + "Watch it in action" (opens demo `.modal`); right panel: `.voice-orb`, `.waveform`, `.status-pill`, `aria-live` transcript; state machine `idle -> listening (SpeechRecognition or simulated + .empty-state) -> processing (800-1200ms + .spinner/skeleton) -> speaking (speechSynthesis + boosted waveform) -> idle`
- features: 3 `.card`s (1-col -> 3-col at `>=1024px`): "Hands-Free by Design" (`mic`), "Multimodal Input" (`touch_app`), "Ambient & Contextual" (`auto_awesome`)
- how_it_works: 3 steps with status-tinted numbered badges connected by desktop line: (1) "Say the word" (listening pulse), (2) "It thinks in context" (processing spinner), (3) "It answers out loud" (speak animation + spoken response)
- testimonials: 3 `.card`s; 5 filled `star`s, voice/multimodal quote, CSS initials avatar, name, role/company
- pricing: 3 equal-height `.card`s (`align-items:stretch` justified); Starter ($0), Pro (featured, "Most Popular" badge, stronger border/shadow, primary CTA), Enterprise (custom); `check_circle` lists; monthly per-user + "billed annually" note; CTAs scroll to CTA
- faq: 5-6 items (privacy, languages, offline, accessibility, integrations, cancellation); `grid-template-rows:0fr->1fr`, rotating `expand_more`, first open by default
- cta: ambient gradient band; H2 ("Your voice is the interface"), subcopy, email `.field` + `.btn--primary` "Get early access" -> loading -> `check_circle` + "You're on the list" + `.toast`
- footer: brand + tagline, 4 link columns (Product, Resources, Company, Legal), Material Symbol social buttons (`aria-label`), divider, dynamic year copyright, "Designed for voice-first experiences"

## DO / DONT
- do: hand-authored custom CSS in `style.css` (Tokens -> Base/Reset -> Layout -> Components -> Page Sections -> Animations -> Utilities); skip-to-main link; `section aria-labelledby`; IDs only for skip-link/section anchors
- dont: utility frameworks, CDN CSS, external JS libs, analytics, backend calls; `#ffffff` bg; small body text in `--primary`/`--secondary` on light bg (use `--primary-strong`/`--text-*`); raw z-index numbers; inline SVGs/images/emojis
