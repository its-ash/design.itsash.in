# THEME: Creative AI Style
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: artistic, innovative, user-empowering, vibrant, intuitive, seamless; era: 2026+ Creative AI Revolution
- brand: invent original generative AI art & illustration studio (sketches, photos, prompts -> finished illustrations); realistic English marketing copy; no lorem ipsum

## TOKENS
- light: `--primary: #FF0000`; `--secondary: #800080`; `--accent: #FF0000` (switchable); `--accent-contrast: #FFFFFF`; `--bg-primary: #fefefe`; `--bg-secondary: #F8F8F8`; `--bg-surface: #FFFFFF`; canvas wash `linear-gradient(to bottom right, #F8F8F8, #fefefe)`; `--text-primary: #2D2D2D`; `--text-secondary: #5A5A5A`; `--text-success: #0B7A0B`; `--text-error: #C40000`; `--border-default: #E0E0E0`; `--border-error: #C40000`; `--border-success: #0B7A0B`; `--gradient-creative: linear-gradient(135deg, #FF0000, #800080 50%, #00FFFF)`; source palette extras: Cyan `#00FFFF`, Orange `#FFA500`, Green `#00FF00`
- dark: `--bg-primary: #121212`; `--bg-secondary: #2D2D2D`; `--bg-surface: #262626`; `--text-primary: #FFFFFF`; `--text-secondary: #E0E0E0`; `--text-success: #00FF00`; `--text-error: #FF6B6B`; `--border-default: #3D3D3D`; Cyan `#00FFFF` and Red `#FF0000` pop on dark for gradients, rings, and large surfaces
- shape: `--radius-sm: 6px`; `--radius-md: 8px`; `--radius-lg: 20px`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.08)`; `--shadow-md: 0 5px 15px rgba(0,0,0,0.1)`; `--spacing-gap: 1rem`; `--spacing-section: clamp(4rem, 8vw, 6.5rem)`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 150ms ease`; `--transition-normal: 300ms ease-in-out`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`; `.ai-transform-animation` gradient shift / slow hue-rotate pulse; staggered `IntersectionObserver` `.is-visible` scroll-reveal; reduced-motion disables transforms/pulses (instant or opacity-only)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts Space Grotesk (`--font-display`) + Inter (`--font-base`), fallback `Helvetica Neue, Arial, sans-serif`
- scale: fluid `clamp()` typography; ~1200px max-width container
- icons: Google Material Symbols Rounded (`<span class="material-symbols-rounded">`); glyphs: `auto_awesome`, `dark_mode`, `light_mode`, `menu`, `close`, `upload`, `brush`, `auto_fix_high`, `tune`, `star`, `check`, `error`, `expand_more`, `progress`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--accent` bg, `--accent-contrast` text); `.btn--secondary` (dark-gray solid/outline); `.btn--ghost`; `.btn--danger` defined in both themes; active `scale(0.97)`; `.is-loading` rotates `progress` icon/spinner at fixed width
- card: `.card` uses `--bg-surface`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; interactive hover `translateY(-2px)` + `--shadow-md`; `:focus-within` border shifts to `--accent`; `.empty-state` uses Material icon + guidance copy (dropzone)
- other: `.modal` "Join the waitlist" dialog triggered by all "Get started" CTAs (email `.input-group`, loading state, success feedback); `.toast` at `--z-toast` (`aria-live="polite"`, auto-dismiss) announces dropzone, accent-change, and theme-change events; custom utilities restricted to `.creative-gradient` and `.ai-transform-animation` (all other classes strict BEM)

## SECTIONS
- header: sticky; brand wordmark + `auto_awesome`, nav links, 4-dot accent picker radio group (Red `#FF0000` / Cyan `#00FFFF` / Purple `#800080` / Orange `#FFA500`, swaps `--accent` + flips `--accent-contrast` for AA, persisted in `localStorage`), `dark_mode`/`light_mode` toggle (`localStorage` key `theme`), CTA; mobile `menu` panel at `--z-dropdown`
- hero: 2-col (stacks mobile) over low-opacity `.creative-gradient` mesh; left: eyebrow, solid `--text-primary` H1 with `.creative-gradient` accent bar/underline, subhead, CTA pair, trust micro-stats; right: `.compare` before/after widget + dropzone; `.compare` renders two CSS-only artworks (layered gradients + blend modes): muted grayscale sketch ("Before") vs vibrant generative art with `.ai-transform-animation` ("After"), `clip-path` divider driven by `<input type="range">` + visible text labels; dropzone has dashed border, `upload` icon, "Browse files" input trigger, `.is-dragover` accent border + glow, `.is-processing` (~1.5s transform simulation -> success toast)
- features: 3 `.feature-card`s (`brush`, `auto_fix_high`, `tune`), title, copy, hover lift
- how_it_works: 3 `.step`s with numbered badges (`01`/`02`/`03`) joined by `.creative-gradient` connector line; staggered `.is-visible` reveal
- testimonials: 3 `.testimonial-card`s with quote, CSS gradient avatar circle + initials, name, role, `star` icons + accessible text rating
- pricing: 3 `.pricing-card` tiers (e.g., Free / Studio / Pro); middle tier highlighted with "Most popular" badge, `.creative-gradient` border/ring, slight scale; feature lists with `check` icons; CTAs open waitlist modal
- faq: `.faq-item` accordion buttons with rotating `expand_more` and CSS `grid-template-rows` or `max-height` panel animation
- cta: full-width `.creative-gradient` banner darkened for `#FFFFFF` AA contrast in both themes; headline + primary CTA
- footer: brand + tagline, 3 link groups (Product / Company / Resources), social links via Material icons + `aria-label`, copyright

## DO / DONT
- do: keep flex containers defaulting to `align-items: center` (document exceptions like `flex-start` on multi-line card bodies in CSS comments); pair `#FFFFFF` with card surfaces and dark-mode text; verify AA contrast across all 4 accent picker states and both themes; use CSS-generated artworks and gradient avatars only
- dont: use `#FFFFFF` as the page canvas; use `#E0E0E0` as text on light backgrounds; use `#FF0000` or `#00FFFF` as small text on light backgrounds; use external image files, raw inline SVGs, local icon assets, non-BEM classes beyond `.creative-gradient`/`.ai-transform-animation`, or lorem ipsum
