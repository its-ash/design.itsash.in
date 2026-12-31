# THEME: Notion Warm Workspace
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Warm Workspace; warm minimalism, alternating white and warm-white `#f6f5f4` bands, yellow-brown gray undertones, whisper `0.1` borders, sub-`0.05` multi-layer shadows, single Notion Blue accent
- brand: Invent plausible Notion-style workspace product name; realistic English copy; no lorem ipsum

## TOKENS
- light: `--primary:#0075de` (Notion Blue); `--secondary:#213183` (Navy); `--bg-primary:#fefefe` (source `#ffffff` mapped to `#fefefe`); `--bg-secondary:#f6f5f4` (warm white); `--text-primary:rgba(0,0,0,0.95)` (never `#000`); `--text-secondary:#615d59` (warm gray); `--text-muted:#a39e98`; `--text-success:#0f7b6c`; `--text-error:#d44c47`; `--border-default:rgba(0,0,0,0.1)`; `--border-success:rgba(15,123,108,0.5)`; `--border-error:rgba(212,76,71,0.5)`; `--blue-tint:rgba(0,117,222,0.08)`
- dark: Mandatory warm-dark override despite source marking "Not Recommended" (default presentation light mode); preserve yellow-brown undertone: `--bg-primary:#1f1e1c`; `--bg-secondary:#292724`; `--text-primary:rgba(255,255,255,0.95)`; `--text-secondary:#a39e98`; `--text-muted:#8a857f`; `--border-default:rgba(255,255,255,0.1)`; `--blue-tint:rgba(77,163,247,0.14)`; lighten accent to `#4da3f7` for text/icons on dark surfaces (buttons may keep `#0075de` + near-white text)
- shape: `--radius-sm:4px` (buttons/inputs); `--radius-md:12px` (cards); `--radius-lg:16px` (large panels/modals); `--radius-pill:9999px` (badges); `--shadow-sm` & `--shadow-md` multi-layer with EVERY layer opacity `<0.05` (e.g. `0 1px 2px rgba(0,0,0,0.04), 0 4px 10px rgba(0,0,0,0.03), 0 12px 28px rgba(0,0,0,0.02)`); `--spacing-gap:1.5rem`; centered `max-width:1120px`; collapse columns <=768px; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:150ms`; `--transition-normal:280ms`; `--ease-standard:cubic-bezier(0.25, 0.46, 0.45, 0.94)`; smooth anchor scrolling with `scroll-padding-top`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter', sans-serif` (400, 500, 600, 700; closest Google Fonts match for proprietary "NotionInter")
- scale: Hero H1 `64px`, weight `700`, letter-spacing `-2.125px` on desktop (`--tracking-headline:-0.033em` proportional across section headings), fluid `clamp()`; body `16-18px`
- icons: Google Material Symbols exclusively (`light_mode`, `dark_mode`, `expand_more`, `format_quote`, `check_circle`); zero inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: `.btn-primary` (Notion Blue bg, near-white text), `.btn-secondary` (whisper border, `--bg-primary` bg, near-black text), `.btn-danger` (distinct in both themes); `--radius-sm` (4px)
- card: `--radius-md` (12px), whisper border, multi-layer sub-`0.05` shadow; white cards on warm-white `#f6f5f4` sections and vice versa
- other: `.badge-pill` (`--radius-pill`, `--blue-tint` bg, Notion Blue text); Tailwind or `@layer`/`@apply` allowed mapped to BEM/reusable classes (`.btn`, `.card`, `.input-group`, `.badge-pill`, `.accordion__item`, `.hero__badge`, `.card--featured`); optional confirmation modal (`--z-modal`)

## SECTIONS
- header: sticky; wordmark + Material icon logo, anchors (Features, How It Works, Testimonials, Pricing, FAQ), theme toggle, compact `.btn-primary`; whisper bottom border; solid or blurred backdrop
- hero: `--bg-primary` white canvas; `.badge-pill` (`--blue-tint`); `64px` H1 (`--tracking-headline`); warm-gray subheadline; `.btn-primary` + `.btn-secondary`; CSS-composed workspace mockup (sidebar, content blocks, text lines) from whisper-bordered boxes + sub-`0.05` multi-layer shadows (no external images)
- features: `--bg-secondary` (`#f6f5f4`); heading + 3 white cards, each with Material Symbol inside tinted-blue circle, title, description
- how_it_works: `--bg-primary`; 3 numbered steps (01/02/03), one Material Symbol each, connected by whisper-border line or arrow icons
- testimonials: `--bg-secondary` (`#f6f5f4`); 3 quote cards with `format_quote` icon, quote, CSS-initial avatar circles (no external images), name, role
- pricing: `--bg-primary`; 3 tier cards; middle tier featured with Notion Blue border or tinted bg, "Most Popular" pill badge, elevated shadow; `check_circle` per feature + CTA
- faq: `--bg-secondary` (`#f6f5f4`); 5-6 Q&As accordion (`expand_more` 180deg rotation, `aria-expanded`/`aria-controls`)
- cta: full-bleed Notion Blue panel (`#0075de` bg, `rgba(255,255,255,0.95)` text >=4.5:1) with headline + white primary button (white bg, blue text); fallback to white card + blue CTA if contrast fails; newsletter email capture (in Final CTA or Footer) with `aria-live` validation
- footer: `--bg-secondary` (`#f6f5f4`), whisper top border; Product/Company/Resources/Legal columns, copyright; on-page anchors for existing targets, `href="#"` only for genuinely external routes

## DO / DONT
- do: alternate `--bg-primary` (`#fefefe`) and `--bg-secondary` (`#f6f5f4`) bands with inverted card surfaces; keep every shadow layer opacity strictly `<0.05`
- dont: never use pure `#000` (`rgba(0,0,0,0.95)` instead) or `#ffffff` (`#fefefe` instead); never use external image files for workspace mock or avatars
