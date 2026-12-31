# THEME: High-Contrast Tech
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark-first, precise, high-contrast, conversion-focused 2020s SaaS dashboard / product UI aesthetic
- brand: coherent fictional SaaS product (e.g. real-time performance analytics platform); English conversion-focused copy

## TOKENS
- light: `--primary:#00CEC9` (Cyan Neon: actions, notifications, cues); `--secondary:#0984E3` (Electric Blue: hierarchy, secondary nav, info); `--bg-primary:#F5F6FA` (Cloud White); `--bg-secondary:#fefefe` (never `#ffffff`); `--text-primary:#1E272E`; `--text-secondary:rgba(30,39,46,0.68)`; `--border-default:rgba(30,39,46,0.12)`; `--text-success`, `--text-error`, `--border-error`, `--border-success`; reduce cyan glow intensity in light mode
- dark: native default (`.dark` + `@media (prefers-color-scheme:dark)`, first-visit fallback: saved -> OS -> dark); `--bg-primary:#1E272E` (Night Black); `--bg-secondary:#26333C`; `--text-primary:#F5F6FA` (Cloud White); `--text-secondary:rgba(245,246,250,0.68)`; `--border-default:rgba(245,246,250,0.12)`; `--primary:#00CEC9`; `--secondary:#0984E3`; signature elevation `box-shadow:0 0 0 1px rgba(0,206,201,0.15), 0 8px 24px rgba(0,0,0,0.35)` (1px cyan ring technical border on cards, hero mockup, panels)
- shape: `--radius-sm:6px`; `--radius-md:10px`; `--radius-lg:16px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:180ms`; `--transition-normal:220ms`; `--ease-standard:ease`; transition specific properties (`color`, `background-color`, `border-color`, `box-shadow`, `transform`)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-heading:'Space Grotesk'`, `--font-base:'Inter'`, `--font-mono:'JetBrains Mono'` (eyebrow labels, stats, prices, data accents)
- scale: fluid `clamp()` sizing; uppercase mono cyan eyebrows
- icons: Google Material Symbols (Outlined) ligatures (`bolt`, `check_circle`, `arrow_forward`, `star`, `menu`, `close`, `progress`, sun/moon toggle); text labels for missing social/brand logos

## COMPONENT OVERRIDES
- btn: `--radius-md`; `.btn--primary` `#00CEC9` bg + `#1E272E` text + `box-shadow:0 0 0 1px rgba(0,206,201,0.15)`; `.btn--secondary` `#0984E3` bg + white text >=16px semibold or 1px `#0984E3` outline; `.btn--ghost` transparent + `--border-default` + `--text-primary`; `.btn--danger` distinct in both modes; hover brightness/shadow shift + intensified cyan ring; active `scale(0.97)`; `.is-loading` CSS spinner or rotating `progress` icon
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `0 0 0 1px rgba(0,206,201,0.35)` glow; `.skeleton` shimmer; empty state with Material Symbol + guidance
- other: `.input-group` cyan focus outline ring, valid (`--border-success` + check icon), invalid (`--border-error`, red text, error icon); `.faq-item` `grid-template-rows:0fr->1fr` or `max-height` at `--transition-normal`, 180deg rotating chevron, single-open recommended; Tailwind CSS (`@layer`/`@apply`) or token-mapped CSS

## SECTIONS
- header: sticky (`--z-dropdown`, scroll-toggled border/shadow); wordmark + Material Symbol; links (Features, How It Works, Pricing, FAQ); sun/moon theme toggle (`aria-label:"Switch to light theme"/"Switch to dark theme"`); primary "Get Started" `.btn`; mobile `menu`/`close` flex-column panel
- hero: mono cyan uppercase eyebrow, H1, subhead, `.btn--primary` "Start Free Trial" + `.btn--ghost` "See How It Works" + arrow icon; CSS-built dashboard mockup (stat cards, flex/gradient bar chart) on Night Black depth panel with technical borders & controlled cyan glow (no external images); trust row ("Trusted by 4,000+ teams" + mono stats)
- features: eyebrow + H2 + supporting line; 3->1 col `.card` grid; Material Symbol in bordered icon tile, H3, description
- how_it_works: 3 steps numbered `01 / 02 / 03` in mono Cyan Neon numerals linked by thin technical line (horizontal desktop, vertical/hidden mobile); icon, H3, description
- testimonials: 3 `.card`s with quote, 5 `star` icons (`aria-label:"Rated 5 out of 5"`), CSS initials circle avatar (`#0984E3` bg, white text), name, role
- pricing: 3 `.card--pricing` tiers; middle `.card--featured` with Cyan Neon border, "Most Popular" badge, elevated shadow; mono price, short desc, cyan `check_circle` list, `.btn--primary` (featured) / `.btn--secondary` or ghost (others)
- faq: 5-6 Q&As in bordered container or stacked `.faq-item` cards
- cta: full-width band on Night Black depth panel (dark) / Electric Blue-tinted panel (light) with controlled glow; H2, supporting line, email `.input-group` + `.btn--primary`
- footer: wordmark + 1-line tagline; 3-4 link cols (Product, Company, Resources, Legal); dynamic year copyright; optional "Back to top" link

## DO / DONT
- do: enforce 60/30/10 budget (60% Night Black/Cloud White surfaces, 30% Cloud White text + Electric Blue structure, 10% Cyan Neon strictly for primary actions/notifications/cues); always pair Cyan Neon bg with Night Black text; nudge token lightness keeping hue if any pair fails AA
- dont: never exceed 10% neon budget; never use `#ffffff` in light mode (`#fefefe` max); never use `#0984E3` for small body text on Night Black; never use `transition:all`
