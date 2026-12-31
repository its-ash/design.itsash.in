# THEME: Cinematic Immersive Entertainment (Dark Tech & Cyber)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: cinematic, engaging, personalized 2026+ interactive storytelling; Dark Tech & Cyber blend (pure black surfaces, streaming-red glow, bold condensed type, neon red/purple glows, faint grid/scanline textures, mono tech labels)
- brand: next-gen streaming platform launching a fictional AI-powered interactive series; invent short brand name (e.g. "Plotline", "Chronica") and series title (e.g. "Signal Lost"); realistic English copy only (no lorem ipsum); CSS-gradient + display-type covers (no external cover images); hero video `assets/series-background.mp4` with `poster` and always-rendered gradient fallback

## TOKENS
- light: none; dark-only theme (`color-scheme: dark`, no light palette, toggle, or light media query; any hypothetical light surface must use `#FEFEFE`, never `#FFFFFF`, with dark text)
- dark: `--primary:#E50914`, `--primary-hover:#F40612`, `--secondary:#FFD700` (ratings, premium, "AI Recommends" chips), `--accent-purple:#800080` (AI/storytelling decorative only), `--accent-blue:#0000FF` (cyber decorative only), `--bg-primary:#000000`, `--bg-secondary:#222222` (cards, surfaces, modal), `--text-primary:#FFFFFF` (text only, never bg), `--text-secondary:#CCCCCC`, `--text-success:#2ECC71`, `--text-error:#FF5252`, `--border-default:#333333`, `--border-error:#FF5252`, `--border-success:#2ECC71`; effects `--glow-red:0 0 10px rgba(229,9,20,0.5)`, `--shadow-inset:inset 0 0 20px rgba(0,0,0,0.7)`, `--shadow-sm:0 2px 8px rgba(0,0,0,0.5)`, `--shadow-md:0 8px 24px rgba(0,0,0,0.7)`, `--blur-panel:blur(10px) saturate(1.5)`; input focus ring `0 0 0 3px rgba(229,9,20,0.35)`; modal backdrop `rgba(0,0,0,0.8)`
- shape: `--radius-sm:4px`, `--radius-md:8px`, `--radius-lg:16px`, `--spacing-gap:1.5rem`; `--z-dropdown:1000`, `--z-modal:2000`, `--z-toast:3000`; Flexbox layout (`align-items:center` default; declared exceptions: `.input-group` stretch, card feature/price lists & footer link columns `flex-start`)
- motion: `--transition-fast:0.2s ease-in-out`, `--transition-normal:0.4s ease-in-out`, `--ease-standard:ease-in-out`; explicit-property transitions only (never `all`); `prefers-reduced-motion` pauses/fades hero video to poster/gradient and disables transforms/reveals

## TYPOGRAPHY & ICONS
- fonts: `--font-display:"Bebas Neue","Helvetica Neue",Arial,sans-serif` (hero, section/cover titles); `--font-base:"Inter","Helvetica Neue",Arial,sans-serif` (body/UI); `--font-mono:"JetBrains Mono",monospace` (eyebrows, step numbers, badges); `"Helvetica, Arial, sans-serif"` strictly fallback only
- scale: fluid `clamp()` sizing; display `h1` uses `text-shadow:var(--glow-red)`; `--primary` text on `#000000` allowed large-only (`>=24px` or `>=18.66px` bold); bold labels on `--primary` buttons
- icons: Google Material Symbols Rounded (`material-symbols-rounded`); glyphs: `play_arrow`, `auto_awesome`, `smart_toy`, `movie`, `tune`, `star`, `check`, `close`, `add`, `arrow_forward`, `mail`, `expand_more`, `menu`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--primary`, white bold text, `--glow-red` hover); `.btn--ghost` (transparent, `1px solid var(--text-secondary)`, `--blur-panel`); `.btn--gold` (`--secondary` bg, black text); `.btn--danger` (distinct error-red border/fill + icon on black); `:focus-visible` `2px solid var(--secondary)` `outline-offset:2px`
- card: `--bg-secondary`, `1px solid var(--border-default)`, `--radius-lg`, `--shadow-sm`, `--spacing-gap` gaps; hover `translateY(-2px)` + `--shadow-md` + border glow; `:focus-within` border `--primary`
- other: custom CSS only (no framework; classes `.video-background`, `.dynamic-cover-hover`); `.input-group` focus `border-color:var(--primary)` + `0 0 0 3px rgba(229,9,20,0.35)`; `.modal` trailer dialog `min(90vw,800px)`, `rgba(0,0,0,0.8)` + `--blur-panel` (solid `@supports` fallback), `--bg-secondary`, `--radius-lg`, `--shadow-md`, pauses video on close

## SECTIONS
- header: fixed, transparent over hero; `.header--scrolled` adds `--blur-panel`, dark fill, bottom border; typographic logo with red accent; nav links (Features, How It Works, Testimonials, Pricing, FAQ), compact `.btn--primary` CTA; mobile `menu` drawer
- hero: `min-height:100svh`; `.video-background` (`<video autoplay muted loop playsinline>` `assets/series-background.mp4` + `poster` + gradient legibility overlay); `--font-display` `h1` with `--glow-red`; mono eyebrow; personalization tagline ("An interactive series that adapts to you"); `.btn--primary` "Start Watching" (`play_arrow`) + `.btn--ghost` "Watch Trailer" (opens modal); "AI Pick for You" glass chip (`auto_awesome`, backdrop blur); row of 4-5 "Selected for You" dynamic covers (CSS gradients + Bebas Neue titles, `.dynamic-cover-hover` `scale(1.05)` + red glow + `play_arrow` overlay, `.covers-list:hover .cover:not(:hover)` `filter:blur(2px); opacity:0.6`); animated scroll cue; staggered entrance
- features: 3 `.card`s with Material icon + `h3` + copy: AI-Driven Storytelling (`auto_awesome`, purple glow), Interactive Choices (`tune`, red accent), Cinematic 4K Streaming (`movie`, gold accent)
- how_it_works: semantic `<ol>` 3 steps (01 Create your profile, 02 The AI learns your taste, 03 Choose your path), mono step numbers, icons, desktop pseudo-element connector line, stacked mobile
- testimonials: 3 `.card--testimonial`s with quote, gold `star` row (`aria-label="Rated 5 out of 5 stars"`), initials avatar circle, name + role
- pricing: 3 tiers (Viewer, Director, Studio); middle `.pricing__tier--popular` with "Most Popular" badge, red border + glow, slight scale-up, gold "AI Recommends" chip; price, `flex-start` feature list (`check` icons), CTA showing loading -> success state
- faq: 5-6 items; `.faq__question` (`aria-expanded`) + rotating `expand_more` chevron + `.faq__answer` smooth height transition, one panel open at a time
- cta: full-width band with red radial glow, blurred glass panel, `--font-display` headline, `.input-group` email capture + `.btn--primary` "Get Early Access" (inline confirmation + optional `--z-toast` toast)
- footer: `--bg-secondary` with top border, brand mark, 4 `flex-start` link columns (Product, Company, Support, Legal), Material social icons, dynamic-year copyright

## DO / DONT
- do: keep dark-only (`color-scheme: dark`); hand-write custom CSS (`style.css`) with Flexbox `align-items:center` default and declared exceptions; build covers via CSS gradients + Bebas Neue; transition explicit properties at `0.4s ease-in-out`
- dont: add light mode, theme toggle, or CSS frameworks (no Tailwind); use `#FFFFFF` as background; use `#800080` or `#0000FF` for text or meaning-bearing icons; use `#E50914` for small body text on black; use external cover images, inline SVGs, emoji icons, or `transition:all`
