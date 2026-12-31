# THEME: Letters Medical-Aspirational Monochrome
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: light, medical-aspirational, 99% monochrome; pure white canvas, near-black ink, full-bleed blue sky hero gradient, dark pill CTAs, floating cards on ultra-soft blue-tinted atmospheric shadows, surgical blue strictly for micro-accents
- brand: fictional brand, product, and copy; NEVER use "Letters", its logo, trademarks, or product names

## TOKENS
- light: `--color-obsidian: #070709` (`--primary`, text & all filled CTAs); `--color-paper-white: #ffffff` (canvas & card bg); `--color-cloud-gray: #f5f5f5` (alt section bg); `--color-sky-tint: #d7e6f5`; `--color-charcoal: #60606c` (`--secondary`, supporting text); `--color-slate: #8b8b8b` (dropzone hover border); `--color-ink: #151515`; `--color-surgical-blue: #2597d0` (icons, waveforms, accents `<24px` only); `--color-sky-gradient: linear-gradient(180deg, #779bc1 0%, #9abfda 58%, #cbdcec 100%)` (hero ONLY); hairlines `#000` / `#bebecc`; semantic `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`
- dark: `@media (prefers-color-scheme: dark)` + `.dark`; seamless bg/text switching with paired contrast
- shape: base `4px`; max-width `1200px`; section gap `80-120px`; card padding `40-48px`; element gap `12-16px`; radii: `--radius-sm: 8px` (icons), `--radius-md: 12px` (inputs, dropzone, audio player), `--radius-lg: 18px` (cards; `32-48px` large cards), `--radius-pill: 100px` (buttons, tags, chips); shadows (never `>0.1` opacity on cards): `--shadow-subtle`, `--shadow-subtle-2`, `--shadow-subtle-3`, `--shadow-xl`, `--shadow-button` (`rgba(36,36,40,0.1) 0 1px 2px, rgba(36,36,40,0.09) 0 3px 3px, rgba(36,36,40,0.05) 0 6px 4px, rgba(36,36,40,0.01) 0 11px 4px`), `--shadow-feature-card` (`rgba(16,55,132,0.03) 0 17px 37px, rgba(16,55,132,0.03) 0 67px 67px, rgba(16,55,132,0.02) 0 150px 90px`); `--spacing-gap`, `--z-dropdown/modal/toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; card hover `translateY(-2px)`; btn active `scale(0.97)`

## TYPOGRAPHY & ICONS
- fonts: `--font-base`: Google Fonts substitute for `Open Runde` (`Inter Tight`, `General Sans`, or `Manrope`), OpenType `'ss01' on`; `--font-inter`: `Inter` (nav/UI); `--font-handwritten`: `Caveat` or `Kalam` (decorative "Before" document card only)
- scale: Display `80px` / `0.90` / `-0.04em` / `600`; Heading `44px` / `1.10` / `-0.04em` / `600`; Subheading `28px` / `1.20` / `-0.04em` / `600`; Body `16-18px` / `1.40-1.49` / `-0.01em` / `400`; Caption `12px` / `1.20` / `-0.01em` / `500`
- icons: Google Material Symbols (`<link>`); `#2597d0` inside pill tags, upload dropzone, checkmark tags, inline heading accents; zero inline SVGs or local files

## COMPONENT OVERRIDES
- btn: Primary Pill (`100px` radius, `12-16px 24px` padding, `#070709` bg, white text, `14-16px` weight 500, `-0.01em`, `--shadow-button`); Outlined Ghost Pill (transparent, `1px` `#000` or `#bebecc` border, `14px` weight 500, `#070709` text)
- card: Feature Card (`#ffffff`, `18-32px` radius, `40-48px` padding, `--shadow-feature-card`, pill tag + `28-44px` weight 600 heading + `#60606c` copy)
- other: Pill Tag/Chip (`100px` radius, `4-6px 10-14px` padding, white bg, `1px` black border, `#2597d0` icon + `12-14px` weight 500 `#070709` label); Upload Drop Zone (`1px` dashed `#bebecc`, `12px` radius, `16px` padding, centered `#2597d0` icon + `12px` label, hover `#8b8b8b`); Waveform Audio Player (white card, `12px` radius, `16px` padding, `#2597d0` horizontal waveform + play/pause dot); Before/After Document Card (2 overlapping rotated white cards, `12-18px` radius, top pill tag with `#2597d0` checkmark; Before `--font-handwritten`, After `--font-base`); Section Heading Block (centered `28-44px` weight 600 `-0.04em` `#070709`, optional inline `#2597d0` number/emoji, no subtitle)

## SECTIONS
- header: sticky white bar, `1px` bottom border; left wordmark + icon; center links (`Inter` `14px` weight 500, `#070709`); right ghost "Login" + filled `#070709` pill "Sign up"
- hero: full-bleed `--color-sky-gradient`; centered 2-line headline (`80px` weight 600, `0.90` leading, `-0.04em`, white, `20-28px` gap); centered subtext (`16-18px` weight 400, `1.49` leading, `-0.01em`, `rgba(255,255,255,0.9)`, max-width `~480px`); filled `#070709` pill CTA
- features: centered section heading + 3 feature cards in 2-col grid (with upload dropzone, waveform player, and before/after document card motifs)
- how_it_works: 3 steps with icons and short descriptions
- testimonials: 3 testimonial cards
- pricing: 3 tiers
- faq: accordion-style questions
- cta: centered headline + `#070709` pill CTA on `#ffffff` or `#f5f5f5`
- footer: secondary links, logo, copyright

## DO / DONT
- do: `100px` radius for all buttons/tags/pills; `80px` weight 600 `-0.04em` `0.90` leading display headings; `#070709` for all filled CTAs; `--color-sky-gradient` ONLY on hero band (others `#ffffff` or `#f5f5f5`); `#2597d0` ONLY for icons, waveforms, accents `<24px`; blue-tinted `--shadow-feature-card`; center-align section headings and hero text; `40-48px` feature card padding
- dont: never chromatic CTA backgrounds; never flatten letter-spacing on large headings; never apply sky gradient below hero; never card shadow opacity `>0.1`; don't pair Open Runde with Helvetica/Roboto; never use `--font-handwritten` for functional UI; don't place white cards on sky gradient without padding; avoid `#2597d0` for text `>2` words
