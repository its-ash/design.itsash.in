# THEME: Crypto Exchange Plataforma
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Futuristic neon-cyber crypto exchange; deep space-violet dark default with neon cyan, electric blue, and neon green glows over subtle grid and radial glow gradients
- brand: Realistic English crypto-exchange copy (BTC/ETH tickers, live-style prices, trader names, volume stats); no lorem ipsum or placeholder metrics

## TOKENS
- dark: default theme; `--bg-primary: #0A0A1A`; `--bg-secondary: #1A0A2E`; `--primary: #00FFFF` (Neon Cyan); `--secondary: #3B82F6` (Electric Blue); `--accent: #00FF88` (Neon Green); `--text-primary: #FFFFFF`; `--text-secondary: rgba(255,255,255,0.6)`; `--text-success: #00FF88`; `--text-error: #FF4D6D`; `--border-default: rgba(0,255,255,0.15)`; `--border-success`; `--border-error`; `--glow-cyan: 0 0 20px rgba(0,255,255,0.15)`
- light: `.light` class + `prefers-color-scheme: light` fallback; `--bg-primary: #fefefe`; soft lavender `--bg-secondary`; `--text-primary: #1A0A2E`; contrast-adjusted cyan `--primary: #00B8B8` for text and links on light surfaces
- shape: `--radius-sm: 8px`; `--radius-md: 12px`; `--radius-lg: 20px`; `--shadow-sm`; `--shadow-md`; `--spacing-gap`; `--z-dropdown`; `--z-modal`; `--z-toast`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4, 0, 0.2, 1)`

## TYPOGRAPHY & ICONS
- fonts: `Inter` (400, 600, 800) via Google Fonts `<link>` bound to `--font-base`
- scale: hero headline `text-shadow: 0 0 10px rgba(0,255,255,0.5)`
- icons: Google Material Symbols only; single exception is one inline `<svg>` for the hero animated line chart

## COMPONENT OVERRIDES
- btn: hover neon glow `box-shadow: 0 0 20px rgba(0,255,255,0.4)` + brightness shift; active `transform: scale(0.97)`; `.btn-danger` error-red styling in both themes
- card: `--bg-secondary` surface, `--border-default` border, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + neon shadow shift; `:focus-within` neon border highlight
- other: newsletter input group pairs state colors with Material Symbol valid/invalid icons and `aria-live="polite"` error container; FAQ uses CSS-animated `<details>`/`<summary>` or ARIA accordion

## SECTIONS
- header: sticky navbar with blurred backdrop on scroll; logo, nav links, theme toggle (`aria-pressed`, `aria-label`), "Sign Up" CTA
- hero: neon-glow headline, subheadline, dual CTAs ("Start Trading" primary neon-cyan glow, "View Markets" ghost), single inline `<svg>` line chart (neon cyan stroke, CSS `stroke-dashoffset` draw-in + pulsing glow), live-style stats strip (24h Volume, Active Traders, Assets Listed)
- features: 3 cards (Security/cold storage, Wallets/multi-chain, Trading/real-time charts & low fees) with Material Symbol icon, title, description, neon-glow hover
- how_it_works: 3 visually connected numbered steps (Create Account, Deposit Funds, Start Trading) with Material Symbol icons and scroll-into-view micro-animations
- testimonials: 3 quote cards with avatar initials, name, role, Material Symbol star ratings
- pricing: 3 tiers (Basic, Pro, Enterprise); middle tier highlighted with neon border and "Most Popular" badge; price, feature list, CTA button per tier
- faq: keyboard-operable CSS-animated open/close accordion
- cta: full-width Final CTA with neon glow background gradient, headline, primary button (newsletter signup here or in footer)
- footer: brand blurb, 4 link columns (Product, Company, Legal, Support), Material Symbols social icons, copyright

## DO / DONT
- do: default to dark mode (`#0A0A1A`) with `localStorage` + `prefers-color-scheme` persistence; disable glows, transforms, and chart stroke animation under `prefers-reduced-motion`; keep grid/glow gradient backgrounds
- dont: never use raw inline SVGs or local icon files outside the single hero line chart `<svg>`; never place `#00FFFF` text on `#fefefe` light surfaces (use `#00B8B8`); never include lorem ipsum or generic placeholder tokens
