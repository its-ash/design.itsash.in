# THEME: ElevenLabs Ethereal Voice
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 Voice AI premium; near-white canvas with warm undertones, ethereal weight-300 display typography, whisper-quiet multi-layer shadows, translucent warm-stone pill buttons, CSS audio waveform motion
- brand: original voice AI product identity (name + display wordmark); do not clone ElevenLabs brand, name, or copy; fluent English copy (translate any non-English terms); no lorem ipsum

## TOKENS
- light: flagship palette; `--primary: #000000`; `--secondary: #777169` (large/muted text only); `--bg-primary: #ffffff` (explicit white canvas exception; any unspecified near-white uses `#fefefe`); `--bg-secondary: #f5f2ef` (with `#f5f5f5` warm undertone); `--surface-stone: rgba(245,242,239,0.8)`; `--text-primary: #000000`; `--text-secondary: #4e4e4e`; `--text-muted: #777169`; `--border-default: #e5e5e5`; define warm-leaning AA feedback tokens (e.g., `--text-success: #1e7a4a`, `--text-error: #b3261e`, matching `--border-success` / `--border-error`)
- dark: mandatory dimmed warm studio under `@media (prefers-color-scheme: dark)` and `.dark` + `localStorage` persistence + header toggle (`dark_mode`/`light_mode`); `--bg-primary: #171412`; `--bg-secondary: #1f1b18`; `--surface-stone: rgba(245,242,239,0.08)`; light text `#f5f2ef` / secondary `#b8b2aa`; border `rgba(245,242,239,0.14)`; higher-opacity black shadows preserving warm hue
- shape: `--radius-sm: 12px` (inputs/small); `--radius-md: 20px` (cards); `--radius-lg: 24px` (large panels); `--radius-pill: 9999px` (pills); `--shadow-sm` whisper multi-layer (`rgba(0,0,0,0.075) 0px 0px 0px 0.5px inset, rgba(0,0,0,0.06) 0px 0px 0px 1px, rgba(0,0,0,0.04) 0px 4px 4px`); `--shadow-md` elevated warm variant; `--shadow-warm: rgba(78,50,23,0.04) 0px 6px 16px`; half-pixel inset hairline (`0px 0px 0px 0.5px inset`); `--spacing-gap`; `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; CSS-only waveform (`scaleY` staggered keyframe animation on flex divs, `aria-hidden="true"`); pause waveforms and remove transforms under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `<link>`; `Inter` (400, 500) -> `--font-base`; `Hanken Grotesk` (300, 500, 700; `Figtree` 300 alt) -> `--font-display` (replaces non-Google Waldenburg/WaldenburgFH; ignore `system-ui` except final fallback)
- scale: hero display 48px, weight 300, line-height 1.08, letter-spacing -0.96px (fluid `clamp()`); Inter body letter-spacing +0.14px to +0.18px; hero and pricing CTAs use bold UPPERCASE display font
- icons: Google Material Symbols Outlined (`mic`, `graphic_eq`, `waves`, `record_voice_over`, `auto_awesome`, `translate`, `check`, `close`, `expand_more`, `menu`, `dark_mode`, `light_mode`, `play_arrow`, `arrow_forward`); no inline `<svg>` or local icon files

## COMPONENT OVERRIDES
- btn: `border-radius: var(--radius-pill)`; `.btn--primary` (`#000` fill, white text), `.btn--stone` (`--surface-stone` fill, `--shadow-warm`, half-pixel inset hairline), `.btn--ghost`, `.btn-danger`; bold UPPERCASE display font on hero and pricing CTAs
- card: whisper surface (`--bg-primary`/`--bg-secondary`, `1px solid var(--border-default)`, `--shadow-sm`, `--radius-md: 20px`); hover `translateY(-2px)` + elevated shadow; `.card--skeleton` shimmer (demonstrated in modal loading) and empty state
- other: Tailwind (`@layer`/`@apply`) or clean custom CSS with strict BEM; `.input-group` (`--radius-sm: 12px`); demo modal (`role="dialog"`, `aria-modal`, `--z-modal`, skeleton loading before content) opened from Final CTA; toasts at `--z-toast` with `aria-live`

## SECTIONS
- header: sticky slim glass (backdrop blur over near-white canvas), wordmark, links (Features, How It Works, Pricing, FAQ), theme toggle, primary pill CTA; mobile `menu` icon -> dropdown panel (`--z-dropdown`)
- hero: 48px/300 display headline on ultra-realistic AI voices; airy Inter subheadline; primary black pill + warm-stone secondary pill; pure CSS animated audio waveform (`aria-hidden`); optional floating voice-preview whisper card
- features: 3 cards (Material icon in warm-stone chip, title, 2-3 line copy: ultra-realistic speech synthesis, multilingual voices, instant voice cloning)
- how_it_works: 3 steps (`01 / 02 / 03`) with icons and connecting hairline (type/paste script -> choose voice -> generate/download)
- testimonials: 3 quote cards (stretch-align allowed), CSS monogram initials chip (no external images), English name and role
- pricing: 3 tiers (Free, Creator, Pro); middle tier highlighted ("Most popular" badge, elevated shadow); `check` icons; CTAs exercise all button variants and states
- faq: 5-6 Q&As in accessible accordion (`details`/`summary` or `aria-expanded` buttons), rotating `expand_more`
- cta: weight-300 display statement + email capture form (loading -> inline success/error) + "See it in action" button opening demo modal + toast/live feedback
- footer: link columns (Product, Company, Resources, Legal), Material Symbol social icons, English copyright and small print

## DO / DONT
- do: keep light mode flagship while supporting full dark studio toggle; restrict `#777169` to large/muted text only (body secondary uses `#4e4e4e`)
- dont: use SVG for audio waveforms (CSS flex divs only); load Waldenburg or local/non-Google fonts; clone ElevenLabs branding or copy
