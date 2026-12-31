# THEME: SaaS Signature Gradient
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Dark-only AI/SaaS developer platform; `#0B0F1A` canvas with purple-blue-cyan mesh gradients, floating blurred orbs with pointer parallax, subtle 3-5% noise grain, frosted glassmorphism, neon glow, visual rhyme across shapes and gradients
- brand: Invent one fictional AI developer tool identity with cohesive English copy throughout; no lorem ipsum

## TOKENS
- light: NONE (dark-only theme; `prefers-color-scheme` never switches to light; omit theme toggle and localStorage theme persistence; keep tokens modular for future class override; `#fefefe` max if near-white ever introduced)
- dark: `--primary:#6C3AED` (Base Purple); `--secondary:#2563EB` (Deep Blue); `--primary-light:#A78BFA` (text-safe light purple); `--secondary-light:#60A5FA` (text-safe light blue); `--accent-cyan:#06B6D4`; `--accent-teal:#14B8A6`; `--bg-primary:#0B0F1A`; `--bg-secondary:#131A2B`; `--glass-bg:rgba(255,255,255,0.05)`; `--glass-border:rgba(255,255,255,0.10)`; `--text-primary:#F1F5F9`; `--text-secondary:#94A3B8`; `--text-success:#14B8A6`; `--text-error:#F87171`; `--border-default:rgba(255,255,255,0.10)`; `--border-error:rgba(248,113,113,0.50)`; `--border-success:rgba(20,184,166,0.50)`; `--gradient-primary:linear-gradient(135deg, #6C3AED 0%, #2563EB 100%)`; `--gradient-accent:linear-gradient(135deg, #06B6D4 0%, #14B8A6 100%)`; `--glow-purple:0 0 30px rgba(108,58,237,0.5)`; `--glow-cyan:0 0 30px rgba(6,182,212,0.3)`; `--text-glow:0 0 20px rgba(108,58,237,0.5)`
- shape: `--radius-sm:0.5rem`, `--radius-md:0.75rem`, `--radius-lg:1.5rem`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.35)`, `--shadow-md:0 8px 24px rgba(0,0,0,0.45)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100` (plus `--z-nav`, `--z-decorative`)
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.4, 0, 0.2, 1)`; `@keyframes float-orb` (`0%,100%{transform:translate(0,0)} 50%{transform:translate(30px,-20px)}`) 20s-40s staggered; rAF-throttled `pointermove` parallax on orb layer; `prefers-reduced-motion` freezes orbs and disables parallax and non-essential animations

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', 'Plus Jakarta Sans', sans-serif` (Plus Jakarta Sans headings, Inter body)
- scale: fluid sizing from 320px upward; strict `h1`-`h3` hierarchy
- icons: Google Material Symbols (Rounded) (`<span class="material-symbols-rounded">`); zero raw inline SVGs (exception: `feTurbulence` `baseFrequency="0.65"` SVG noise data-URI inside CSS `background-image` at 3-5% opacity)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-primary`, white text, `--glow-cyan`), `.btn--secondary` (`--glass-bg` + `--glass-border`), `.btn--danger` (visually distinct red treatment); hover intensifies brightness and glow
- card: frosted glass (`--glass-bg`, `backdrop-filter:blur(20px)` + `-webkit-backdrop-filter`, 1px `--glass-border`, `--radius-lg`); hover `translateY(-2px)` + glow shift
- other: fixed `pointer-events:none` `aria-hidden` backdrop layer below content with purple-blue mesh (`radial-gradient` at `20% 50%` `rgba(108,58,237,0.3)` and `80% 20%` `rgba(37,99,235,0.2)`), 3-5 blurred radial-gradient orbs (300-600px, `blur(80px)` / 60-100px, `mask-image:radial-gradient(circle,black 40%,transparent 70%)` + `-webkit-`), and 3-5% `feTurbulence` noise overlay; CSS-only logo mark (gradient orb/rounded shape or Material Symbol in gradient container); glass toast at `--z-toast` inside `aria-live`; modal with blurred backdrop opened by Final CTA and pricing buttons; Tailwind CSS CDN for layout utilities + BEM components in `style.css`/`@layer components`

## SECTIONS
- header: fixed glass navbar, CSS gradient logo + wordmark, anchor links, CTA, mobile `aria-expanded` Material Symbol hamburger menu; skip-to-content link
- hero: badge pill, H1 with `--gradient-primary` `background-clip:text` keyword + `--text-glow`, subheadline, primary "Start free trial" (opens modal) + glass secondary "See how it works" (smooth scroll), social-proof row, CSS-only glassmorphism product mockup panel (bars, mini-cards)
- features: 3 glass cards with Material Symbol inside gradient-tinted rounded container, H3, description
- how_it_works: 3 steps with gradient numerals (`01`/`02`/`03`), icon, title, text, curved gradient desktop connector line (visual rhyme)
- testimonials: 3 glass cards with quote, 5 Material Symbol stars, CSS gradient circle initials avatar, name, role
- pricing: 3 tiers (Starter, Pro, Enterprise), monthly/yearly billing toggle (`aria-pressed`, `aria-live` animated price updates), middle tier featured ("Most popular" badge, gradient border, glow, slight elevation), `check` lists, per-tier modal CTAs
- faq: 5-6 Q&As in keyboard-operable accordion with rotating chevron Material Symbol
- cta: full-width glass panel with gradient border + glow, headline, subcopy, primary CTA opening modal
- footer: logo + tagline, secondary link columns (Product, Company, Resources, Legal; `href="#"` allowed with full hover/focus states), newsletter form with toast feedback, Material Symbol social icons, copyright bar

## DO / DONT
- do: use `--primary-light`/`--secondary-light` for readable colored text on `#0B0F1A`; maintain visual rhyme across logo, buttons, corners, icon containers, and connectors
- dont: add a light mode or theme toggle; use `--primary` or `--secondary` for readable text on dark bg; use inline `<svg>` markup or external image files
