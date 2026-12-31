# THEME: Airbrush / 70s-80s Illustration
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 1970s-1980s golden age of airbrushed sci-fi paperback covers, van murals, retro album/poster art; smooth gradient shading, soft sunset glows, polished chrome, laser lines, fantasy sci-fi scenes
- brand: fictional creative/design product in retro sci-fi/chrome/laser spirit; original English copy only; preserve CSS comment `Reference specification: references/00-flagship-implementation-specs/airbrush.md` in `style.css`

## TOKENS
- dark: default theme (fallback when OS has no `prefers-color-scheme`); `--bg-primary: #1a0f2e`; `--bg-secondary: #2b1b3d`; `--bg-elevated: #3d2554`; `--border-default: #6b4a8a`; `--text-primary: #fdf3e7`; `--text-secondary: rgba(253,243,231,0.72)`; `--primary: #ff6b35` (sunset orange); `--secondary: #ff2e88` (hot pink); `--chrome: #cbd5e1` (polished silver); `--text-success` / `--border-success` ~`#7ef0b0` (luminous mint); `--text-error` / `--border-error` ~`#ff5d73` (hot red); `--airbrush-glow` (soft radial sunset arc feathered to transparency); `--bg-image`; colored glow `--shadow-sm` / `--shadow-md` / `--shadow-lg` (orange/pink, never neutral gray)
- light: warm cream surfaces fitting sunset mood (e.g., `#fdf6ec`, `#f8ecdc`; use `#fefefe` instead of `#ffffff` where near-white is needed); deep purple text (~`#241533`); orange/pink primaries tuned for AA contrast on cream; darker steel tones for chrome lettering; `--text-success` / `--border-success` ~`#0e8f52`; `--text-error` / `--border-error` ~`#c81e3f`; softer airbrush opacity and darker glows
- shape: `--radius-sm: 8px`; `--radius-md: 16px`; `--radius-lg: 32px`; `--radius-pill: 999px`; `--space-*` scale with `--spacing-gap` mapped to `--space-6`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.3, 0, 0.15, 1)`; `prefers-reduced-motion` disables transforms, starfield twinkle, and spinner motion while keeping opacity fades

## TYPOGRAPHY & ICONS
- fonts: Google Fonts only (`<link>` with preconnect or `@import`); `--font-display: 'Chakra Petch', 'Eurostile', 'Century Gothic', sans-serif` (or `'Michroma'` squared sci-fi display); `--font-base: 'Poppins', 'Avenir Next', 'Century Gothic', system-ui, sans-serif` (or `'Questrial'` geometric sans); chrome lettering via multi-stop silver gradient (`#f8fafc` -> `#cbd5e1` -> `#94a3b8` -> `#e2e8f0`) with `background-clip: text`, soft glow, and solid-color fallback (darker steel in light mode)
- scale: `--text-*` scale with fluid `clamp()` sizing
- icons: Google Material Symbols only (`rocket_launch`, `auto_awesome`, `bolt`, `flare`, `check_circle`, `star`, `arrow_forward`, `menu`, `close`)

## COMPONENT OVERRIDES
- btn: `--radius-pill`; display font; `.btn--primary` layers `--airbrush-glow` over orange-to-pink gradient, borderless, `#1a0f2e` text, weight 800; hover `translateY(-2px)` with glow shift; focus ring in `--chrome` or `--secondary`; `.btn-danger` distinct in both themes if destructive action exists
- card: `--bg-secondary` / `--bg-elevated`; `1px solid var(--border-default)`; `--radius-lg`; colored glow `--shadow-md`; signature `--airbrush-glow` overlay; hover `translateY(-2px)` with glow shift
- other: `.badge` pill kicker/tag; `.input` focus `box-shadow: 0 0 0 3px rgba(255,46,136,0.3)`; section dividers as 2px glowing laser lines `linear-gradient(90deg, var(--primary), var(--secondary))` with `aria-hidden="true"`

## SECTIONS
- header: persistent floating pill `.nav` with `--airbrush-glow`; display-font wordmark (chrome or gradient text); anchor links (Features, How It Works, Testimonials, Pricing, FAQ) with hover laser-underline; Material Symbol theme toggle (`aria-pressed`, "Switch to dark theme"/"Switch to light theme"); `.btn--primary` "Get Started"; mobile `menu` icon dropdown at `--z-dropdown`
- hero: full-viewport; layered `--bg-image` + pure-CSS artwork (setting sun radial-gradient arc, horizon laser line, scattered starfield dots via gradients/box-shadows); `.badge` kicker; chrome or primary-to-accent gradient display headline; `--text-secondary` subcopy; `.btn--primary` (`rocket_launch`) + `.btn--ghost` (`arrow_forward`); scroll cue
- features: 3 `.card`s in responsive grid (1-col mobile); gradient Material Symbol icon chip, title, 2-3 lines copy
- how_it_works: 3 numbered steps connected on desktop by glowing gradient laser line (vertical stack on mobile); chrome-gradient number badge, heading, copy, optional reduced-motion-safe scroll reveal
- testimonials: 3 quote `.card`s; CSS gradient avatar circles with initials (no photos); italic quote, author name, role; 5-star row using Material Symbol `star` with group `aria-label`
- pricing: 3 tiers + monthly/yearly segmented toggle (`aria-pressed` or radiogroup, `aria-live="polite"` price transition); middle tier featured (scaled up, chrome gradient border, `--airbrush-glow` surface, `.badge` "MOST POPULAR", `.btn--primary` CTA); tiers show name, price, `check_circle` list, CTA; equal-height `align-items: stretch` allowed via CSS comment; verify featured tier contrast in both themes
- faq: 5-6 Q&A accordion items with rotating Material Symbol chevron and smooth CSS height/opacity transition
- cta: high-impact panel with `--airbrush-glow` over primary-to-accent gradient or elevated surface + `--shadow-lg`; headline, copy, email-capture form with `.btn--primary` submit and inline `aria-live` status
- footer: multi-column secondary links (Product, Company, Resources, Legal); social links via Material Symbols with `aria-label`; brand wordmark; copyright with dynamic JS year

## DO / DONT
- do: repeat `--airbrush-glow` consistently on nav, cards, featured tier, and primary buttons; render all sci-fi artwork (sun arcs, laser lines, starfields, chrome lettering) in pure CSS; verify AA contrast across dark-native and warm-cream light themes
- dont: use neutral gray shadows; use `#ffffff` pure white in light mode; use raster images, external image assets, inline SVGs, local icon files, or lorem ipsum; invent unrequested modals
