# THEME: 70s Psychedelic Flower Power
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Playful, whimsical, educational 1970s psychedelic retro; groovy, wavy, colorful, hippie flat-vector feel (solid fills, hard offset shadows, zero photorealism or glossy gradients).
- brand: One coherent fictional English educational product (e.g. "Flower Power Academy", online courses on 70s art, music, and culture); zero real brand trademarks or logos.

## TOKENS
- light: Default "Sunshine Commune"; `--bg-primary:#FFF9C4` (butter yellow); `--bg-secondary:#fefefe`; `--text-primary:#2A0A4A` (deep purple); `--text-secondary:rgba(42,10,74,0.75)`; `--primary:#FF6E40` (Sunset Orange: CTAs, borders, highlights); `--secondary:#9C27B0` (Purple Haze: fills, focus rings, hard shadows); `--accent-green:#69F0AE` (Groovy Green, decorative only in light mode); `--accent-yellow:#FFD740` (Sunshine Yellow: badges, fills, rainbow strips); `--text-success:#1B5E20`; `--text-error:#B71C1C`; `--border-default:rgba(42,10,74,0.2)`; `--border-success:#1B5E20`; `--border-error:#B71C1C`.
- dark: Mandatory "Midnight Haze" override despite source listing dark mode "No" (`.dark`, `.light` override, `@media (prefers-color-scheme: dark)`); `--bg-primary:#1A0B2E` (midnight purple); `--bg-secondary:#2A1244`; `--text-primary:#FFF9C4`; `--text-secondary:rgba(255,249,196,0.75)`; `--primary:#FF6E40`; `--secondary:#CE93D8` (lightened Purple Haze for text/borders; keep `#9C27B0` for fills); `--accent-green:#69F0AE` (valid as success text here); `--accent-yellow:#FFD740`; `--text-success:#69F0AE`; `--text-error:#FF8A80`; `--border-default:rgba(255,249,196,0.25)`; `--border-success:#69F0AE`; `--border-error:#FF8A80`.
- shape: `--radius-sm:8px`; `--radius-md:18px`; `--radius-lg:32px`; `--radius-blob:50% 20% / 10% 40%` (vary corner values per card for handmade feel); `--border-groovy:5px solid var(--primary)`; `--shadow-sm`; `--shadow-md:6px 6px 0 var(--secondary)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`.
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.68,-0.55,0.27,1.55)` (groovy overshoot); slow-floating daisies and gentle wavy hover wiggles; disable floats, shimmer, spinners, and tilts under `prefers-reduced-motion` (opacity-only fallbacks).

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Chewy',cursive` (logo, all headings, buttons; display-only); `--font-base:'Quicksand',sans-serif` (weights 400-700, body copy). Google Fonts `<link>` only.
- scale: Fluid `clamp()` sizing; strict `h1 -> h2 -> h3` hierarchy.
- icons: Google Material Symbols Rounded (`FILL 1`) via Google Fonts; glyphs: `filter_vintage`, `local_florist`, `emoji_nature`, `wb_sunny`, `self_improvement`, `favorite`, `star`, `check_circle`, `celebration`, `music_note`, `mail`, `arrow_forward`, `expand_more`, `light_mode`, `dark_mode`, `menu`, `close`.

## COMPONENT OVERRIDES
- btn: Chewy label; blob radius; optional `--border-groovy`; `.btn--primary` (`#FF6E40` fill, `#2A0A4A` text), `.btn--secondary` (purple fill, light text), `.btn--ghost` (transparent, groovy border), `.btn--danger` (distinct in both themes); hover adds playful `rotate(-1deg)` tilt + shadow shift; focus ring via `box-shadow` using `--secondary`.
- card: `--bg-secondary` surface, `--border-default`, hard `--shadow-md`, varied `--radius-blob`; hover `translateY(-2px)` + growing hard shadow; `.card--featured` adds rainbow border + slight scale; `.card--skeleton` shimmer; `.empty-state` fallback.
- other: Wavy rainbow borders/dividers via `repeating-linear-gradient` strips (orange -> yellow -> green -> purple) and scalloped edges via `radial-gradient`/pseudo-elements; CSS-drawn daisies (box-shadow petal trick), mushrooms, peace motifs; optional `repeating-radial-gradient` dot/flower background texture; consistent BEM naming (`.hero__title`, `.nav__toggle`, `.faq__summary`); `.toast` at `--z-toast`; modal animated with `--ease-standard` scale+fade.

## SECTIONS
- header: Sticky; Chewy wordmark, anchor links (Features, How It Works, Pricing, FAQ), `light_mode`/`dark_mode` theme toggle, CTA button; mobile hamburger dropdown at `--z-dropdown` (`Esc` and link-click close).
- hero: Eyebrow badge, `h1`, subcopy, primary + secondary CTA, CSS flower-field decoration, wavy bottom divider, optional slow-floating daisies.
- features: 3 cards with Material Symbol icon, title, 2-3 sentence description.
- how_it_works: 3 numbered steps (01/02/03) joined by wavy dashed CSS connector; vertical stack on mobile.
- testimonials: 3 cards: quote, Material `star` rating (`aria-label="Rated 5 out of 5 stars"`), initials in groovy gradient circle (no external images), name + role.
- pricing: 3 tiers; middle `.card--featured` with rainbow border, "Most Groovy" badge, slight scale; features with `check_circle`; CTA enters loading state on click then triggers toast.
- faq: 5-6 items (`<details>/<summary>` or `button` + `aria-expanded`) with rotating `expand_more` chevron.
- cta: Rainbow-bordered newsletter banner with regex-validated email `.input-group` (icon + text + border feedback); success triggers button success state + modal and/or toast.
- footer: Brand blurb, secondary link groups (About, Resources, Legal), text or generic Material social links (no brand logos), visually distinct destructive "Unsubscribe" link in both themes, copyright, back-to-top link.

## DO / DONT
- do: Enforce contrast pairing in both themes; use `#fefefe` for near-white; deliver "Midnight Haze" dark mode with equal polish; write original groovy English copy.
- dont: Never use `#ffffff`; never use `--accent-green` (`#69F0AE`) for text on light backgrounds; never set body copy in Chewy; never use inline SVGs, external images, brand social logos, emoji-as-icons, or lorem ipsum.
