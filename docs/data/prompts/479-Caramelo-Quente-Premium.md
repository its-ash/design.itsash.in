# THEME: Caramelo Quente Premium
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Modern Artisanal coffee roastery & bakery; warm, inviting, cozy, premium, natural, rustic-sophisticated; soft diffused lighting, subtle linen and wood-grain textures, gentle shadows
- brand: "Caramelo Quente Premium" (keep proper noun; all other user-facing copy in warm, artisanal English; no lorem ipsum)

## TOKENS
- light: `:root` default; `--primary: #C77A23` (Warm Caramel Brown); `--secondary: #D2691E` (Cinnamon Spice); `--accent: #F0C98D` (Golden Croissant); `--bg-primary: #E8D8C6` (Creamy Latte); `--bg-secondary: #FAF3E8` (warm cream elevated surface; `#fefefe` max if near-white needed, never `#ffffff`); `--text-primary: #3A2F2B` (Dark Roast); `--text-secondary: #6E5F55`; `--text-success: #4F7C57`; `--text-error: #B3422E`; `--border-default: rgba(58,47,43,0.18)`; `--border-success`; `--border-error`
- dark: `.dark` + `@media (prefers-color-scheme: dark)`; `--bg-primary: #2B2420` (deep roast); `--bg-secondary: #3A2F2B` (Dark Roast, elevated); `--text-primary: #E8D8C6`; `--text-secondary: #C4B3A3`; `--primary: #D9903C` (lightened caramel for contrast); `--accent: #F0C98D`
- shape: `--radius-sm: 6px`; `--radius-md: 10px`; `--radius-lg: 20px`; `--shadow-sm: 0 2px 8px rgba(58,47,43,0.08)`; `--shadow-md: 0 6px 15px rgba(0,0,0,0.15)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 0.2s ease-in-out`; `--transition-normal: 0.4s ease-in-out`; `--ease-standard: ease-in-out`; transition enumerated properties only (never `all`); disable transitions and smooth-scroll under `prefers-reduced-motion: reduce`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `--font-headline: 'Lora', serif` (400/500/600/700 + italic); `--font-base: 'Roboto', sans-serif` (400/500/700)
- scale: fluid type & spacing via `clamp()`; breakpoints ~640px / 768px / 1024px; Roboto 500 on buttons
- icons: Google Material Symbols (Rounded variant); glyphs: `coffee`, `bakery_dining`, `handshake`, `star`, `check`, `menu`, `close`, `light_mode`, `dark_mode`; no inline SVGs, local icon files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `border-radius: var(--radius-md)`, Roboto 500; `.btn--primary` (caramel fill, cream text), `.btn--secondary` (transparent, roast border + text), `.btn--danger` (if destructive action exists); focus-visible ring from `--primary`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; `.card--featured` accent border, "Most Popular" badge, elevated shadow (distinct in both themes); `.card--skeleton`, `.card--empty`
- other: clean hand-written, token-driven CSS in `style.css` (no utility framework like Tailwind; organize tokens -> base -> layout -> components -> sections); CSS-only textures (no image assets): soft diffused warm `radial-gradient` glows (hero & CTA), subtle linen texture (`repeating-linear-gradient` low opacity), wood-grain accent band (layered CSS gradients); `scroll-margin-top` on anchor sections

## SECTIONS
- header: sticky; brand wordmark, anchor nav (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle (`light_mode`/`dark_mode`), mobile hamburger (`menu`/`close`) opening flex dropdown panel (`aria-expanded`, closes on `Esc` and link click)
- hero: linen texture + soft warm radial glow; eyebrow line, Lora headline, supporting copy, `.btn--primary` + `.btn--secondary`, optional trust row (stats or badges)
- features: 3 cards (e.g., Small-Batch Roasting `coffee`, Baked Fresh Daily `bakery_dining`, Direct-Trade Sourcing `handshake`), Lora title, body copy
- how_it_works: 3 steps numbered `01`/`02`/`03` with Material icons + CSS connecting line; flex row -> column on mobile; numbers paired with text labels
- testimonials: 3 cards; quote, reviewer name + descriptor, 5-star rating via Material `star` icons with accessible text ("Rated 5 out of 5 stars")
- pricing: 3 tiers: "Taster", "Regular" (`.card--featured` + "Most Popular" badge), "Connoisseur"; price + per-delivery note, feature list with `check` icons, `.btn` per tier (flex `stretch` exception for equal card heights)
- faq: accordion, 5-6 items on sourcing, freshness, delivery, subscriptions; `<button class="accordion__trigger">` + `role="region"`; CSS grid-rows/max-height animation; one panel open at a time
- cta: warm textured panel, Lora headline, copy, email `.input-group` + submit button with `.is-loading` -> `.is-success` flow
- footer: brand blurb, secondary link columns (Shop, Company, Support), social icons (Material Symbols with `aria-label`), copyright line, "Back to top" link

## DO / DONT
- do: write clean hand-written CSS in `style.css` using BEM exclusively; keep shadows gentle; verify WCAG AA in both themes
- dont: no Tailwind or JS libraries; no hardcoded hex outside `:root`/theme blocks; no `#ffffff`; no `transition: all`; no emojis as icons or inline SVGs; no multiple FAQ panels open simultaneously
