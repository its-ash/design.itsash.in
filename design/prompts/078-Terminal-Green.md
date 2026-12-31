# THEME: Terminal Green
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 developer aesthetic; Dark Tech & Cyber; hacker-aesthetic, monospace CLI session interface; dark-only theme
- brand: 1 coherent fictional developer CLI tool (e.g. CLI-first deploy/setup tool); confident, terse, CLI-flavored voice (prompts, flags, command metaphors), clear English, zero lorem ipsum

## TOKENS
- light: NONE (explicit Dark-Only Theme Exception: no light palette, no `prefers-color-scheme` override, no theme toggle, no `localStorage` persistence)
- dark: `:root, .dark` on `<html>`: `--primary:#39d353` (Terminal Green: accents, cursor, links; light surface requiring `#0d1117` text); `--secondary:#238636` (Muted Green solid action); `--bg-primary:#0d1117` (GitHub Dark page bg); `--bg-secondary:#161b22` (Code BG: cards, panels, code blocks); `--text-primary:#e6edf3`; `--text-secondary:#8b949e`; `--text-success:#39d353`; `--text-error:#f85149`; `--border-default:#30363d`; `--border-success:#39d353`; `--border-error:#f85149`; GitHub Dark syntax tokens: `--syntax-keyword:#ff7b72`, `--syntax-string:#a5d6ff`, `--syntax-function:#d2a8ff`, `--syntax-comment:#8b949e`, `--syntax-constant:#79c0ff`
- shape: `--radius-sm:4px; --radius-md:6px; --radius-lg:8px`; `--shadow-sm:0 2px 8px rgba(0,0,0,0.35)`; `--shadow-md:0 8px 24px rgba(0,0,0,0.45)`; `--glow-primary:0 0 24px rgba(57,211,83,0.25)`; `--spacing-gap:1.5rem`; `--z-dropdown:1000; --z-modal:1100; --z-toast:1200; --z-scanlines:1300`; container ~1200px, clamp padding, collapse `<768px`; custom `style.css` (or Tailwind layout scaffolding only) with BEM
- motion: `--transition-fast:150ms; --transition-normal:150ms` (150ms mandate); `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `.cursor-blink` `blink 1s step-end infinite` (`50%{opacity:0}`); optional CSS `steps()` typing animation on first hero command; disable blink, typing, shimmer, transforms under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'JetBrains Mono','Courier New',monospace` ONLY (global: html, body, headings, buttons, inputs, footer; zero secondary font); Google Fonts weights `400,500,700,800`
- scale: fluid `clamp()` sizing; subheadline max-width ~65ch; `::selection{background:var(--primary);color:#0d1117}`; `:focus-visible{outline:2px solid var(--primary);outline-offset:2px}`
- icons: Google Material Symbols (Rounded or Outlined): `terminal`, `bolt`, `lock`, `code`, `check`, `close`, `content_copy`, `expand_more`, `menu`, `arrow_forward`, `error`, `progress`

## COMPONENT OVERRIDES
- btn: monospace, `--radius-sm`; `.btn--primary` bg `--primary`, color `#0d1117`, bold; `.btn--secondary` transparent, `1px solid var(--border-default)`, `--text-primary` (hover turns border & text `--primary`); `.btn--danger` border `--border-error`, text `--text-error`; `.btn--loading` green border spinner or rotating `progress` icon
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)`, green border shift, `--shadow-md` + `--glow-primary`; `:focus-within` border `--primary`; `.skeleton` linear-gradient shimmer
- other: `.scan-lines` fixed full-viewport `pointer-events:none; z-index:var(--z-scanlines); background:repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.1) 2px, rgba(0,0,0,0.1) 4px)`; `.terminal-border` `1px solid var(--border-default)`; `pre code` padding 16px, `--radius-md`, `overflow-x:auto`, classes `.tok-kw`, `.tok-str`, `.tok-fn`, `.tok-com`, `.tok-const`; `.input-group` `$` or `>` `::before` prompt prefix, focus `box-shadow:0 0 0 3px rgba(57,211,83,0.2)`; `.faq-item__question` green `>` `::before`, `expand_more` 180deg, `grid-template-rows: 0fr -> 1fr` 150ms; modal backdrop `rgba(0,0,0,0.7)` + `scale(0.97->1)`

## SECTIONS
- header: sticky `--z-dropdown`, `--bg-primary`, bottom border; prompt logo (`~/` + product, green accent); anchor links gain green color + `>` `::before` on hover; right primary CTA; `<768px` `menu`/`close` toggle opening `--bg-secondary` panel
- hero: centered flex col; bordered eyebrow badge `[ v2.0 - public beta ]`; `<h1>` with `.green-accent` words + `aria-hidden` `.cursor-blink` block cursor; dim subheadline (`~65ch`); CTA row (`.btn--primary` "Get Started" + install chip `$ npm install <product>` with `content_copy` -> `check` + `aria-live` "Copied to clipboard"); `.terminal-window` mockup (title bar with red/yellow/green CSS dots + `~/product - zsh`, body with syntax-highlighted CLI session + blinking cursor)
- features: `$ ls ./features` eyebrow + `<h2>`; 3 `.card` items with large green Material Symbol in bordered square chip, `<h3>`, dim desc, optional code tag
- how_it_works: `$ run --steps` eyebrow; 3 steps with large dim/green `01`/`02`/`03`, Material Symbol, title, desc, command chip (`npm install`, `<product> login`, `<product> deploy`), optional desktop dashed connector line
- testimonials: `$ git log --quotes` eyebrow; 3 `.card` terminal-output quotes, author row with 40px `.avatar` circle (`1px solid var(--primary)`, monospace initials), name, role/handle
- pricing: `$ <product> plans --list` eyebrow; 3 `.card` tiers (Free / Pro / Team): price + `/mo`, feature list (`check` green vs `close` dim), CTA (`.btn--primary` featured, `.btn--secondary` others); middle `.card--featured` has `--primary` border, `--glow-primary`, `[ MOST POPULAR ]` badge, subtle desktop elevation
- faq: `$ man <product>/faq` eyebrow + 5-6 `.faq-item` accordions
- cta: full-width `.terminal-window` panel, centered col, `<h2>` with green accent + blinking cursor, short dim copy, `$`-prefixed email `.input-group` + `.btn--primary` simulated submit
- footer: top border `--border-default`; brand block (logo, one-liner, `● all systems operational` with CSS green dot) + 2-3 link cols (Product, Resources, Company, hover turns green); bottom bar (`© 2025 <product> - MIT licensed.`, Privacy, Terms, text-only social links GitHub/X/Discord, optional `$ exit 0` easter egg)

## DO / DONT
- do: enforce 150ms transitions globally; keep `#0d1117` dark text on `#39d353` green buttons; implement clipboard copy with fallback + `aria-live`
- dont: never add light mode, theme toggle, or `localStorage` theme persistence; never use any font other than JetBrains Mono; never use inline SVGs, brand SVGs, or emoji icons
