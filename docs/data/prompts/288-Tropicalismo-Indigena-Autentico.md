# THEME: Authentic Indigenous Tropicalism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Authentic, cultural, organic, respectful; Brazilian indigenous culture platform (preservation, storytelling, community voices); 2026+ Ancestral Connection; warm, reverent, manuscript under a forest canopy
- brand: English copy only (indigenous words only as proper nouns with English context); emphasize living cultures, community authorship, preservation, education; role-based testimonial attributions only (e.g., "Educator, Rio de Janeiro"); generic Amazonian-inspired geometric motifs only; footer respect line ("Created with respect for the living cultures of Brazil.")

## TOKENS
- light: `--primary`: `#8B4513` (Earth Brown); `--secondary`: `#228B22` (Forest Green; darkened `#1C731C` when behind light text); `--accent-ochre`: `#CC7722` (signature 2px borders, pattern strokes); `--accent-river`: `#4682B4` (links, focus rings); `--accent-sun`: `#FFD700` (featured badge/highlights, never body text); `--accent-ember`: `#CC5500` (danger/error borders); `--bg-primary`: `#FEFEFE` (overrides `#FFFFFF`; pure `#FFFFFF` only on dark fills); `--bg-secondary`: `#F6EEE0` (warm parchment); `--text-primary`: `#8B4513`; `--text-secondary`: `#6B5B45`; `--text-success`: `#1C731C`; `--text-error`: `#B34700`; `--border-default`: `#CC7722`; `--border-subtle`: `#E3D3B8`; `--border-success`: `#228B22`; `--border-error`: `#CC5500`; `--pattern-stroke`: `rgba(139,69,19,0.18)`
- dark: `.dark` + `@media (prefers-color-scheme: dark)` (`localStorage` key `theme`); `--primary`: `#D9A05F`; `--secondary`: `#7CC580`; `--accent-ochre`: `#E09A55`; `--accent-river`: `#8FC1E3`; `--accent-sun`: `#FFD700`; `--accent-ember`: `#FF9D5C`; `--bg-primary`: `#16120B` (deep earth); `--bg-secondary`: `#241C11` (dark clay); `--text-primary`: `#F2E6D0`; `--text-secondary`: `#C9B493`; `--text-success`: `#8FD694`; `--text-error`: `#FFA26B`; `--border-default`: `#CC7722`; `--border-subtle`: `#3A2E1C`; `--border-success`: `#7CC580`; `--border-error`: `#FF9D5C`; `--pattern-stroke`: `rgba(242,230,208,0.14)`
- shape: `--radius-sm: 4px`; `--radius-md: 8px`; `--radius-lg: 20px`; warm-tinted `--shadow-sm`/`--shadow-md` (`rgba(59,36,10,0.12)` light / near-black dark); `--spacing-gap: 1.5rem`; `--z-dropdown: 10`; `--z-modal: 100`; `--z-toast: 1000`; spec-mandated `border: 2px solid #CC7722` + `8px` radius on signature buttons/cards/inputs; CSS textures `.indigenous-pattern-bg` (`repeating-linear-gradient`/`conic-gradient` zigzags, diamonds, river lines, step frets in `--pattern-stroke`), `.texture-clay`, `.texture-wood`
- motion: `--transition-fast: 0.25s ease-in-out`; `--transition-normal: all 0.7s ease-in-out` (signature slow pacing for reveals, theme/section transitions, accordions, modals); `--ease-standard: ease-in-out`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts; `--font-display`: `'Marcellus SC', serif` (generous heading letter-spacing); `--font-base`: `'Lora', serif`; optional `--font-accent`: `'IM Fell English', serif` (italic pull quotes)
- scale: Manuscript hierarchy; single `h1`, fluid responsive sizing without horizontal scroll at >=320px
- icons: Google Material Symbols (Rounded) only; fauna/flora (`forest`, `eco`, `spa`, `grass`, `potted_plant`, `emoji_nature`, `pets`, `water_drop`, `landscape`, `filter_vintage`) inside `.native-illustration`; UI (`light_mode`, `dark_mode`, `menu`, `close`, `progress`, `check_circle`, `error`, `expand_more`, `auto_stories`, `record_voice_over`, `groups`, `school`, `headphones`, `menu_book`, `volunteer_activism`, `format_quote`)

## COMPONENT OVERRIDES
- btn: `.btn--primary` (Earth Brown fill, parchment text), `.btn--secondary` (transparent, 2px `--border-default`, `--primary` text), `.btn--ghost`, `.btn--danger` (`--accent-ember`); focus ring via `--accent-river`
- card: `.card` (`--bg-secondary`, `--radius-md`, `--shadow-sm`), hover `--shadow-md` + `translateY(-2px)` + `--border-default`
- other: Hand-written custom CSS only (no Tailwind); BEM throughout EXCEPT verbatim `.indigenous-pattern-bg`, `.native-illustration`, `.cultural-reveal-hover`; `.cultural-reveal-hover__meaning` real DOM text revealed on `:hover` AND `:focus-within`/`:focus-visible` over 0.7s (instant under reduced motion); `.toast` at `--z-toast`

## SECTIONS
- header: Sticky `--z-dropdown`, Material Symbol + Marcellus SC wordmark, nav (Features, How It Works, Testimonials, Pricing, FAQ), `light_mode`/`dark_mode` toggle, mobile `menu` panel, thin pattern strip on bottom edge
- hero: `min-height: 85vh`, flex column centered over `.indigenous-pattern-bg` + `.texture-clay`; `h1` (e.g., "Stories the Forest Still Tells"), `.btn--primary` ("Begin the Journey") + `.btn--secondary` ("Explore Stories"), `.native-illustration` cluster (`aria-hidden`), >=1 `.cultural-reveal-hover`, scroll cue
- features: 3 `.card`s: "Ancestral Story Library" (`auto_stories`), "Living Voices" (`record_voice_over`/`groups`), "Learn & Preserve" (`school`/`eco`), each with cultural-reveal detail + focusable "Explore" link
- how_it_works: 3 steps: "01 Listen" (`headphones`), "02 Learn" (`menu_book`), "03 Support" (`volunteer_activism`), numbered badges backed by `.indigenous-pattern-bg`, CSS interlocking woven connector (horizontal desktop, vertical mobile)
- testimonials: 3 quote `.card`s with `format_quote`, italic quote (`--font-accent`), patterned circle initials avatar, role-based attribution
- pricing: 3 tiers: "Seed" (free), "River" (monthly, featured: `--accent-sun` ribbon badge, 2px `--border-default`, elevated shadow/scale), "Forest" (annual guardian); `check_circle` lists; CTA loading -> success toast; note that subscriptions directly support community storytellers
- faq: 5-6 accordion items (platform overview, authorship, community support, language access, authenticity/respect, partnerships)
- cta: Full-width `.indigenous-pattern-bg` + `.texture-wood`, `h2` "Join the Circle", email `.input-group` (loading -> success toast + inline state), secondary link "Explore stories first"
- footer: Brand + respect line; 3 link groups (Platform: About, Stories, Education; Support: Contact, Partnerships, FAQ; Legal: Privacy, Terms); Material Symbol social icons; dynamic copyright
- extra: `.section-divider` woven interlocking triangle strips (`aria-hidden="true"`) between all sections; `.reveal` -> `.is-visible` IntersectionObserver scroll-reveal at 0.7s

## DO / DONT
- do: Use `#1C731C` when Forest Green holds light text; make `.cultural-reveal-hover` identical on hover and keyboard focus
- dont: Use Tailwind, pure `#FFFFFF` backgrounds, inline SVGs, raster/image files for textures/illustrations, sacred/community-specific symbols, stereotypes, or fabricated quotes from real people/communities
