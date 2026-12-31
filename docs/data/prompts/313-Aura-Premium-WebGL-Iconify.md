# THEME: Aura Premium WebGL & Iconify
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Luxury & Editorial; Premium, Animated, Interactive, Cinematic; 2025-2026 deep-black luxury UI; dark-only (light palette, toggle, and `localStorage` persistence waived)
- brand: "Aura" premium SaaS; confident luxury-editorial English copy; real coherent marketing copy, zero lorem ipsum

## TOKENS
- light: none (dark-only build)
- dark: `--primary: #3B82F6` (Electric Blue); `--secondary: #8B5CF6` (Neon Violet); `--bg-primary: #0A0A0A` (Deep Black, body bg); `--bg-secondary: #1A1A2E` (Dark Slate, card surface); `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.64)`; `--accent-amber: #F59E0B`; `--text-success: #10B981`; `--border-success: #10B981`; `--accent-rose: #EC4899`; `--text-error: #EF4444`; `--border-error: #EF4444`; `--border-default: rgba(255,255,255,0.08)`; pair dark surfaces with light text (>=4.5:1 body, >=3:1 large)
- shape: `--radius-sm: 8px`; `--radius-md: 14px`; `--radius-lg: 24px`; `--radius-pill: 999px`; `--shadow-sm` / `--shadow-md` (dark-theme glows); `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`; `--z-canvas: -1`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.22, 1, 0.36, 1)`; `@property --angle` for `.border-beam` (3s linear infinite); `.sonar` `@keyframes sonar-pulse` (`scale(1) opacity:0.8 -> scale(2.5) opacity:0`, 2s ease-out infinite); `.marquee` (`marquee-scroll` 30s linear infinite)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (400-800) bound to `--font-base`, fallback `system-ui, sans-serif`
- scale: fluid `clamp()` sizing; headings weight 700-800 with `letter-spacing: -0.05em` (`tracking-tighter`); `.section-number`: `5rem`, weight 800, `opacity: 0.08`, `position: absolute; top: 0; left: 2rem`
- icons: `<iconify-icon>` CDN (overrides Material Symbols default, base `24px`); **Solar Duotone Bold** (UI icons), **Solar Linear** (logo mark), **Simple Icons** (company & social logos); zero raw inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: pill (`--radius-pill`); `.btn--primary` gradient `#3B82F6 -> #8B5CF6` white text; `.btn--ghost` transparent with 1px `--border-default`; `.btn--danger` rose/red in dark theme; hover activates 1px `.border-beam` conic animation (`conic-gradient(from var(--angle), transparent 70%, #3B82F6, #8B5CF6, transparent 100%)`, `inset: -1px`, `background-clip: padding-box`, `z-index: -1`) + brightness/shadow shift
- card: `--bg-secondary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + shadow lift + `.flashlight-card` cursor-tracked glow (`radial-gradient(circle at var(--mouse-x) var(--mouse-y), rgba(59,130,246,0.15), transparent 50%)`, rAF-throttled `mousemove`) on both background and gradient border
- other: fixed WebGL `canvas` (`top: 0; left: 0; z-index: -1`, optional `three.js`, `aria-hidden`) for ambient scene + 4-column vertical clip slide-down image reveals with scroll-velocity motion blur trails snapping to alignment at rest (CSS `clip-path`/`transform` fallback); `.sonar` rings; `.vertical-text` (`writing-mode: vertical-rl`, staggered letter-by-letter clip slide-down, `aria-hidden`); 1px vertical gradient divider lines (`white -> transparent`, `aria-hidden`)

## SECTIONS
- header: sticky; Solar Linear icon + "Aura" wordmark (`tracking-tighter`, 800); links (Features, How It Works, Testimonials, Pricing, FAQ); pill CTA "Get Started" (`.border-beam` hover); scroll adds `backdrop-blur` + bottom border; mobile hamburger slide-down panel
- hero: full viewport over WebGL `canvas`; `.sonar` dot eyebrow badge; `h1` (`tracking-tighter`) with `#3B82F6 -> #8B5CF6` gradient text span; subcopy; dual pill CTAs (primary gradient + ghost); 4-column WebGL clip slide-down hero visual; `.vertical-text` edge label; `.sonar` scroll indicator; staggered IntersectionObserver entrance
- extra: Logo Marquee (after hero) - "Trusted by" heading + 11 Simple Icons (`simple-icons:nasa, spacex, uber, visa, grab, bose, discover, dji, nikon, craftsman, sony`) at `64x64`, white low-opacity (100% on hover), `.marquee` 30s loop with horizontal alpha mask (`mask-image` + `-webkit-mask-image`: `transparent -> black 10%-90% -> transparent`), duplicated `aria-hidden="true"` track
- features: `.section-number` "01", vertical gradient line, heading + subcopy; 3 `.card` items (Solar Duotone Bold icon, title, desc); `.flashlight-card` hover + staggered scroll/blur reveal
- how_it_works: `.section-number` "02"; 3 steps (`01`/`02`/`03`) linked by 1px vertical gradient line, each with step number, Solar Duotone Bold icon, title, desc; staggered reveal
- testimonials: `.section-number` "03"; 3 `.card` items with real public portrait photos (e.g., Unsplash/pravatar, descriptive `alt`, no letter avatars) revealed via 4-column clip slide-down, 5 `--accent-amber` star icons, quote, name, role; `.flashlight-card` hover
- pricing: 3 tiers (e.g., Starter / Pro / Scale); middle tier highlighted with "Most Popular" `.sonar` dot badge + `#3B82F6 -> #8B5CF6` gradient border; price, `--text-success` emerald check feature list, pill CTA; `.flashlight-card` hover
- faq: 5-6 item accordion (`<button>` triggers, `aria-expanded`, `aria-controls`), CSS grid-rows/height transition, rotating chevron
- cta: large gradient headline, subcopy, `.input-group` email capture (`--border-success` check vs `--border-error`, submit loading->`--text-success` state), `.sonar` decorations, `.border-beam` or `.flashlight-card` container
- footer: lettermark + tagline; 4 link columns (Product, Company, Resources, Legal); Simple Icons social links (X, GitHub, LinkedIn); bottom copyright bar

## DO / DONT
- do: use Tailwind via `@layer`/`@apply` compiled into `style.css` or clean token-driven CSS with BEM exclusively; apply `-webkit-mask-image` fallbacks for `.marquee`; rAF-throttle mousemove and use passive scroll listeners; disable marquee, sonar, beam rotation, blur, stagger, and WebGL motion under `prefers-reduced-motion` while keeping static content visible
- dont: mix utility classes and BEM; invent a light-mode palette or theme toggle; use raw inline SVGs, local icon files, or letter-avatar placeholders for testimonials
