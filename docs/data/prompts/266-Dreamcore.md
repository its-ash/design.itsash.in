# THEME: Dreamcore
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: oneiric core (2020-present internet aesthetic, Retro & Pop); hazy surreal dreamlike scenes, nostalgic uncanny imagery, soft glow, impossible spaces, gently between comforting and unsettling (whisper of unease, never horror)
- brand: English copy, thematically Dreamcore (hazy, nostalgic, gently uncanny) yet clear and conversion-focused; picsum placeholders allowed only for unspecified hero/avatar imagery treated with hazy duotone/blur overlay

## TOKENS
- light: `:root`: `--color-bg: #f3e9f7`; `--color-surface: #fdf6ff`; `--color-surface-strong: #ecd9f2`; `--color-border: #d9b8e8`; `--color-text: #3a1f4d`; `--color-text-muted: #6d4a80`; `--color-primary: #c04fd6`; `--color-accent: #f4c96b`; `--color-glow: #ffe9a8`; `--bg-mist: radial-gradient(60% 50% at 20% 0%, #ffe9a8 0%, transparent 60%), radial-gradient(70% 60% at 90% 100%, #b8dfff 0%, transparent 55%), var(--color-bg)` (`background-attachment: fixed`); `--glow-ring: 0 0 0 6px rgba(255, 233, 168, 0.35)`; extend with `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; near-white `#fefefe` (never `#ffffff`)
- dark: "Night Dream" mode under `@media (prefers-color-scheme: dark)` and `.dark` (mandatory despite source light-only): derived deep indigo-violet bg, moonlit lavender surfaces, pale lilac text; brightened `--color-primary` for AA contrast; retain `--color-accent` and `--color-glow` as dream-light sources; retuned moonlit `--bg-mist` (glow becomes moonlight)
- shape: `--radius-sm: 10px`; `--radius-md: 18px`; `--radius-lg: 28px`; `--radius-pill: 999px`; `--shadow-sm: 0 2px 10px rgba(150, 70, 170, 0.14)`; `--shadow-md: 0 8px 28px rgba(150, 70, 170, 0.20)`; `--shadow-lg: 0 20px 50px rgba(150, 70, 170, 0.26)`; `--shadow-glow: 0 0 32px rgba(255, 233, 168, 0.55)`; `--space-*` scale + `--spacing-gap`; `--z-dropdown: 100`, `--z-modal: 200`, `--z-toast: 300`
- motion: `--transition-fast: 150ms`; `--transition-normal: 300ms`; `--ease-standard: cubic-bezier(0.2, 0, 0, 1)`; slow drifting transitions, gentle floating idle animations, disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Quicksand` (`--font-sans`, fallback `'Comic Neue', system-ui, sans-serif`) and `Cormorant Garamond` (`--font-display`, italic for oneiric headlines, fallback `'Playfair Display', serif`)
- scale: fluid `clamp()` from mobile to `--text-5xl`; subtle `text-shadow` halos on display headings only (never hurting AA contrast); oversized display type
- icons: Google Material Symbols (Rounded); `expand_more` rotating 180deg in FAQ; star icons with `aria-label`

## COMPONENT OVERRIDES
- btn: `.btn`, `.btn--primary`, `.btn--ghost`; pill radius; hover `--shadow-md` + `--glow-ring` + `translateY(-1px)`; `:focus-visible` `2px solid var(--color-primary)` with `outline-offset: 3px`; active `scale(0.97)`; `.btn--loading` / `[data-loading]`
- card: `.card` on `--color-surface`, `1px solid var(--color-border)`, `--radius-lg`, `--shadow-md` + `--shadow-glow`; hover `translateY(-2px)` + `--shadow-lg` + intensified glow; `focus-within` shifts border to `--color-primary`; `.card--skeleton` shimmer; `.card--empty`
- other: `.nav` sticky pill nav with glow halo; `.input` with `--color-primary` focus border + `--glow-ring`; `.badge` pill; BEM-lite (`.block`, `.block--modifier`, `.block__element`)

## SECTIONS
- header: sticky pill `.nav` with Material icon + wordmark, anchor links, theme toggle ("Switch to dark mode" / "Switch to light mode"), primary CTA
- hero: full-bleed `--bg-mist` scene with floating CSS glow orbs (`aria-hidden`, `pointer-events: none`); `.badge` pill above italic Cormorant Garamond `h1` (`clamp()`); Quicksand `--text-lg` `--color-text-muted` subhead; `.btn--primary` + `.btn` ghost CTA; optional hazy picsum visual inside `.card`
- features: 3 `.card`s (1 col -> 3 col >=768px) with glow Material icon chip/badge, `--text-xl` title, `--text-base` muted copy
- how_it_works: 3 steps numbered `01`, `02`, `03` in display font, connected by CSS dotted "dream-thread" line (hidden or vertical on mobile), Material icon, title, 1-2 sentence copy
- testimonials: 3 `.card`s with italic Cormorant Garamond quote, picsum circle or Material icon initial avatar, name + role, 5 Material star icons (`aria-label` rating); `.card--skeleton` defined for future async use
- pricing: 3 `.card`s (`--text-3xl` display price + `/month`, Material check list, CTA); middle `.card--featured` with elevated shadow, glow ring, `.badge` "Most Dreamed Of", `.btn--primary`
- faq: 5-6 Q&As accordion (`expand_more` rotating 180deg, `grid-template-rows: 0fr -> 1fr`)
- cta: full-width band with intensified mist + glow, display headline, email `.input-group` + `.btn--primary` + inline confirmation + toast
- footer: muted AA-safe text (`--color-text-muted`), secondary links (About, Dream Journal, Privacy, Terms, Contact), Material social icons, copyright, optional back-to-top link

## DO / DONT
- do: apply `--bg-mist` (`background-attachment: fixed`) on `body`; wrap nav/cards/primary buttons in soft glow halos; layer offset/floating elements ("impossible spaces")
- dont: use rigid grid-locked feel, horror imagery, `#ffffff`, inline SVG, local icon files, emoji-as-icons, or lorem ipsum
