# THEME: Architectural Portfolio Cinematic
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2025-2026 minimalist cinematic dark architectural portfolio (`#000000` bg / `#FFFFFF` text), glass morphism, pill tags, technical spec lists, two-page view switching (`Hero` <-> `Project` within single landing page).
- brand: `VIKTOR-O // MODERN ARCHITECT` (Page 1 title); `VK-01: React Engine` (bottom featured card); `PROJECT ENGINE` (Page 2 display title); pill tags `TS/JS`, `V1`, `Full-Stack`, `Cloud-Ready`.

## TOKENS
- light: `.light`/light-scheme override (`#fefefe` background, near-black text, inverted `::selection`), preserving glass-morphism and vignette effects.
- dark: default/native tokens (`@media (prefers-color-scheme: dark)` + `.dark` selector): `--primary: #ffffff`; `--bg-primary: #000000`; `--bg-secondary: rgba(255,255,255,0.05)`; `--text-primary: #ffffff`; `--text-secondary: rgba(255,255,255,0.6)`; `--text-label: rgba(255,255,255,0.4)`; `--border-default: rgba(255,255,255,0.2)`; `--border-hover: rgba(255,255,255,0.1)`; `--text-success`, `--text-error`, `--border-success`, `--border-error`.
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`; pill tags `border-radius: 9999px`; `::selection { background: #ffffff; color: #000000; }` (inverted in light).
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; two-page view switch `opacity 0.6s ease, transform 0.6s ease` (opacity + Y-offset via JS class toggle); `prefers-reduced-motion` disables video parallax and transitions.

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Orbitron` (`--font-display`, uppercase, tight tracking), `Space Grotesk` (`--font-base`), `JetBrains Mono` (`--font-mono`, counters, spec rows, pill tags, step numbers, attributions, copyright).
- scale: Page 2 `PROJECT ENGINE` Orbitron `line-height: 0.85` uppercase; Page 1 description Space Grotesk light `max-width: 450px`.
- icons: Google Material Symbols only; zero inline SVGs.

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn-danger` distinct in both themes; circular navigation arrow buttons with `rgba(255,255,255,0.2)` borders on Page 2.
- card: `.glass-card` (`background: rgba(255,255,255,0.05); backdrop-filter: blur(24px); -webkit-backdrop-filter: blur(24px); border: 1px solid rgba(255,255,255,0.2)`).
- other: `.pill-tag` (`border: 1px solid rgba(255,255,255,0.2); border-radius: 9999px`, small `--font-mono`); `.spec-row` (labels `rgba(255,255,255,0.4)`, values white, thin `rgba(255,255,255,0.2)` row dividers); Tailwind CSS (CDN or build) mapped to CSS variables/reusable classes with one consistent naming convention; "Read More" project detail modal.

## SECTIONS
- header: top-right `--font-mono` `1/01` counter with thin progress line (`2/02` on Page 2) + `Next Project` mono button + theme toggle (`aria-pressed`, `aria-label`, `localStorage` + `prefers-color-scheme`).
- hero: Page 1; full-screen looping futuristic architecture MP4 video (`muted playsinline loop preload="auto"` + `poster`); desktop radial vignette `radial-gradient(ellipse at center, transparent 30%, rgba(0,0,0,0.7) 100%)`; mobile (`max-width: 768px`) video top half only (`height: 50vh`) with `linear-gradient(to bottom, transparent, #000000)` bottom fade; `VIKTOR-O // MODERN ARCHITECT` Orbitron uppercase tight tracking; Space Grotesk light description (`max-width: 450px`); right-column `.spec-row` technical specs (`Stack`, `Logic`, `Uptime`, `Scale`); bottom `.glass-card` (`VK-01: React Engine` + `View Project` button); bottom-right `.pill-tag` row (`TS/JS`, `V1`, `Full-Stack`, `Cloud-Ready`).
- features: 3 `.glass-card`s with Material Symbol, Orbitron heading, Space Grotesk description.
- how_it_works: 3 steps (`01`, `02`, `03` in `JetBrains Mono`) with thin border separators.
- testimonials: `.glass-card`s with quote, name, role, `--font-mono` attribution.
- pricing: 3 tiers; middle tier highlighted (elevated `.glass-card`, `Most Popular` `.pill-tag`), feature list, CTA button.
- faq: `<details>/<summary>` or ARIA accordion with smooth height/opacity transitions.
- cta: full-width glass panel, large Orbitron headline, primary button (plus optional email capture `.input-group`).
- footer: secondary links, Material Symbol social icons, `--font-mono` copyright line.
- extra: Page 2 (`Project` view toggled via `View Project` / `Next Project` / `Back Home`) with `2/02` counter + progress line, `Back Home` arrow Material Symbol button, massive `PROJECT ENGINE` Orbitron title (`line-height: 0.85` uppercase), right-aligned React engine summary + `Read More` link (opens modal), `01 CORE ARCHITECTURE` & `02 PERFORMANCE METRICS` blocks with uppercase mono subtext, circular arrow nav buttons + meta-info block.

## DO / DONT
- do: clamp mobile (`max-width: 768px`) hero video to `50vh` top-half with bottom-fade gradient; apply `JetBrains Mono` to counters, spec lists, pill tags, step numbers, and attributions; keep one consistent naming convention.
- dont: use inline SVGs; mix naming conventions; omit the light-theme override preserving glass-morphism and vignette effects.
