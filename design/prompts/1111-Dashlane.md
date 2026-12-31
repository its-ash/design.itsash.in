# THEME: VaultKey (Midnight Vault with Mint Keyholes)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: midnight vault with mint keyholes (`#200f0a` cocoa-black canvas, `#2b2538` deep plum cards, `#a2f6f5` mint keyhole accents, `#858df9` iris secondary, light weight `300` giant headlines with mint first word); dark-default presentation
- brand: **VaultKey** (fictional passkey-first password manager); English copy; invent/use VaultKey metrics and copy only; never reference "Dashlane", its logos, or trademarks

## TOKENS
- dark: (default) `--color-cocoa-black:#200f0a` (`--bg-page`); `--color-cream-mist:#fcfaf9` (`--text-primary`); `--color-warm-sand:#e3ccc0` (`--border-hairline`); `--color-ash-gray:#e5e7eb` (`--border-secondary`); `--color-stone:#a69f9d` (`--text-secondary`); `--color-deep-plum:#2b2538` (`--bg-card`); `--color-aubergine:#4d3f3b` (`--bg-card-elevated`); `--color-mint-keyhole:#a2f6f5` (`--accent-primary`); `--color-iris:#858df9` (`--accent-secondary`); `--color-periwinkle:#6c74df`; `--color-lavender-mist:#b6bbfb` (`--accent-tertiary`); `--text-on-primary:#200f0a`; `--text-on-secondary:#858df9`; `--shadow-floating:0 4px 24px rgba(0,0,0,0.4), 0 0 0 1px rgba(227,204,192,0.1)`
- light: `@media (prefers-color-scheme: light)` + `.light` (`localStorage.theme` `'dark'|'light'|'system'`, default dark); `--bg-page:#fefefe` (not pure white); `--bg-card:#ffffff`; `--text-primary:#200f0a`; `--text-secondary:#4d3f3b`; `--border-hairline:#e3ccc0`; `--text-on-primary:#200f0a`; `--text-on-secondary:#858df9`; keep accents identical; contrast `>=4.5:1`
- shape: `4px` base (`4,8,12,16,20,24,32,36,40,44,56,64,80,120px`); `--container-max:1200px`; `--section-gap:80px`; `--card-padding:40px`; `--element-gap:24px`; `--radius-pill:9999px`; `--radius-card:8px`; `--radius-input:4px`; `--radius-img:8px`; `--shadow-card:none`; `--z-nav:100; --z-modal:200; --z-toast:300; --z-chat:400`; breakpoints `640px, 1024px, 1280px`
- motion: `--transition-fast:150ms var(--ease-standard)`; `--transition-normal:250ms var(--ease-standard)`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; radar sweep `spin 4s linear infinite`; carousel auto-advance `6s` (pause on hover/focus, passive touch swipe); `.reveal` `IntersectionObserver` (`threshold:0.1`, `translateY(20px)` `0.6s`); `prefers-reduced-motion` disables auto-advance and reduces transitions to `0.01ms`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-base:'Inter',system-ui,sans-serif` (`300,500`; Saans substitute); `--font-mono:'JetBrains Mono',monospace` (`300`; SaansMono substitute)
- scale: `--text-caption:clamp(0.75rem,0.7rem+0.25vw,0.875rem)`; `--text-body-sm:clamp(0.875rem,0.825rem+0.25vw,1rem)`; `--text-body:clamp(1rem,0.95rem+0.25vw,1.125rem)`; `--text-subheading:clamp(1.125rem,1.05rem+0.375vw,1.25rem)`; `--text-heading-sm:clamp(1.75rem,1.5rem+1.25vw,2.5rem)`; `--text-heading:clamp(2.25rem,1.875rem+1.875vw,3.5rem)`; `--text-heading-lg:clamp(3rem,2.5rem+2.5vw,4.5rem)`; `--text-display:clamp(4.5rem,3.5rem+5vw,7rem)`; `--text-display-xl:clamp(6.25rem,5rem+6.25vw,9rem)`; lh: `--lh-display:1.10`, `--lh-heading:1.17`, `--lh-subheading:1.20`, `--lh-body:1.50`
- icons: Google `Material Symbols Rounded` (`dark_mode, light_mode, arrow_forward, check, check_circle, lock, shield, key, visibility, visibility_off, menu, close, chevron_down, chevron_up, chevron_left, chevron_right, star, person, business, email, phone, globe, lock_open`); zero other icon libs or inline icon SVGs (abstract SVG allowed for hero radar)

## COMPONENT OVERRIDES
- btn: `.btn` `9999px` pill, `44px` min, `500` weight; `.btn--primary` (`#a2f6f5` fill, `#200f0a` text, hover `brightness(1.1)` + `0 4px 16px rgba(162,246,245,0.3)`); `.btn--secondary` (transparent, `1px #858df9` border + text, hover `rgba(133,141,249,0.1)`); `.btn--ghost` (transparent, `--text-primary`)
- card: `8px` radius, `40px` padding, `1px` `30%` `--border-hairline`, flat (`--shadow-card:none`), hover `translateY(-4px)` + `--shadow-floating` + `60%` border; `.stat-card` (`--text-display-xl` `300` value, 1/3-size mint unit, `4px` pill progress bar `40%` mint fill); `.feature-card` (`48px` circle `15%` mint tint + `24px` mint icon); `.step-card` (`64px` mint circle number `-32px` overlapping top center, `64px` top padding); `.pricing-card--popular` (`1px` mint border + shadow + mint pill badge); `.testimonial-card` (white-inverted logo `opacity:0.8`, `300` quote, `40px` avatar)
- other: `.input` (`--bg-page`, `1px` `--border-hairline`, `4px` radius, valid `#a2f6f5` + `check_circle`, invalid `#858df9`); `.announcement` dismissible top bar; `.modal` (`rgba(0,0,0,0.6)` + `blur(4px)`, `90vw` max-w `80vh` max-h)

## SECTIONS
- header: dismissible announcement ("VaultKey 2.0 is here: faster autofill, passkey support, and team vaults. Learn more"); sticky nav (`--z-nav`, `20%` hairline border) with `lock` + uppercase `VAULTKEY` logo, links (`Features, Security, Pricing, Enterprise, Resources`), `EN` selector, theme toggle, `Log in` ghost, `Start Free` primary, `Contact Sales` secondary; right-sliding mobile drawer
- hero: display-xl `300` `0.01em` tracking headline "Secure every password instantly" with first word "Secure" in mint (`#a2f6f5`); subheadline on encrypted passkeys/biometric unlock/zero-knowledge; `Start Free Trial` + `Watch Demo (3 min)`; right `#2b2538` `8px` card (`400px` desktop, `280px` mobile) with abstract SVG radar (concentric mint circles + `4s` rotating sweep arc)
- features: 3 cards: `Passkey-First Auth` (`key`), `Zero-Knowledge Vault` (`shield`), `Team Vaults & Sharing` (`visibility`)
- how_it_works: 3 numbered steps: `01 Connect`, `02 Import`, `03 Autofill Everywhere`
- testimonials: 2-up desktop / 1-up mobile carousel of 6 quotes (Sarah Chen/ApexCloud, Marcus Webb/MeridianOps, Priya Patel/NexusFlow, James Okafor/OrbitData, Lisa Tran/PulseSecurity, David Kim/QuantumLeap) with pill dot pagination and prev/next arrows
- pricing: 3 tiers (`Personal $0/month` `Get Started Free`; `Teams $4/user/mo` `Most Popular` `Start 14-Day Trial`; `Enterprise $8/user/mo` `Contact Sales` secondary), 6 features each with mint `check` icons
- faq: 6 single-open accordion items (`border-bottom` `20%` hairline, `chevron_down` rotates `180deg`, `max-height` transition)
- cta: full-bleed `--bg-card-elevated` (`#4d3f3b`) band; `300` `--text-display` headline "Ready to kill passwords for good?" with first word "Ready" in mint; `Start Free Trial` + `Contact Sales`
- footer: `--bg-card` (`#2b2538`) 4-column grid (Brand + `24px` social icons, Product, Company, Legal) + bottom copyright bar (`© 2025 VaultKey, Inc.`)
- extra: Trust Strip below hero: uppercase mono `300` `TRUSTED BY SECURITY-FIRST TEAMS` + 7 muted (`opacity:0.5`, hover `1`) SaaS wordmarks (`ApexCloud, MeridianOps, NexusFlow, OrbitData, PulseSecurity, QuantumLeap, VertexAI`); fixed bottom-right Chat Widget (`--z-chat`, `#fcfaf9` panel `#200f0a` text `320px` wide, `#200f0a` pill toggle, "Start chat" opens contact modal)

## DO / DONT
- do: style first word of Hero and Final CTA headlines in `--accent-primary` (`#a2f6f5`); keep light weight `300` for display headlines/prices/stat figures; enforce `color-mix` hairline borders; support dark default + `.light` mode
- dont: never reference Dashlane anywhere; never use arbitrary Tailwind hex values (`bg-[#...]`); never use inline icon SVGs (radar SVG illustration only)
