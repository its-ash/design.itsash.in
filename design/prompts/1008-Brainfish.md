# THEME: Brainfish
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp editorial-tech SaaS; paper-white and cream surfaces, 1px ink rules, 2px solid ink offset shadows on interaction, lime-sprint and mint-wash accents, continuous topographic contour watermark
- brand: invent fictional brand name, product, and English copy; forbid "Brainfish", its logo, trademarks, or product names

## TOKENS
- light: `--color-lime-sprint:#a3e635` (`--primary`); `--color-mint-edge:#7ee2b8` (`--secondary`, `--text-success`, `--border-success`); `--color-mint-wash:#dcfff1` (status pill bg); `--color-paper-white:#ffffff` (`--bg-primary`, `#fefefe` where near-white needed); `--color-cream:#fcfff7` (`--bg-secondary`); `--color-ink:#262626` (`--text-primary`, 1px border, offset shadow); `--color-black-ink:#000000`; `--color-depth:#303030` (Dark Block btn bg); `--color-rule:#e5e5e5` (`--border-default`); `--color-muted:#525252` (`--text-secondary`); `--color-muted-gray:#737373` (attributions, fine print); `--text-error:#dc2626`; `--border-error:#dc2626`
- dark: invert surfaces and text under `prefers-color-scheme:dark` and `.dark` preserving light-on-dark contrast pairing
- shape: `--radius-sm:4px` (inline btns); `--radius-md:8px` (cards); `--radius-lg:9999px` (pills/tags/status only); 0px (Dark Block btn); `--shadow-sm:2px 2px 0px 0px var(--color-ink)`; `--shadow-md:2px 2px 0px 0px var(--color-ink)` (hover/active only, zero blur); max-width 1200px, section gap 80px, card padding 24px, `--spacing-gap:8px`
- motion: `--transition-fast:150ms ease`; `--transition-normal:250ms ease`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Geist',sans-serif` (400/500/600); `--font-emphasis:'Fraunces',serif` (500/600 italic only for 1-2 emphasis words inside Geist headlines; never body, buttons, or full headlines)
- scale: caption 14px/1.14; body-sm 16px/1.25; body 18px/1.55; subheading 20px/1.5; heading-sm 28px/1.14/-0.56px; heading 36px/1.14/-0.18px; heading-lg 48px/1.08/-0.96px; display 56px/1.16/-0.28px; uppercase 0.08em tracking only on 12-14px pill tags/badges
- icons: Google Material Symbols/Icons (no inline SVGs or local icon files); small ink fish icon beside nav wordmark

## COMPONENT OVERRIDES
- btn: Lime Primary (4px radius, `#a3e635` bg, `#262626` text, 1px ink border, 2px hard ink offset shadow on hover/active); Dark Block (0px radius, `#303030` bg, `#ffffff` text, 24px padding, 1px `#ffffff` border, hard offset shadow); Outlined Secondary (4px radius, `#ffffff` bg, ink text, 1px ink border, no shadow); Ghost Text Link (transparent, ink text, optional 1px underline on hover)
- card: Cream Stat Card (`#fcfff7` bg, 8px radius, 1px `#e5e5e5` border, no shadow, 24-32px padding; number 48px Geist 600 ink, desc 18px Geist 400 muted, attribution 14px Geist 400 muted-gray); Feature card (`#fcfff7` bg, 8px radius, 1px `#e5e5e5` border, no shadow, 24px padding)
- other: Status Pill (`#dcfff1` bg, `#7ee2b8` border, 9999px radius, mint dot + "All systems operational" 14px Geist 500 ink; sole live-status chromatic pair); Pill Tags (transparent bg, ink text, 9999px radius, 1px ink border, 12-14px Geist 500 uppercase 0.08em tracking e.g. "ROLE: ...", "PLAN: ...")

## SECTIONS
- header: 67px height, `#ffffff` bg, no shadow, no bottom border; left: fictional wordmark + small ink fish icon; center: 4 nav links (Geist 16px 500 ink); right: "Sign in" ghost link + Lime Primary CTA
- hero: split layout; left: 56px Geist 600 ink headline (1-2 Fraunces italic words), 18px Geist 400 muted subhead, Lime Primary CTA + Outlined Secondary btn row; right: floating chat/thread UI card (1px ink border, 8px radius); soft lime radial glow upper-right; continuous topographic contour illustration watermark across sections
- features: 3-card grid on cream surfaces (8px radius, 1px rule border, no shadow, 24px padding) with Material Icon, heading, description
- how_it_works: 3 numbered steps in flex row (stacks on mobile)
- testimonials: full-width cream band, no card container; left: 36-48px Geist 600 quote with Fraunces italic emphasis; right: 48px circular portrait, name (16px Geist 500), role (14px Geist 400 muted-gray)
- pricing: 3 tier cards (price, feature list, CTA); highlight middle tier via lime accent border or Dark Block style
- faq: keyboard-accessible accordion with `aria-expanded` toggle and CSS transitions
- cta: full-width band with headline + Lime Primary button
- footer: cream or white surface, multi-column secondary links, muted-gray fine print
- extra: Customer Logo Strip below hero ("Trusted by" 14px Geist 400 muted-gray + 3-5 monochrome logos at 60% opacity)

## DO / DONT
- do: keep topographic contour watermark continuous across sections; use 2px solid ink offset shadows on hover/active only; restrict Fraunces italic to 1-2 words per Geist headline
- dont: never use "Brainfish" or real marks; no blur drop shadows; no card shadows; no 9999px pills on buttons; no third chromatic accent beyond lime and mint (errors `#dc2626` only); no gradients except hero lime radial halo; no uppercase tracking on body or headings
