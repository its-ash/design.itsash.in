# THEME: Replicate Blaze Gallery
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2024-2026 explosive AI model playground & developer community (Replicate-inspired); explosive orange-red-magenta-pink gradient anchored on `#ea2804`; massive heavy display type up to 128px; 100% pill geometry (`9999px`) on everything; `#202020`/`#ffffff` high contrast; dotted-underline links; green status badges; lowercase voice; 128px closing manifesto.
- brand: "blaze" (`blaze/` model namespace, e.g., `blaze/flux-pro`); direct, plain, confident, lightly playful English developer-community copy.

## TOKENS
- light: canonical default (source marks dark "not recommended", light primary): `--primary: #ea2804`; `--secondary: #dd4425`; `--gradient-hero: linear-gradient(115deg, #ffb03a 0%, #ea2804 38%, #d6249f 72%, #ff7ab8 100%)`; `--bg-primary: #ffffff` (brand exception); `--bg-secondary: #f5f5f5`; `--bg-dark: #202020` (permanent dark sections in BOTH themes); `--surface-dark: #24292e`; `--text-primary: #202020`; `--text-secondary: #646464`; `--text-on-dark: #ffffff`; `--text-muted-dark: #bbbbbb`; `--text-success: #1f7a50` (AA darkened from `#2b9a66`); `--text-error: #c92102` (AA darkened from `#ea2804`); `--border-default: #bbbbbb`; `--border-success: #2b9a66`; `--border-error: #ea2804`; `--status-green: #2b9a66`.
- dark: `.dark` + `@media (prefers-color-scheme: dark)` + `localStorage` key `blaze-theme`: `--primary: #ff4a26`; `--secondary: #ff6b47`; `--bg-primary: #202020`; `--bg-secondary: #24292e`; `--text-primary: #ffffff`; `--text-secondary: #bbbbbb`; `--text-success: #4cc98a`; `--text-error: #ff6b4a`; `--border-default: #3d4247`; `--border-error: #ff4a26`; `--shadow-sm: 0 2px 8px rgba(0,0,0,0.4)`; `--shadow-md: 0 10px 28px rgba(0,0,0,0.55)`; permanent `--bg-dark` sections keep `#202020` and differentiate via `--surface-dark` panels or `--border-default` outlines.
- shape: all-pill mandate `--radius-sm: 9999px`; `--radius-md: 9999px`; `--radius-lg: 9999px` (zero sharp corners anywhere); `--shadow-sm: 0 2px 8px rgba(32,32,32,0.08)`; `--shadow-md: 0 10px 28px rgba(32,32,32,0.16)`; `--spacing-gap: 1.5rem`; `--z-dropdown: 100`; `--z-modal: 1000`; `--z-toast: 1100`.
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.4,0,0.2,1)`; Tailwind CDN allowed for structural flex/gap/padding/responsive utilities only (no inline `tailwind.config`, no arbitrary `bg-[#...]` values).

## TYPOGRAPHY & ICONS
- fonts: `--font-display: 'Archivo', system-ui, sans-serif` (700/800/900; replaces `rb-freigeist`); `--font-base: 'Inter', system-ui, sans-serif` (400/500/600; replaces `basier-square`); `--font-mono: 'JetBrains Mono', ui-monospace, monospace` (400/500/700).
- scale: display weight 700-900, hard cap 128px via `clamp(3rem, 9vw, 8rem)`, tracking `-0.02em` to `-0.04em`, line-height `0.95-1.1`; enforce `text-transform: lowercase` on `.tag`, `.badge`, and kicker classes (also lowercase in DOM).
- icons: Google Material Symbols Rounded only (`dark_mode`/`light_mode`, `progress`, `check`, `expand_more`).

## COMPONENT OVERRIDES
- btn: pill (`9999px`); primary filled `--bg-dark` / `--text-on-dark`; secondary `1.5px --border-default`; focus `outline: 2px solid var(--primary); outline-offset: 3px`; `.btn--danger` filled `--primary` red (not outlined, stays distinct from brand red accents).
- card: pill (`9999px`), `--bg-secondary` (or `#ffffff` + `--border-default`), `--shadow-sm`, hover `translateY(-2px)` + `--shadow-md`; failed media falls back to `--gradient-hero` tile with model `alt` name.
- other: `.link-dotted` (`underline dotted`, `--primary` color, `4px` offset, solid on hover); green `.badge` (`--status-green` dot + `--text-success` lowercase text); `.code-card` (`--bg-dark`, JetBrains Mono, green prompt dot, copy button with full state matrix); pill `<input>` requires `>=1.25rem` horizontal padding; NO modals in this deliverable.

## SECTIONS
- header: floating sticky pill (`--bg-primary`, `--shadow-md`, `--z-dropdown`); lowercase "blaze" wordmark, dotted-underline lowercase links (features, how it works, pricing, faq), pill theme toggle, primary pill CTA "start building"; mobile pill hamburger drawer.
- hero: full-bleed `--gradient-hero`, `min-height: 88vh`, centered flex column; Archivo 800 `clamp(3rem, 9vw, 8rem)` lowercase H1; Inter subcopy inside `--bg-dark` ~85% overlay pill for AA; primary filled pill + white-outlined pill CTAs; `--bg-dark` JetBrains Mono API `.code-card` with copy btn; lowercase `.tag` row ("text-to-image", "llms", "video", "audio"); green "all systems operational" badge; bottom horizontally scrollable (`overflow-x: auto`) model gallery strip with pill `picsum.photos/seed/<model-id>/600/400` thumbnails (`loading="lazy"`), mono lowercase `blaze/*` id, tag, green status badge.
- features: 3 pill cards (one-line api, scale to zero, community models); gradient-tinted pill icon chip, lowercase kicker, ~1.5rem display title, copy.
- how_it_works: 3 steps connected by dotted CSS line on desktop; gradient-filled pill number chip, lowercase step tag (`01 pick a model`, `02 run one line`, `03 ship it`), title, copy; step 2 includes inline mono code `replicate.run("blaze/flux-pro")`.
- testimonials: 3 pill cards; circular pill seeded picsum avatar, quote, name, `.link-dotted` handle.
- pricing: 3 pill tiers (`explorer / $0`, `builder / from $9/mo + usage`, `team / custom`); `.card--featured` middle tier inverted `--bg-dark` / `--text-on-dark` with `--gradient-hero` "most popular" pill badge; heavy display prices, `check` lists, full-state CTAs.
- faq: 5-6 pill accordion items (what is blaze, pricing, gpus, commercial use, running models, api access); button summary + rotating chevron.
- cta: permanent `--bg-dark` closing manifesto; exact headline "imagine what you can build." in Archivo 800 `clamp(3rem, 9vw, 8rem)` with `--gradient-hero` `background-clip: text`; pill email capture -> loading -> success + bottom-center `--z-toast` pill toast (~4s).
- footer: permanent `--bg-dark`; brand + blurb, lowercase link groups (product, resources, company) + secondary links (privacy, terms, status, security, github) with `.link-dotted`, green "all systems operational" badge, 44px Material pill social buttons, lowercase copyright.

## DO / DONT
- do: apply `9999px` pill radius on every element (buttons, cards, inputs, badges, tags, avatars, navbar, code card, image frames); place small text over `--gradient-hero` inside `--bg-dark` ~85% pill; keep permanent dark sections (`hero`, `cta`, `footer`) on `--bg-dark` in both themes.
- dont: never use sharp corners anywhere; never add modals; never use arbitrary Tailwind brackets (`bg-[#...]`); never place small white body text directly on `--gradient-hero` without a dark overlay pill.
