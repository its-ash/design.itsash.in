# THEME: McBling
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2003-2008 Paris Hilton / flip-phone / early-MySpace glam; rhinestones, glitter, hot pink + gold, velour softness, ostentatious playful excess, retrofuturism
- brand: *Sparklr* (fictional VIP glam rewards app); playful early-2000s tabloid-celebrity English slang (`"bling"`, `"VIP"`, `"xoxo"`, `"obsessed"`, `"certified glam"`); CSS-crafted decoration only, no external image assets

## TOKENS
- dark: default in `:root`; `--primary:#ff2ea6`, `--secondary:#ffd23f`, `--bg-primary:#2a0a1f`, `--bg-secondary:#3d0f2c`, `--surface-strong:#52123c`, `--text-primary:#fff2fa`, `--text-secondary:#e8b8d8`, `--text-success:#7bffb8`, `--text-error:#ff6b7d`, `--border-default:rgba(255,214,240,0.35)`, `--border-success:rgba(123,255,184,0.55)`, `--border-error:rgba(255,107,125,0.65)`, `--rhinestone:#9be8ff`, `--gold:#ffcf5c`; body bg `radial-gradient(120% 100% at 50% 0%,#52123c 0%,#2a0a1f 70%)`; `--shadow-sm:0 2px 8px rgba(255,46,166,0.30)`, `--shadow-md:0 6px 20px rgba(255,46,166,0.35)`, `--shadow-lg:0 14px 40px rgba(255,46,166,0.40)`
- light: `html.theme-light` (dark uses `.theme-dark`, first-visit `prefers-color-scheme` fallback); `--bg-primary:#ffe9f5`, `--bg-secondary:#ffd9ec`, `--surface-strong:#ffc4e3`, `--text-primary:#3d0f2c`, `--text-secondary:#7a2b5e`, `--border-default:rgba(61,15,44,0.22)`, `--text-success:#0c6b45`, `--text-error:#c11a4a`, lighter pink shadows; body bg `radial-gradient(120% 100% at 50% 0%,#fff2fa 0%,#ffe9f5 70%)`; never use `--secondary`/`--gold` as text on light (fill only with `--text-primary` on top); `#fefefe` near-white only, never `#ffffff`
- shape: `--radius-sm:8px`, `--radius-md:16px`, `--radius-lg:28px`, `--radius-pill:999px`; signature `--shadow-bling:0 0 0 2px rgba(255,255,255,0.55) inset,0 0 18px rgba(255,210,63,0.55)`, `--glitter-fill:linear-gradient(135deg,#ff2ea6 0%,#ff7ac6 35%,#ffd23f 100%)`, `--rhinestones:radial-gradient(circle at 10% 20%,#fff 0 2px,transparent 2.5px),radial-gradient(circle at 40% 70%,#9be8ff 0 2px,transparent 2.5px),radial-gradient(circle at 70% 30%,#fff 0 1.5px,transparent 2px),radial-gradient(circle at 90% 80%,#ffd23f 0 2px,transparent 2.5px),radial-gradient(circle at 55% 15%,#fff 0 1.5px,transparent 2px)`; `--spacing-gap:16px`; `--z-dropdown:100`, `--z-modal:1000`, `--z-toast:1100`
- motion: `--transition-fast:150ms`, `--transition-normal:300ms`, `--ease-standard:cubic-bezier(0.34,1.56,0.64,1)`; subtle sparkle twinkle, glitter shimmer sweep, primary CTA hover bling-glow pulse (all reduced-motion gated)

## TYPOGRAPHY & ICONS
- fonts: `--font-display:'Shrikhand','Titan One',cursive`, `--font-script:'Pacifico',cursive` (Curlz MT vibe), `--font-base:'Baloo 2',system-ui,sans-serif` (rounded Comic Sans vibe), weights 400-800
- scale: `--text-xs`..`--text-5xl`, `--space-1`..`--space-24`; fluid `clamp()` display sizes; stack <=768px
- icons: Google Material Symbols Rounded with `FILL 1` (solid bling look: `light_mode`, `dark_mode`, `diamond`, `auto_awesome`, `star`, `check_circle`, `expand_more`, `error`, `favorite`); no inline SVG, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `--radius-pill`, springy `--ease-standard`; `.btn--primary` uses `--glitter-fill`/`--rhinestones`, dark plum text, `--shadow-bling` (+ bling-glow pulse on hover); `.btn--secondary` uses `--surface-strong`; `:focus-visible` `2px` `--rhinestone` outline + `2px` offset; `:active` `scale(0.97)`; `.is-loading` CSS `::after` spinner; define `.btn--danger`
- card: `--radius-lg`, `--shadow-md`; `.card--skeleton` shimmer sweep; `.card--empty`
- other: `.nav`, `.badge` (`--glitter-fill` + `--rhinestones` + `--shadow-bling`), `.input-group` (gold `:focus` ring: `--secondary` border + `3px` gold glow), `<details>/<summary>` (or ARIA button) FAQ with `expand_more` rotation; clean vanilla CSS (`@layer tokens,base,components,sections,utilities`), no Tailwind

## SECTIONS
- header: sticky pill `.nav` (`--rhinestones` over `--glitter-fill`, `--shadow-md` + `--shadow-bling`, `--radius-pill`, `--z-dropdown`), Sparklr display wordmark (gradient text + solid fallback), nav links, theme toggle, `"Join the VIP"` CTA, accessible mobile hamburger
- hero: glitter `.badge`, giant `--font-display` `h1` with `--glitter-fill` text gradient + `--text-primary` fallback, on-voice subheadline, `.btn--primary` + `.btn--secondary`, decorative `aria-hidden` Material icon sparkle cluster (`diamond`, `auto_awesome`, `star` twinkling), 5 gold `star` icons + `"Loved by 10,000+ certified VIPs"`
- features: 3 cards (`"Rhinestone Rewards"`, `"Instant Glam Cam"`, `"VIP Secret Perks"`) with glitter icon badge, hover lift, `:focus-within` border highlight
- how_it_works: 3 numbered glitter pill badges (`1`/`2`/`3`), Material icons, CSS dotted sparkle connector line, row -> column on mobile (`"Snap It Up"` -> `"Rack Up Rhinestones"` -> `"Cash In the Glam"`)
- testimonials: 3 quote cards, 5 gold stars, tabloid pull quotes, rhinestone-styled circular initials avatar, fictional name + `@handle` (MySpace `"Top 8"` vibe), `"Certified Bling"` badge
- pricing: 3 tiers (`"Broke Chic"` Free, `"Certified Bling"` `$9/mo` featured with `"Most Bling"` badge + `--shadow-bling` + glitter border + scaled up, `"Full Royal Treatment"` `$19/mo`); `check_circle` checklists + CTAs
- faq: 5-6 Q&As (e.g. `"Does it work on my flip phone?"`) via `<details>/<summary>` or ARIA button + rotating `expand_more`
- cta: full-width `--rhinestones` + `--glitter-fill` panel, dark plum text + white `text-shadow`, `h2`, email `.input-group` (simulated ~1s loading -> success/error, `aria-live="polite"`)
- footer: `--bg-secondary`, link columns (Product, Company, Social, Legal), dynamic copyright year, back-to-top link, `"Made with"` + `favorite` icon

## DO / DONT
- do: repeat `--rhinestones` over `--glitter-fill` + `--shadow-bling` across nav, primary buttons, and badges; set `color-scheme` with `.theme-light`/`.theme-dark`; use `FILL 1` Rounded icons
- dont: use `--secondary`/`--gold` as text on light backgrounds; use Tailwind, external images, inline SVG, or `#ffffff`
