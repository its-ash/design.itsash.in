# THEME: KEY - A Wire to Nowhere
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s-contemporary vintage/nostalgic tribute to the telegraph key; brass, aged paper, morse dots/dashes, humming wires, long-distance longing; effects: Glow, Neumorphism, Gradients, Micro-animations, Hover Effects via CSS filters, keyframes, transitions, transforms
- brand: "KEY" / "KEY - a wire to nowhere"; wistful telegraph English voice; light mode is primary/canonical default (dark mode mandatory)

## TOKENS
- light: `--primary: #382715`; `--primary-veil: #38271562` (38% alpha overlays/stops/halos); `--secondary`/`--accent: #e8c98f` (brass key); `--muted: #8a795c` (weathered ink); `--bg-primary: #e8dcc8` (aged paper, `#fefefe` only if near-white needed); `--bg-secondary`: lighter palette-derived cream tint for elevated cards; `--text-primary: #241a10`; `--text-secondary: #8a795c`; `--text-success`: patina green (>=4.5:1); `--text-error`: sealing-wax red (>=4.5:1); `--border-default`: soft palette-derived brown; `--border-success`/`--border-error` match text tokens; `--gradient-brass`: `135deg` `#e8c98f` to `#8a795c`; `--gradient-paper`; `--glow-brass`: warm brass box-shadow halo; `--shadow-neu`: dual neumorphic shadow tuned to paper; pairings `#e8dcc8` <-> `#241a10`/`#170f08`
- dark: "night telegraph office"; `--bg-primary: #170f08`; `--bg-secondary: #241a10`; `--text-primary: #e8dcc8`; `--text-secondary`: brightened `#8a795c` tint (>=4.5:1 on `#170f08`); warm dark brown borders; intensified `--glow-brass`; `--shadow-neu` retuned for dark surfaces
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown` (mobile menu), `--z-modal` (dialog), `--z-toast` (success toast)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; keyframes: `pulse` (breathing morse dot), `travel` (wire current), `blink` (telegraph indicator), `gradient-shift` (hero backdrop)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only; `--font-display: 'Fraunces'` (headings); `--font-base: 'Libre Franklin'` (body); `--font-mono: 'IBM Plex Mono'` (morse strings, telegraph micro-labels, prices, postmarks)
- scale: fluid sizing via `clamp()`
- icons: Google Material Symbols only (`light_mode`/`dark_mode`, `check`, `check_circle`, `error`, `expand_more`, rating stars, social icons); no raw inline SVGs or image assets

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-brass` fill, `#241a10` text, subtle glow, hover intensifies `--glow-brass`); `.btn--secondary` (neumorphic pressed-paper, letterpress text); `.btn--ghost` (text + underline "wire"); active `transform: scale(0.97)` (telegraph key tap); success flip e.g. "Sent" + `check`
- card: `--bg-secondary`, `--border-default`, `--shadow-neu`, `--radius-lg`; aged telegram-slip styling with pure-CSS morse dot/dash rules and mono postmark micro-labels; hover `translateY(-2px)` + shadow/glow shift
- other: `.input-group` styled as mono telegram transmission line with underline (`--border-success` + `check_circle`, `--border-error`/`--text-error` + `error`); FAQ triggers rotate `expand_more`

## SECTIONS
- header: sticky; morse monogram logo (`−·−` for "K"), anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`light_mode`/`dark_mode`), compact `.btn--primary` CTA; `scroll-margin-top` on target sections
- hero: oversized Fraunces headline, mono morse line (`−·− · −·−−` = "KEY"), keyframed `gradient-shift` backdrop (paper + drifting brass radial glow), blinking telegraph dot, optional pure-CSS telegraph-key silhouette (gradients/filters/border-radius, no SVG/img), CTAs `.btn--primary` "Send the First Message" (to CTA) and `.btn--secondary` "Read the Wire" (to Features)
- features: 3 cards with Material Symbol in neumorphic brass-wash circle, title, 2-3 lines copy, mono micro-label (`MSG 01: STOP` style); angles: 1) The Wire (instant transmission), 2) The Key (tactile, deliberate sending), 3) The Silence (quiet, human, ad-free)
- how_it_works: 3 steps ("Tap the Key", "Ride the Wire", "Arrive Somewhere") joined by CSS gradient "wire" with animated `travel` pulse dot (vertical on mobile)
- testimonials: 3 telegram quote cards; mono quote with `STOP` separators, initials-monogram avatar in neumorphic circle, name + role, Material Symbol star rating with accessible text label
- pricing: 3 tiers: "Local Wire" (free), "Long Distance" (featured: brass gradient border, `--glow-brass`, mono "MOST POPULAR" badge, `.btn--primary`), "Continental" (premium); mono price, Material Symbol `check` feature list, `.btn--secondary` on non-featured; optional `role="switch"` monthly/annual toggle
- faq: 4-6 themed questions with `expand_more` accordion
- cta: full-width animated-gradient panel with `--glow-brass`, poetic headline, telegram-line email form with Loading -> Success state ("Message sent. The wire hums."), inline `aria-live` feedback, decorative morse
- footer: dark-token inversion (`#170f08` bg, `#e8dcc8` text, adapts via tokens in dark mode); columns: Product anchors, Company, Resources, Material Symbol social links; legal bar with copyright + morse sign-off

## DO / DONT
- do: default to canonical Light mode; keep `--primary-veil: #38271562` for translucent overlays/halos; craft all visual motifs purely with CSS gradients, filters, borders, and Material Symbols; verify >=4.5:1 contrast in both modes
- dont: never use pure white `#ffffff` for paper surfaces; never use raw inline SVGs, local/external images, lorem ipsum, or dead `href="#"` links; never let glow or gradients obscure text contrast or interactive targets
