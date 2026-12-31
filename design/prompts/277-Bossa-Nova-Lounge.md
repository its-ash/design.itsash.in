# THEME: Bossa Nova Lounge
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Cultural & Heritage; Bossa Nova Era (1958-1970) reimagined; elegant, musical, warm, sophisticated, mid-century modern, Copacabana sunset, acoustic vinyl warmth, sheet-music rhythm
- brand: Bossa Nova Lounge; English copy throughout (Portuguese cultural terms like "bossa nova", "saudade", song/artist references allowed as flavor); warm evocative register

## TOKENS
- light: `--primary:#D4A574` (Warm Gold); `--secondary:#E8735A` (Coral Sunset); `--bg-primary:#FFF8E7` (Soft Cream; never `#ffffff`, `#fefefe` if near-white needed); `--bg-secondary:#FAEED9`; `--text-primary:#3C2415` (Coffee Brown); `--text-secondary:#6B5442`; `--text-success:#5A6A2E` (AA Olive); `--text-error:#B5432E` (AA Coral); `--border-default:rgba(60,36,21,0.15)`; `--border-error`, `--border-success`; supporting: Night Blue `#1B2838`, Ocean Blue `#2E6B8A`, Antique Rose `#C9A0A0`, Olive Green `#6B7B3A`; `--gradient-sunset:linear-gradient(135deg,#1B2838,#2E6B8A,#D4A574)`; pair Soft Cream <-> Coffee Brown
- dark: `@media (prefers-color-scheme:dark)` + `html.dark`; `--bg-primary:#1B2838`; `--bg-secondary:#16222F`; `--text-primary:#FFF8E7`; `--text-secondary:#C4BBA4`; `--primary:#DDB27E`; `--text-error:#F08A6E`; `--text-success:#A8BC7A`; `--border-default:rgba(255,248,231,0.15)`; adjusted shadows; pair Night Blue <-> Soft Cream
- shape: `--radius-sm:8px`; `--radius-md:18px`; `--radius-lg:28px`; `--radius-pill:999px`; `--shadow-sm:0 4px 16px rgba(27,40,56,0.15)`; `--shadow-md:0 8px 32px rgba(27,40,56,0.3)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; container `~1200px`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; floating notes `animation:float 6s ease-in-out infinite` with staggered `animation-delay`; vinyl slow hover rotation; `prefers-reduced-motion` disables floating notes, spins, smooth scrolling

## TYPOGRAPHY & ICONS
- fonts: `--font-heading:'Cormorant Garamond','Playfair Display',serif` (400,500,600,700 + italics); `--font-base:'Lato',sans-serif` (300,400,700)
- scale: fluid `clamp()` serif headings with `letter-spacing:0.1em`; Lato 700 buttons
- icons: Google Material Symbols Outlined (`'FILL' 0, 'wght' 300`); glyphs: `dark_mode`, `light_mode`, `music_note`, `music_note_2`, `menu`, `library_music`, `history_edu`, `graphic_eq`, `star`, `check_circle`, `error`, `expand_more`

## COMPONENT OVERRIDES
- btn: pill radius; `.btn--primary` Warm Gold bg + Coffee Brown text; `.btn--secondary` transparent + Warm Gold border + gold text (Soft Cream text on dark); `.btn--danger` distinct in both themes; `--primary` box-shadow focus ring
- card: `--bg-secondary` (or glass `backdrop-filter:blur(10px)` over gradients), `--radius-lg`, `--shadow-sm` -> `--shadow-md` on hover; Warm Gold `focus-within` border; subtle wood `repeating-linear-gradient` on featured pricing card
- other: alternating cream/night-blue sheet-music sections with thin `--border-default` staff-line dividers and CSS pseudo-element/`border-radius` curved sound-wave transitions; optional Hero "Preview the Sound" modal; newsletter `.input-group` valid (`check_circle` + Olive Green) / invalid (`error` + `--text-error`)

## SECTIONS
- header: sticky glass (`backdrop-filter:blur(10px)`); wordmark + `music_note`; section anchor links; theme toggle (`dark_mode`/`light_mode`); "Join the Lounge" primary CTA; mobile `menu` dropdown
- hero: full-viewport `--gradient-sunset` bg; `#FFF8E7` text; 3-5 drifting `music_note`/`music_note_2` (`aria-hidden="true"`); CSS-drawn vinyl (`border-radius:50%`, concentric `repeating-radial-gradient` grooves, hover spin); eyebrow ("Est. Rio de Janeiro · 1958"), H1, subcopy; "Start Listening" (primary) + "Our Story" (secondary outline); curved wave bottom divider
- features: heading + intro; 3 `.card`s: `library_music` (curated classics), `history_edu` (1958-1970 artist heritage), `graphic_eq` (vinyl-warm remastered sound)
- how_it_works: 3 steps with circular (`50%`) Warm Gold numbered badges connected by subtle wave/staff line, icon, title, copy (vertical on mobile)
- testimonials: 3 `.card`s; circular initial-token avatars tinted Antique Rose / Olive / Warm Gold; italic serif quote; `star` rating (`aria-label`); name + role/city
- pricing: 3 tiers: "Listener" (free), "Aficionado" (featured: scaled up, Warm Gold border, "Most Popular" badge, wood-texture accent, `.btn--primary`), "Collector" (premium); `check_circle` lists; others `.btn--secondary`; mobile single-column with featured first
- faq: 5-6 items (offering, subscription, cancellation, devices, audio quality); rotating `expand_more` (`180deg`), `role="region"` panels
- cta: full-width `--gradient-sunset` band with floating notes; headline + copy; newsletter `.input-group` + "Join the Lounge" submit (`aria-live` states)
- footer: Night Blue surface in both themes + Soft Cream text; brand + tagline; secondary link columns (About, Press, Contact, Privacy, Terms); Material Symbol social icons; dynamic copyright year; back-to-top link

## DO / DONT
- do: Tailwind CSS or custom CSS (`@layer`/`@apply`) mapped to tokens; CSS-drawn vinyl/waves/textures only; real English copy; default `align-items:center` on flex containers
- dont: `#ffffff` bg; raw inline SVGs, local icons, emoji icons, external images; inline CSS or `<script>` blocks; lorem ipsum
