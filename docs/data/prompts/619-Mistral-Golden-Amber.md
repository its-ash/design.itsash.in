# THEME: Mistral Golden Amber
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Golden Warm, Amber Gradients, Billboard Typography, Sharp Geometry, European Luxury (2024-2026 European AI Luxury era)
- brand: English copy for a European luxury AI product (e.g., "Mistral-grade intelligence, amber-warm design"); uppercase button formality

## TOKENS
- light: --primary:#fa520f (Mistral Orange); --secondary:#ffa110 (Sunshine); --gold:#ffd900 (Bright Gold); --flame:#fb6424; --bg-primary:#fffaeb (Warm Ivory); --bg-secondary:#fff0c2 (Cream); --text-primary:#1f1f1f (Mistral Black); --text-secondary:#7f6315; semantic --text-success, --text-error, --border-default, --border-error, --border-success; Mistral Block Gradient: linear-gradient(135deg,#ffd900,#ffa110,#fa520f)
- dark: marked "Not Recommended" in theme spec; implement accessible fallback via .dark and prefers-color-scheme:dark with deep warm black surfaces (#141210, #1f1f1f), amber-tinted text (#fffaeb), contrast-adjusted --primary; persist via localStorage
- shape: --radius-sm:0px; --radius-md:0px; --radius-lg:2px; --shadow-sm; --shadow-md; golden-hour multi-layer shadow: -8px 16px 39px rgba(127,99,21,0.12), 0 4px 12px rgba(127,99,21,0.08); --spacing-gap; --z-dropdown, --z-modal, --z-toast
- motion: --transition-fast:150ms; --transition-normal:300ms; --ease-standard:cubic-bezier(0.4,0,0.2,1)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts --font-base: Archivo (or Inter), weight 400 exclusively across entire page (no bold anywhere; authority through size, not weight)
- scale: headlines 82px fluid via clamp() down to ~40px mobile, letter-spacing:-2.05px, weight 400; body 16-18px normal tracking; button labels text-transform:uppercase
- icons: Google Material Symbols only; inline SVGs and local icon files forbidden

## COMPONENT OVERRIDES
- btn: uppercase labels; --primary (#fa520f) fill with ivory (#fffaeb) text, or outlined --text-primary (#1f1f1f) variant; hero CTA uses Mistral Block Gradient (135deg,#ffd900,#ffa110,#fa520f); .btn-danger distinct in light and dark modes (FAQ delete or footer)
- card: --bg-secondary (#fff0c2) surface, 0px/2px sharp corners, 1px --border-default border, multi-layer golden shadow (rgba(127,99,21,0.12)); hover translateY(-2px) with shadow elevation shift
- other: golden-toned landscape imagery (picsum placeholders with warm overlay tint); thin decorative rules and section accent bars using Mistral Block Gradient; Tailwind CDN or custom classes (.btn, .card, .input-group) mapped to CSS variables

## SECTIONS
- header: semantic nav with accessible theme toggle
- hero: 82px clamp() weight-400 billboard headline (-2.05px tracking), golden-shadow panel, warm-tinted landscape visual, Mistral Block Gradient CTA
- features: 3 cards on --bg-secondary (#fff0c2), 0px corners, golden shadows, gradient section accent bar
- how_it_works: 3 step blocks on --bg-secondary (#fff0c2), Material Symbols icons, sharp geometry
- testimonials: --bg-secondary (#fff0c2) cards with golden-hour shadows
- pricing: 3 tiers on --bg-secondary (#fff0c2); middle tier featured with Mistral Block Gradient badge
- faq: CSS-transition accordion disclosures (Esc closes) + FAQ contact form
- cta: Final CTA with newsletter form and validation feedback
- footer: secondary links and optional .btn-danger action

## DO / DONT
- do: enforce 400 font weight everywhere; pair light surfaces with dark text and dark surfaces with light text; restrict Mistral Block Gradient to hero CTA, section accent bars, featured pricing badge, and thin decorative rules; keep 0px-2px sharp corners and golden-tinted imagery
- dont: use bold weights (>400); apply Mistral Block Gradient as full-page background; use rounded corners (>2px); embed inline SVGs or local icon files; use lorem ipsum
