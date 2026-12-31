# THEME: Corporate Swiss Style (Estilo Suico Corporativo)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Corporate Precision, Minimalism & Swiss; functional, structured, reliable; modular math grids; 1px hairline borders over shadows; massive left-aligned display type; wide-tracked uppercase Swiss-red micro-labels; numeric indices (`01`/`02`/`03`); grayscale grid-aligned photography
- brand: `"Kern Consulting"` / `"Enterprise IT Advisory"`; CSS-built text wordmark (black `"Kern"` + small Swiss-red square glyph, no image file); real professional English copy; no lorem ipsum

## TOKENS
- light: default in `:root`; `--primary` `#E4002B` (Swiss Red fills/CTAs/accents, constant across themes with `#fefefe` text); `--primary-text` `#E4002B`; `--secondary` `#001F3F` (Navy featured surfaces/CTA band, constant across themes with `#fefefe` text); `--bg-primary` `#fefefe`; `--bg-secondary` `#F0F0F0`; `--text-primary` `#000000`; `--text-secondary` `#6C757D`; `--text-success`/`--border-success` `#006400`; `--text-error`/`--border-error` `#E4002B`; `--border-default` `#E0E0E0`; `--accent-gold` `#FFD700` (mustard badges/dark highlight only)
- dark: `.dark` class + `@media (prefers-color-scheme: dark)` (mandatory override of source no-dark-mode rule); `--bg-primary` `#0A0A0A`; `--bg-secondary` `#161616`; `--text-primary` `#F0F0F0`; `--text-secondary` `#A6A6A6`; `--border-default` `#2B2B2B`; `--primary-text` `#FF5C6C`; `--text-error`/`--border-error` `#FF6B7A`; `--text-success`/`--border-success` `#4ADE80`; navy CTA band and footer (`#0A0A0A` light / `--bg-secondary` dark) always carry light text
- shape: `--radius-sm` `0px`; `--radius-md` `2px`; `--radius-lg` `4px`; `--shadow-sm` `0 1px 2px rgba(0,0,0,0.06)` (dark `0 1px 2px rgba(0,0,0,0.4)`); `--shadow-md` `0 6px 16px rgba(0,0,0,0.10)` (dark `0 6px 16px rgba(0,0,0,0.5)`); `--spacing-gap` `1.5rem`; `--z-dropdown` `1000`, `--z-modal` `2000`, `--z-toast` `3000`
- motion: `--transition-fast` `150ms ease-out`; `--transition-normal` `300ms ease-in-out`; `--ease-standard` `ease-in-out`; IntersectionObserver grid reveals (`.is-visible`, staggered via CSS `nth-child` delays)

## TYPOGRAPHY & ICONS
- fonts: Inter (400, 500, 700, 900) bound to `--font-base` with `"Helvetica Neue", Arial, sans-serif` fallbacks (overriding source Helvetica Neue/Arial)
- scale: `.type-hierarchy` helpers: display `clamp(2.75rem, 6vw, 4.75rem)` / 900 / `1.05`; H2 `clamp(2rem, 4vw, 3rem)` / 800; eyebrow `0.75rem` uppercase, `0.12em` tracking, `--primary-text`; body `1rem` / `1.7` / `--text-secondary`
- icons: Google Material Symbols Outlined (axis configured via CSS class); text-only social links (`LinkedIn`, `X`, `GitHub`)

## COMPONENT OVERRIDES
- btn: `--radius-sm` (`0px`), weight 700; `.btn-primary` (red fill, `#fefefe` text), `.btn-secondary` (1px `--text-primary` border, transparent, inverts on hover), `.btn-light` (white fill, navy text), `.btn-danger` (distinct red in both themes); active `scale(0.97)`; `.is-loading` uses CSS spinner or animated `progress` icon
- card: `.card` (`--bg-primary`, 1px `--border-default`, `0px` radius; hover `translateY(-2px)` + `--shadow-md` + border darkens); `.skeleton` shimmer on photo containers until `load` adds `.is-loaded`
- other: Tailwind Play CDN for layout/structure only + `style.css` for all theming/dark mode; flat lowercase hyphen-delimited section-prefixed classes (`.site-header`, `.hero-title`, `.feature-card`, `.pricing-card`, `.faq-item`, `.input-group`, `.empty-state`) plus mandatory `.grid-layout`, `.type-hierarchy`, `.photo-aligned`; editorial flex columns use `align-items: flex-start`; CSS Grid permitted for hero split and card grids; Consultation Modal (`role="dialog"`, `aria-modal="true"`, opened by every "Book a Consultation" CTA, fields: Name, Work email, Company, Message, ~1.2s simulated async); update `<meta name="theme-color">` on toggle

## SECTIONS
- header: sticky (`border-bottom: 1px solid var(--border-default)`, `.is-scrolled` shadow); CSS wordmark left; nav (Features, How It Works, Testimonials, Pricing, FAQ); theme toggle; `.btn-primary` "Book a Consultation"; mobile dropdown (`--z-dropdown`)
- hero: modular split: left column (red eyebrow `"ENTERPRISE IT ADVISORY"`, massive left-aligned H1 e.g. `"Precision engineering for enterprise IT."`, subcopy <=60ch, `.btn-primary` + `.btn-secondary`, short thick red rule); right `.photo-aligned` grayscale seeded `picsum.photos` image (fixed `aspect-ratio`, `.skeleton`); bottom hairline-bordered 3-metric stats strip (e.g. `240+ enterprise projects`, `98% client retention`, `15 years of practice`, weight 900 numbers, uppercase `--text-secondary` labels)
- features: red section index header (`"01: Services"`), H2, 1-line lede; 3 `.card`s (3->1 grid) with red Material icon (`cloud`, `shield`, `analytics`), title (Cloud & Infrastructure Architecture / Cybersecurity & Compliance / Data & AI Strategy), 2-3 sentence copy, `"Learn more"` link with shifting arrow
- how_it_works: 3-column grid on `--bg-secondary`; giant outlined/gray `01`/`02`/`03` numerals, `Assess` / `Architect` / `Activate` titles, copy; horizontal hairline connector on desktop, vertical rule on mobile
- testimonials: 3 `.card`s with red `format_quote` icon, quote, hairline divider, 44px grayscale `picsum.photos` avatar, bold name + `--text-secondary` role/company (e.g. bank CTO, logistics VP Engineering, health-tech COO)
- pricing: 3 tiers (3->1 grid): Assessment (`$4,900` one-time), Advisory (`$9,500/month`, featured), Enterprise (`Custom`); featured uses `--secondary` navy fill, `#fefefe` text, `--accent-gold` `"MOST POPULAR"` badge with black text, slight scale/elevation; 5-item `check` icon list + CTA (`.btn-primary` featured, `.btn-secondary` others) + billing footnote
- faq: 6 realistic Q&As (`<button aria-expanded>` + `role="region"`, 180deg `expand_more`, `border-bottom` rules, single-open)
- cta: full-width `--secondary` navy band with subtle 10%-opacity white grid line texture, light text in both themes, H2 (`"Let's build with precision."`), subcopy, `.btn-light` `"Book a Consultation"` (opens modal), underlined `mailto:` link
- footer: dark surface (`#0A0A0A` light / `--bg-secondary` dark), light text; brand blurb + `"The Precision Brief"` newsletter `.input-group`; 3 columns (Company: About, Careers, Contact; Services: Cloud Architecture, Cybersecurity, Data & AI; Legal: Privacy Policy, Terms of Service); text-only social links (`LinkedIn`, `X`, `GitHub`); auto-updating copyright bar

## DO / DONT
- do: implement dark mode despite source exclusion; render `https://picsum.photos/seed/<seed>/<w>/<h>` photos grayscale with `.skeleton`; define and use `.grid-layout`, `.type-hierarchy`, `.photo-aligned`; update `<meta name="theme-color">` on toggle
- dont: use `#ffffff` (use `#fefefe`); mix BEM `__` notation into flat kebab-case classes; use Tailwind `dark:` utilities; use inline SVGs, local image/icon files, or emoji
