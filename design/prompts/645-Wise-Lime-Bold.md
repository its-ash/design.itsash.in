# THEME: Wise Lime Bold
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Wise-inspired billboard-bold international money transfer fintech (2024-2026); high-contrast lime + deep forest/near-black; ring-only elevation
- brand: original fictional borderless money-transfer brand + lowercase Inter 900 wordmark; English copy on mid-market rates, multi-currency accounts, flat fees; never use Wise name, logo, or real taglines

## TOKENS
- light: `--primary:#9fe870`; `--secondary:#163300`; `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary:#e2f6d5`; `--text-primary:#0e0f0c`; `--text-secondary:#454745`; `--text-success:#163300`; `--text-error:#b3261e`; `--border-default:rgba(14,15,12,0.12)`; `--border-success:#163300`; `--border-error:#b3261e`; `--focus-ring:#163300`; `--cta-text:#163300` (invariant); `--shadow-sm:0 0 0 1px rgba(14,15,12,0.12)`; `--shadow-md:0 0 0 2px rgba(14,15,12,0.18)`; `#868685` decorative/disabled only
- dark: `--primary:#9fe870`; `--secondary:#cdffad`; `--bg-primary:#0e0f0c`; `--bg-secondary:#163300`; `--text-primary:#fefefe`; `--text-secondary:#cdffad`; `--text-success:#9fe870`; `--text-error:#ffb4ab`; `--border-default:rgba(226,246,213,0.14)`; `--border-success:#9fe870`; `--border-error:#ffb4ab`; `--focus-ring:#9fe870`; `--cta-text:#163300` (~9.5:1 on `#9fe870`); `--shadow-sm:0 0 0 1px rgba(226,246,213,0.14)`; `--shadow-md:0 0 0 2px rgba(226,246,213,0.22)`; `localStorage` key `"theme"`
- shape: `--radius-sm:12px`; `--radius-md:20px`; `--radius-lg:32px`; `--radius-pill:9999px`; `--spacing-gap:1rem`; ring-only `box-shadow:0 0 0 Npx` (zero blurred drop shadows)
- motion: `--transition-fast:150ms`; `--transition-normal:250ms`; `--ease-standard:cubic-bezier(0.2,0,0,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; CSS `@layer reset, base, components, utilities`; `::selection` bg `--primary`, color `--cta-text`; `scroll-margin-top` for sticky header

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Inter` (`400;600;900`, `--font-base:'Inter',sans-serif`; proprietary Wise Sans substituted by Inter 900; never `system-ui` display); `font-feature-settings:'calt'` on `body`
- scale: `--weight-display:900`; `--weight-body:600`; `--weight-fine:400`; `--leading-display:0.85` (display only; compensate glyph clipping with padding, never loosen leading); `--leading-body:1.5`; hero `h1` `clamp(2.75rem,8vw,6rem)` (96px max)
- icons: Material Symbols Rounded exclusively (`dark_mode`/`light_mode`, `menu`/`close`, `progress_activity`, `check`, `error`, `add` rotating 45deg, `currency_exchange`, `account_balance_wallet`, `bolt`, `star` `FILL 1`, `mail`/`language` social)

## COMPONENT OVERRIDES
- btn: `--radius-pill`; `.btn--primary` `--primary`/`--cta-text` (invariant in both themes); `.btn--secondary` transparent + `--border-default` ring + `--text-primary`; `.btn--dark` `--secondary` bg + `--primary` text; hover `scale(1.05)` + ring/brightness shift; active `scale(0.95)`; `.is-loading` spinning `progress_activity` in fixed `1.25em` box
- card: `--radius-lg` (32px), `--bg-primary`, `--shadow-sm` ring; hover `scale(1.02)` + `--shadow-md`; `.card--skeleton` lime-tinted shimmer over `--bg-secondary`; `.empty-state` Material icon + guidance
- other: pill inputs with compensated horizontal padding in `.input-group`; FAQ via native `<details class="faq-item"><summary class="faq-item__summary">` with `add` rotating 45deg + `--bg-secondary` hover tint; `.btn-danger` from `--text-error`/`--border-error` if introduced; no modals/popups/toasts/carousels/dropdowns (except mobile nav)

## SECTIONS
- header: sticky `--bg-primary`, bottom ring `--border-default`, `--z-dropdown`; lowercase Inter 900 wordmark; anchors `#features`, `#how-it-works`, `#pricing`, `#faq`; signature hover = lime pill (`--primary` bg, `--cta-text`); theme toggle + "Open account" pill CTA; mobile `<768px` `menu`/`close` panel
- hero: `--bg-primary` + oversized pure-CSS lime blob (no images); eyebrow chip (`--bg-secondary`, 600); `h1` <=8 words (900, 0.85 leading); 600 subcopy; primary "Send money now" + secondary "See how it works"; stat chips ("Mid-market rate", "50+ currencies", "Arrives in seconds"); desktop 2-col flex: copy left, static transfer-preview `.card` right (amount, rate row, flat fee, arrival chip)
- features: mint band (`--bg-secondary`); `h2` 900; 3 `.card`s with lime icon chip (`currency_exchange`, `account_balance_wallet`, `bolt`), 900 title, ~20-word 600 copy (real exchange rates, multi-currency accounts, transparent flat fees)
- how_it_works: `--bg-primary`; giant numerals `01`/`02`/`03` (Inter 900, theme-appropriate green) joined by dashed CSS line on desktop (hidden mobile); 900 title + 600 copy (sign up free, top up in any currency, send worldwide)
- testimonials: mint band; 3 quote `.card`s: 5 `star` icons (`FILL 1` + sr-only "Rated 5 out of 5 stars"), 600 quote, initials avatar chip (`--primary` bg, `--cta-text`, no photos), 900 name + 600 role/location
- pricing: `--bg-primary`; `h2` + subcopy; 3 equal-stretch `.card--pricing` tiers (pay-as-you-go / personal / business) + fee footnote; middle `.card--featured` bg `--primary`, all text `--cta-text`, "Most popular" pill badge, `--shadow-md`; `check` feature lists, primary CTA on featured, outline elsewhere
- faq: mint band; `h2` 900; 5-6 Q&As (fees, speed, security/regulation, currencies, cancellation/refunds, support) via `<details>`
- cta: full-bleed lime band (`--primary`) both themes; `h2` 900 `--cta-text` 0.85 leading; `novalidate` email form with `#fefefe` pill input (`--text-primary`) + `.btn--dark` "Get early access" (~800ms `.is-loading` -> `.is-success` + `aria-live`); microcopy "No hidden fees. Ever."
- footer: `#163300` bg both themes; text `#fefefe` or `#cdffad` only (`>=4.5:1`); brand + one-liner; 3 link cols (Company, Product, Legal); text or `mail`/`language` social links; JS auto-year copyright + fictional legal line

## DO / DONT
- do: enforce light-surface/dark-text and dark-surface/light-text pairings strictly; use `#fefefe` instead of `#ffffff` everywhere; keep CTA `#9fe870`/`#163300` invariant; give parents room for `scale(1.05)`
- dont: never use `#ffffff`, blurred drop shadows, `system-ui` display stacks, inline SVGs/images/external assets, out-of-scope modals/toasts/carousels, Wise trademarks, or `#868685` for body text
