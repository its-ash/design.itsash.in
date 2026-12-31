# THEME: Scandinavian / Nordic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: `claude-artisan/minimal-organic`; warm minimalism, hygge, light woods, soft neutrals, human-centered simplicity (IKEA, Muuto, HAY); generous `--space-6` to `--space-12` whitespace, hairline borders, muted natural tones; `@layer tokens, base, components, sections, utilities` in `style.css`; BEM naming
- brand: coherent Nordic home/lifestyle brand (e.g. "Hjem", "Fjord & Form", "The Hygge Club" curated Nordic home-goods subscription); calm, warm, plain-spoken hygge English ("Soft living, made simple.")

## TOKENS
- light: `--bg-primary:#f7f4ef` (warm off-white, never `#ffffff`); `--bg-secondary:#efe9e1` (warm sand); `--bg-surface:#fefefe` (card surface; replaces source `#ffffff`); `--text-primary:#2b2b2b`; `--text-secondary:#6f6a63`; `--primary:#3a5a40` (forest green); `--primary-contrast:#fefefe`; `--secondary:#a8c5d6` (muted sky, decorative fills with dark text only); `--accent:#c98a6a` (terracotta, decorative/icons/borders only); `--accent-text:#96543a` (contrast-safe accent text/links); `--wood:#d8b8a0` (decorative); `--text-success:#3a6b47`; `--text-error:#b04a3a`; `--border-default:#e4ddd2`; `--border-success:#3a6b47`; `--border-error:#b04a3a`
- dark: warm charcoal (never pure black) under `html.dark` and `@media (prefers-color-scheme: dark){:root:not(.light){...}}`, `localStorage` key `theme`; `--bg-primary:#201e1b`; `--bg-secondary:#2a2723`; `--bg-surface:#262420`; `--text-primary:#f1ece3`; `--text-secondary:#a9a29a`; `--primary:#a5c3a5` (sage); `--primary-contrast:#1e2b20`; `--secondary:#a8c5d6`; `--accent:#d4a183`; `--accent-text:#d4a183`; `--wood:#b3947f`; `--text-success:#a5c3a5`; `--text-error:#e29a8a`; `--border-default:#3b372f`; `--border-success:#a5c3a5`; `--border-error:#e29a8a`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.35)`; `--shadow-md:0 6px 20px rgba(0,0,0,0.45)`
- shape: `--radius-sm:6px`; `--radius-md:12px`; `--radius-lg:20px`; `--radius-pill:999px`; `--shadow-sm:0 2px 8px rgba(43,43,43,0.05)`; `--shadow-md:0 6px 20px rgba(43,43,43,0.08)`; `--spacing-gap:24px`; `--space-1:8px`, `--space-2:16px`, `--space-3:24px`, `--space-4:32px`, `--space-6:48px`, `--space-8:64px`, `--space-12:96px`, `--space-16:128px`
- motion: `--transition-fast:120ms`; `--transition-normal:240ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`; reduced-motion disables animations (spinner -> static "Loading..." label, shimmer -> opacity pulse, accordion instant, smooth scroll off)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:'Fraunces', Georgia, serif` (all headings, `.btn` 700), `--font-base:'Poppins', 'Work Sans', system-ui, sans-serif` (body/UI)
- scale: `--text-xs:0.75rem`, `--text-sm:0.875rem`, `--text-base:1rem`, `--text-lg:1.125rem`, `--text-xl:1.375rem`, `--text-2xl:1.75rem`, `--text-3xl:2.25rem`, `--text-4xl:3rem`, `--text-5xl:4rem`; fluid `clamp()` mapped to scale
- icons: Google Material Symbols Rounded (`eco`, `chair`, `spa`, `coffee`, `forest`, `check`, `star`, `expand_more`, `arrow_forward`, `menu`, `close`, `mail`, `light_mode`, `dark_mode`, `progress`); social links rendered as text links or generic icons with accessible names (no brand logos in Material Symbols)

## COMPONENT OVERRIDES
- btn: `--font-display` 700; `.btn--primary` (`--primary` bg + `--primary-contrast` text), `.btn--ghost` (`--bg-surface` + hairline border), `.btn--accent`, `.btn--danger` (muted brick red, distinct in both themes); focus 2px `--accent` outline + 2px offset; `.is-loading` spinning `progress` icon
- card: `--bg-surface`, hairline `--border-default`, `--radius-md`/`--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border `--primary`; `.skeleton` shimmer, `.card--empty`
- other: frosted header (semi-transparent `--bg-surface` + `backdrop-filter:blur(12px)`); tinted icon chips (`--bg-secondary` circle + `--primary` icon); `.input-group` 2px `--primary` focus ring, `novalidate` + ~1.2s simulated submit; pricing segmented Monthly/Yearly `<fieldset>`+`<legend>` radio toggle (`--transition-fast` fade, `aria-live="polite"`, "Save 20%" yearly badge); FAQ `<h3><button aria-expanded>` + `role="region"` + `grid-template-rows:0fr->1fr`, first item open by default

## SECTIONS
- header: sticky frosted blur, Fraunces wordmark, links (Features, How It Works, Pricing, FAQ), `light_mode`/`dark_mode` toggle, primary CTA; mobile `menu` panel (`--z-dropdown`)
- hero: 2-col flex; eyebrow `.badge`, `--text-5xl` Fraunces headline, `--text-secondary` paragraph, `.btn--primary` + `.btn--ghost`, trust row (`star` icons + text); right: `https://picsum.photos/seed/<descriptive-seed>/800/640` (`--radius-lg`, hairline border, `--shadow-md`, fixed `aspect-ratio`) or CSS-composed layered visual in wood/sky/sand tones
- features: 3 equal-height `.card`s (`align-items:stretch`), tinted Material icon chip, `h3`, desc
- how_it_works: 3 steps numbered `01 / 02 / 03`, desktop hairline connector (hidden mobile), icon, `h3`, text
- testimonials: 3 `figure`/`blockquote`/`cite` cards, `star` row (`aria-hidden`) + sr-only "Rated 5 out of 5", tinted CSS initials circle or picsum avatar (`loading="lazy"`), name + role
- pricing: Monthly/Yearly segmented toggle + 3 tiers (e.g. Essential / Classic / Complete); middle featured tier uses `--primary` bg + `--primary-contrast` text + "Most popular" `.badge` (`--accent` bg + `--text-primary`, contrast-checked both modes); `check` icon lists
- faq: 5-6 real Q&As (shipping, materials, returns, sustainability, billing), first open by default
- cta: full-bleed `--primary` band with light text, Fraunces headline, inline email form (flex row -> col mobile), loading -> success via `aria-live`
- footer: `--bg-secondary` band, brand + tagline, flex-wrap secondary link groups (Product, Company, Support), social text links with `aria-label`, copyright + Privacy/Terms

## DO / DONT
- do: prevent horizontal overflow via `flex-wrap` + `min-width:0` (never `overflow-x:hidden`); use `--accent-text` for accent text on light bg; keep hex only in token definitions
- dont: pure `#ffffff` or pure black `#000000`, harsh gradients or neon, `--accent`/`--secondary`/`--wood` as light-mode text colors, inline SVGs/emoji icons, `alert()`/`confirm()`
