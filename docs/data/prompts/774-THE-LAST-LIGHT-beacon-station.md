# THEME: THE LAST LIGHT - beacon station
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Glassmorphism, 2020s digital; lone beacon station guiding vessels through dark waters; translucent glass over animated glow field (pulsing beacon light, drifting fog, soft aur orbs); light = dawn haze over station; dark = night sea itself; effects: blur, glow, glass effect, gradients, hover effects
- brand: THE LAST LIGHT - beacon station, lighthouse/monitoring-station narrative ("Keep your signal alive", "The last light never sleeps"); English copy; CSS gradient circle avatars w/ initials; no external images or SVGs

## TOKENS
- light: default (`:root`); palette `#040814`, `#081226`, `#0a1a30`, `#d8e2f0`, `#e8eef8`, `#6a82a8`; `--primary:#0a1a30` (pairs w/ `#e8eef8` text); `--secondary:#6a82a8`; `--bg-primary:#e8eef8` (never `#ffffff`, use `#fefefe` max); `--bg-secondary:#d8e2f0`; `--text-primary:#081226`; `--text-secondary:#3e5a7a` (darkened `#6a82a8` for 4.5:1); `--text-success:#146c43`; `--text-error:#b3261e`; `--border-default:rgba(8,18,38,0.12)`; `--border-error`/`--border-success` tinted; `--glass-bg:rgba(255,255,255,0.42)`; `--glass-border:rgba(255,255,255,0.65)`; `--glow-soft:rgba(106,130,168,0.35)`
- dark: `@media (prefers-color-scheme: dark)` + `.dark` on `<html>`; `--primary:#d8e2f0` (pairs w/ `#081226` text); `--secondary:#6a82a8`; `--bg-primary:#040814`; `--bg-secondary:#081226` (`#0a1a30` deeper panels); `--text-primary:#e8eef8`; `--text-secondary:#a9bfd9`; `--text-success:#5bc98a`; `--text-error:#ff9b93`; `--border-default:rgba(216,226,240,0.16)`; `--glass-bg:rgba(10,26,48,0.45)`; `--glass-border:rgba(216,226,240,0.18)`; intensified glow tokens
- shape: `--radius-sm:8px`; `--radius-md:14px`; `--radius-lg:24px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap:1.25rem`; `--z-dropdown:1000`; `--z-modal:1100`; `--z-toast:1200`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `prefers-reduced-motion` disables drift/sweep/scale, keeps opacity fades

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Space Grotesk'` (headings); `--font-base:'Inter'` (body)
- scale: fluid `clamp()`; Hero `h1` uses gradient `background-clip: text`
- icons: Material Symbols Outlined (`star` filled via `font-variation-settings: 'FILL' 1`); glyphs: `flare`, `radar`, `waves`, `bolt`, `shield`, `check`, `close`, `menu`, `expand_more`, `star`, `arrow_upward`, `light_mode`, `dark_mode`

## COMPONENT OVERRIDES
- btn: `.btn-primary` (solid beacon fill + glow shadow), `.btn-glass` (translucent + `backdrop-filter`), `.btn-ghost`, `.btn-danger`; active `scale(0.97)`
- card: `.glass-card` (`--glass-bg`, `backdrop-filter: blur(16px) saturate(160%)`, `@supports` solid rgba fallback, `--glass-border`, `--radius-lg`, `--shadow-sm`); hover `translateY(-4px)` + intensified glow shadow; `focus-within` border highlight
- other: Flexbox layout (`align-items:center` default; card rows `align-items:stretch`); BEM naming (`.btn-primary`, `.btn-glass`, `.glass-card`, `.section-shell`, `.nav-link`, `.badge`); mobile nav uses full-screen glass overlay modal pattern; IntersectionObserver staggered entrance reveal

## SECTIONS
- header: fixed glass bar (`backdrop-filter`); glowing `flare` icon + "THE LAST LIGHT" wordmark; links Features, How It Works, Testimonials, Pricing, FAQ (hover glow underline); theme toggle (`light_mode`/`dark_mode`); primary CTA; mobile `menu` opens full-screen glass overlay (`role="dialog"`, `aria-modal`, focus trap)
- hero: near-full-viewport flex col centered; glass status pill w/ pulsing dot; gradient `background-clip: text` `h1`; subheadline; `.btn-primary` + `.btn-glass`; animated beacon visual (central pulsing glow orb + expanding ripple rings + rotating conic-gradient beam sweep behind glass); floating glass stat chips; scroll cue (`expand_more` to `#features`); staggered reveal
- features: eyebrow, `h2`, lede; 3 equal `.glass-card`s w/ icon badges (`radar`, `bolt`, `shield`), title, desc, hover lift + glow, scroll-reveal stagger
- how_it_works: 3 numbered steps (01-03) joined by glowing dashed CSS pseudo-element gradient connector (vertical mobile); glass step circles w/ icons, titles, copy
- testimonials: 3 glass quote cards: `format_quote`, quote, gradient-circle initials avatar, name + role, 5 filled `star` icons
- pricing: 3 tiers: Harbor (free), Beacon (pro, highlighted "Most Popular" glass badge, stronger glow border, elevated scale, primary CTA), Lighthouse (enterprise, `.btn-glass` CTA); price, blurb, `check` list; optional monthly/annual toggle (`aria-pressed` + `aria-live` price region)
- faq: 4-6 accordion items (44px min button, `expand_more` rotation, smooth height/opacity transition)
- cta: large glass panel over intensified beacon pulse; `h2`, copy, inline email `.input-group` + submit button, reassurance ("No spam. Signal only.")
- footer: brand block (logo, tagline, social icon buttons w/ `aria-label`); 3 columns: Product (Features, Pricing, FAQ), Company (About, Careers, Contact), Support (Help Center, Privacy, Terms, Status); copyright + "Back to top" (`arrow_upward`); hover glow on links
- extra: Global Scene Layer (`position:fixed`, `aria-hidden`, `pointer-events:none`): gradient wash + 3-5 blurred radial glow orbs (`#6a82a8`/`#0a1a30`, keyframed drift) + subtle animated fog gradient

## DO / DONT
- do: add `scroll-margin-top` on anchored sections for fixed header; define `.btn-danger` distinctly in both modes; pair primary buttons (`#0a1a30`+`#e8eef8` light, `#d8e2f0`+`#081226` dark)
- dont: use `#ffffff` (use `#fefefe` max); use `alert()`/`confirm()`; mix naming conventions
