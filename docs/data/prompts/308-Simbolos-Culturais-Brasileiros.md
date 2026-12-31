# THEME: Brazilian Cultural Symbols
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 2026+ Cultural Immersion; authentic, engaging, visual, traditional, diverse, local; stylized maps with landmark pins, festival and cuisine imagery, map-unfolding section reveals, gold-yellow and flag-green accents
- brand: Fictional Brazilian cultural tourism platform; 100% English copy (no lorem ipsum); Brazilian place names allowed as proper nouns (Rio de Janeiro, Salvador, Olinda, Paraty, Ouro Preto, Lencois)

## TOKENS
- light: `:root`: `--primary: #FFD700` (Gold Yellow); `--secondary: #009739` (Flag Green); `--accent-sky: #87CEEB` (decorative map water/illustration only, never text); `--accent-earth: #8B4513` (Earth Brown); `--accent-coral: #FF6F61` (festive accents/hover); `--accent-orange: #CC5500` (festival/cuisine accents, focus rings); `--accent-purple: #8A2BE2` (rare badge highlight); `--bg-primary: #FEFEFE` (never `#FFFFFF`); `--bg-secondary: #FBF3E3` (warm cream); `--bg-inverse: #8B4513`; `--text-primary: #8B4513`; `--text-secondary: #5D4033`; `--text-inverse: #FBF3E3`; `--text-on-gold: #3E2210`; `--text-success: #00732F`; `--text-error: #B3261E`; `--border-default: #EAD9BC`; `--border-accent: #FFD700`; `--border-error: #D9483B`; `--border-success: #009739`; `--shadow-sm: 0 2px 8px rgba(59, 35, 14, 0.08)`; `--shadow-md: 0 10px 28px rgba(59, 35, 14, 0.16)`
- dark: client override ships light-mode-only; define complete `.dark` token overrides as dormant foundation only; do NOT implement `prefers-color-scheme` media query, nav toggle, or `localStorage` persistence
- shape: `--radius-sm: 6px`; `--radius-md: 12px`; `--radius-lg: 24px`; `--spacing-gap: 1.5rem`; `--z-dropdown: 1000`; `--z-modal: 2000`; `--z-toast: 3000`
- motion: `--transition-fast: 220ms ease`; `--transition-normal: all 0.6s ease-in-out` (section/map-unfold reveals); `--ease-standard: ease-in-out`; `.map-unfold-transition` clip-path/transform reveal activated by IntersectionObserver `.is-visible`; reduced motion disables transforms/unfolds (opacity fade or none)

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Lora` (serif, `--font-display`: headings, brand wordmark, italic testimonial quotes); `Poppins` (sans-serif, `--font-base`: body, UI, 600 buttons)
- scale: fluid `clamp()` display typography; mobile collapse below 768px
- icons: Google `Material Symbols Rounded`; glyphs: `tour`, `location_on`, `map`, `travel_explore`, `festival`, `celebration`, `restaurant`, `local_dining`, `music_note`, `theater_comedy`, `forest`, `beach_access`, `landscape`, `hiking`, `photo_camera`, `star`, `check`, `close`, `expand_more`, `arrow_forward`, `mail`, `public`, `record_voice_over`

## COMPONENT OVERRIDES
- btn: `.btn-primary` (Flag Green `--secondary` fill, white text, `--radius-md`, Poppins 600); Gold variant in Final CTA (`--primary` `#FFD700` fill, `--text-on-gold` `#3E2210` text); `.btn-secondary`; `.btn-ghost`; `.btn-danger` (deepened Coral); focus ring `--accent-orange` or `--primary`; border-based CSS spinner
- card: `.card`, `.feature-card`, `.testimonial-card`, `.pricing-card`; `--bg-secondary`/`--bg-primary`, 1px `--border-default`, `--radius-lg`, `--shadow-sm` -> `--shadow-md` on hover `translateY(-2px)`; gold border on `:focus-within`; `.card--skeleton` & `.card--empty` defined
- other: mandatory exact classes `.stylized-map`, `.cultural-icon`, `.map-unfold-transition`; kebab-case semantic naming throughout (`.btn-primary`, `.faq-item`, `.input-group`); Hero `.modal` (centered flex, semi-transparent Earth Brown backdrop, `close` icon, `--z-modal`); every `<section>` enters with `.map-unfold-transition`

## SECTIONS
- header: sticky `--bg-primary` (`#FEFEFE`), Earth Brown text, `border-bottom: 2px solid #FFD700`; Lora wordmark + `.cultural-icon`; anchor links with gold underline hover; CTA "Start Your Journey"; mobile hamburger (<768px) at `--z-dropdown`; scroll shadow
- hero: 2-col flex; left eyebrow badge, Lora `h1` ("Discover Brazil Through Its Living Symbols"), subhead, "Explore Experiences" (anchors to Pricing) + "View the Cultural Map" (opens `.modal`); right `.stylized-map` CSS map panel (cream land, `--accent-sky` water, dashed `--secondary` route line, Material pins labeled Christ the Redeemer, Pelourinho, Iguazu Falls, floating `.cultural-icon` chips revealing cultural fact cards on hover + keyboard focus; unfolding entrance animation)
- features: 3 `.feature-card`s (Authentic Local Guides, Festival Access, Culinary Journeys); gold-ringed Material icon badge, Lora title, copy, slide-up "Did you know..." fact strip on hover + focus
- how_it_works: 3 steps connected by dashed Flag Green route line (vertical mobile); numbered map-pin marker, icon, title, copy (`1. Choose Your Region` `travel_explore`, `2. Meet Your Local Guide` `record_voice_over`, `3. Live the Culture` `celebration`); staggered scroll reveal
- testimonials: 3 `.testimonial-card`s; Lora italic quote, `star` icons + `aria-label` ("Rated 5 out of 5"), seeded `picsum.photos` avatar with descriptive alt, name + Brazilian city/region
- pricing: 3 `.pricing-card`s ("Explorer", "Deep Immersion" featured, "Grand Circuit"); featured has 2px gold border, "Most Popular" badge (`--primary` + `--text-on-gold`), elevated shadow/scale; `check` lists; click simulates loading -> success
- faq: 5-6 `.faq-item` accordions (group sizes, languages, safety, cancellation, accessibility); `grid-template-rows: 0fr -> 1fr` using `--transition-normal`
- cta: full-width Earth Brown `--bg-inverse` + `--text-inverse`; Lora headline, email `.input-group` + gold submit (`--primary` + `--text-on-gold`), decorative `.cultural-icon` row, `aria-live` feedback
- footer: `--bg-inverse` surface; brand + tagline, 3 columns (Explore: Features/How It Works/Pricing; Company: About/Contact/Careers; Legal: Privacy/Terms), Material social icons, divider, current-year copyright, "Back to top" link, gold underline hover

## DO / DONT
- do: define and use `.stylized-map`, `.cultural-icon`, `.map-unfold-transition`; pair hover fact reveals with keyboard `:focus`/`:focus-within`; use seeded `picsum.photos` for photos/avatars
- dont: never use `#FFFFFF` backgrounds, Gold/Sky/raw Coral as text on light backgrounds, or activate dark-mode toggles/media queries (dormant `.dark` CSS only)
