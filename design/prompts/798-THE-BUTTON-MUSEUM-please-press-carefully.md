# THEME: THE BUTTON MUSEUM - please press carefully
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2020s Digital glassmorphism; frosted translucent surfaces over drifting blurred gradient orbs, subtle neumorphism, museum-plaque wit, tactile microinteractions
- brand: THE BUTTON MUSEUM ("please press carefully"); museum/plaque English copy with playful button-press humor and specimen labels; BEM naming (`.hero`, `.hero__exhibit`, `.hero__press-count`, `.glass-card`, `.glass-card__icon`, `.btn`, `.btn--primary`, `.btn--ghost`, `.btn--danger`, `.faq__item`, `.faq__answer`, `.pricing__tier`, `.pricing__badge`, `.footer__links`); Tailwind mapped to CSS vars

## TOKENS
- light: default on first visit (overrides OS preference); `--primary:#101014` (ink); `--secondary:#e8b84a` (museum gold); `--bg-primary:#f4f2ea` (gallery white); `--bg-secondary:#e8e8ee` (gallery gray); `--text-primary:#101014`; `--text-secondary:#8a8a96` (platinum); `--text-success:#2e7d4f` + `--border-success`; `--text-error:#c0392b` + `--border-error`; `--border-default:rgba(16,16,20,0.12)`; `--glass-bg:rgba(254,254,254,0.45)` (near-white `#fefefe`, never `#ffffff`); gold `#e8b84a` surfaces always carry `#101014` ink text
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` no-JS fallback; `--bg-primary:#101014` (ink); `--bg-secondary:#1c1c22` (onyx); `--text-primary:#e8e8ee` (gallery gray); `--text-secondary:#8a8a96` (platinum); `--border-default:rgba(232,232,238,0.14)`; `--glass-bg:rgba(28,28,34,0.45)`; brighter AA-compliant `--text-success`/`--border-success` & `--text-error`/`--border-error`; dark-adapted glows & neumorphic shadows; `#e8b84a` surfaces keep `#101014` text
- shape: `--radius-sm`, `--radius-md`, `--radius-lg` (glass cards); `--shadow-sm`, `--shadow-md`, `--spacing-gap`; `--glass-border` (1px translucent light/dark); `--glass-blur:16px`; `--glow-gold` (gold `box-shadow` glow); `--neumorphic-shadow` (dual soft shadow for step medallions & theme toggle); `--z-dropdown` (navbar), `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; keyframes for slow drifting background orbs, Exhibit Button gold glow pulse, tactile CSS press ripple, modal fade+scale, accordion expand & chevron rotate; `prefers-reduced-motion` disables drifts, pulses, and long transitions

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `"Space Grotesk"` (`--font-display`, headings/plaques) + `"Inter"` (`--font-base`, body)
- scale: fluid `clamp()` display/body sizing; subtle `text-shadow` permitted on hero headline
- icons: Google Material Symbols Rounded (`touch_app`, `bolt`, `waves`, `progress_activity`, quote, stars, checks, chevrons, close, social links); no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn--primary` ink glass with `--glow-gold`; `.btn--ghost` translucent outline glass; hover uses CSS `filter` brightness + intensified gold glow; active `scale(0.97)` + CSS-only press ripple/glow pulse; loading rotates Material `progress_activity`; disabled uses grayscale `filter`; hero Exhibit & Final CTA flash `--text-success` + icon on valid press; distinct `.btn--danger` in both modes
- card: `.glass-card` (`var(--glass-bg)`, `backdrop-filter:blur(var(--glass-blur))` with `@supports not` higher-opacity fallback, `1px solid var(--glass-border)`, `var(--radius-lg)`, `var(--shadow-md)`); hover `translateY(-2px)` + gold-tinted glow shift; focus-within brightens border; `.glass-card--empty` Material icon + 1-line guidance
- other: fixed blurred gradient orbs (gold, lavender, platinum tints) behind translucent glass; `.input-group` email capture with Material check/error icons; Admission Modal ("Your admission ticket") centered over blurred dark overlay at `var(--z-modal)`, confirm button loading -> ticket granted `aria-live` state; multi-card matrices use CSS Grid (`repeat(auto-fit, minmax(280px, 1fr))`) with centered flex card internals

## SECTIONS
- header: fixed blurred glass navbar (`var(--z-dropdown)`); logo "THE BUTTON MUSEUM"; anchor links (`Collection`, `Visit`, `Membership`, `FAQ`); visible neumorphic theme toggle (`aria-pressed`, `aria-label`, `localStorage`, default Light on first visit)
- hero: display headline "THE BUTTON MUSEUM", tagline "please press carefully", supporting sentence, CTAs "Enter the Museum" (primary) + "Browse the Wings" (ghost anchor); central glass vitrine `.hero__exhibit` housing gold-glowing pressable Exhibit Button with pulsing glow, tactile press feedback, and live `.hero__press-count` (`aria-live="polite"`) over drifting orbs
- features: "The Permanent Collection" (3 glass cards in CSS Grid): "The Vintage Click" (`touch_app`, tactile mechanical-era buttons), "The Neon Touch" (`bolt`, glow-reactive specimens), "The Ripple Effect" (`waves`, press-wave micro-interactions); Material icon in frosted badge, title, 2-3 sentence plaque copy, "Explore this wing" action
- how_it_works: "Your Visit, in Three Presses" (3 steps with connector line + numbered neumorphic medallions + glass cards): `01` "Take a ticket" (press admission button), `02` "Wander the wings" (hover, focus, press every exhibit), `03` "Leave your mark" (presses counted & celebrated)
- testimonials: "The Visitor Book" (3 glass quote cards): oversized quote icon, quote text, Material-icon avatar inside glass circle (no photos), name + playful role ("Interaction Archaeologist", "Pixel Curator", "Chief Pressing Officer"), 5 Material stars
- pricing: "Membership Tiers" (3 tiers): "Day Pass" (Free), "Curator's Circle" (featured: gold glow border + `.pricing__badge` "Most Pressed", CTA opens Admission Modal), "Lifetime Patron"; tier name, price, Material-check feature list, CTA
- faq: "Pressing Questions" (5-6 item accessible `.faq__item` accordion with rotating chevron): e.g., "Is it really safe to press the buttons?", "What happens if I press a button twice?", "Is the museum accessible?", "Do the exhibits work in the dark?", "Can I get a refund on a press?"
- cta: "One Last Button"; full-width glass panel, headline "The final button awaits.", short copy, email-capture `.input-group`, primary "Press for Admission" button opening Admission Modal
- footer: museum blurb, link groups (`Visit` / `About` / `Policies`, `.footer__links`), Material-icon social links, small print, copyright

## DO / DONT
- do: default first visit (no `localStorage`) to Light mode; pair `#e8b84a` gold surfaces with `#101014` ink text in both themes; keep drifting orbs behind translucent glass so `backdrop-filter` blur is visible; ship `@supports not (backdrop-filter: ...)` fallback; make every hover/focus/click/press visibly respond
- dont: never use pure `#ffffff` on light backgrounds (use `#f4f2ea`, `#e8e8ee`, `#fefefe`); never use photos for visitor avatars or raw inline SVGs/local icon files; never leave exhibits static or unstyled
