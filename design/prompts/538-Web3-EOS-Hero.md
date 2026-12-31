# THEME: Web3 EOS Hero
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Web3 Premium; minimal dark, full-screen futuristic tech video overlay, diagonal gradient headline text, layered glow pill buttons, dropdown nav cues.
- brand: Invented Web3/blockchain product with polished English marketing copy (all ASCII English class, variable, and file names).

## TOKENS
- dark: Default presentation; `--bg-primary:#000000`; `--text-primary:#FFFFFF`; `--text-secondary:rgba(255,255,255,0.6)`; `--border-default:rgba(255,255,255,0.2)`; opacity tokens for `rgba(255,255,255,0.7)` and `rgba(255,255,255,0.1)`; `--primary`, `--secondary`, `--bg-secondary`, `--text-success`, `--text-error`, `--border-error`, `--border-success`.
- light: `.light` class & `@media (prefers-color-scheme:light)` fallback; `#fefefe` near-white bg (never pure `#ffffff`), dark text `#0a0a0a`, border `rgba(0,0,0,0.2)`, dark-to-transparent headline gradient; `localStorage` persistence + `prefers-color-scheme` fallback.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`.
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `prefers-reduced-motion` disables transforms, shimmer, and video autoplay motion.

## TYPOGRAPHY & ICONS
- fonts: `General Sans` via Fontshare CDN (`https://api.fontshare.com/v2/css?f[]=general-sans@400,500,600,700&display=swap`) bound to `--font-base`, fallback Google Fonts `Inter`.
- scale: Hero headline `56px` desktop / `36px` mobile with `background:linear-gradient(144.5deg,#FFFFFF 28%,transparent 115%)` clipped to text (`-webkit-text-fill-color:transparent`).
- icons: Google Material Symbols Outlined only (`dark_mode`/`light_mode` theme toggle, `chevron_down` at `14px` after nav links); no inline SVGs or local icon files.

## COMPONENT OVERRIDES
- btn: Layered primary pill (`border:0.6px solid #FFFFFF; border-radius:9999px`, inner pill fill, white top-edge gradient-blur glow streak via `::before`); secondary ghost pill (`border:0.6px solid rgba(255,255,255,0.2)`); Final CTA and Pricing buttons implement waitlist/submit loading + success flow; `.btn-danger` distinct in both themes.
- card: `--bg-secondary` surface, subtle border, elevation tokens.
- other: Tailwind CSS with custom tokens + reusable BEM classes (`.hero__badge`, `.pricing__card`, `.btn--primary`); optional modal for pricing tier details or video preview.

## SECTIONS
- header: Sticky minimal dark nav; logo left; links center/right each followed by 14px `chevron_down` Material Icon; `dark_mode`/`light_mode` theme toggle.
- hero: Full-screen royalty-free Coverr/Pexels CDN dark-tech `<video autoplay muted loop playsinline>` + `poster` fallback; `rgba(0,0,0,0.5)` overlay; `padding-top:280px` desktop (scaled down on mobile); pill badge (`border-radius:9999px`, `0.6px solid rgba(255,255,255,0.2)`, 4px white dot, mixed-opacity text 60%/70%); 56px/36px diagonal gradient headline; layered pill primary CTA + ghost pill secondary CTA (optional waitlist capture).
- features: 3 cards.
- how_it_works: 3 steps.
- testimonials: Quote cards.
- pricing: 3 tiers with waitlist/submit flow or tier-detail modal.
- faq: Accessible accordion (`<details>`/`<summary>` or ARIA disclosure) with rotating chevron.
- cta: Waitlist email capture `.input-group` with loading state and `aria-live="polite"` success feedback.
- footer: Secondary links.

## DO / DONT
- do: Load `General Sans` via Fontshare CDN with `Inter` fallback; invert hero headline gradient to dark-to-transparent in `.light` mode; keep strict BEM naming.
- dont: Pure `#ffffff` as light-mode page bg; inline SVGs or local icons; mixing naming conventions.
