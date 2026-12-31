# THEME: Surrealism
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dreamlike, logic-defying, subconscious, unexpected juxtaposition; 1920s Surrealist Movement; Dali/Magritte-inspired atmosphere of everyday objects in impossible contexts
- brand: original evocative English surrealist copy (dreams, subconscious, impossible imagery); no lorem ipsum

## TOKENS
- light: `:root`: `--primary:#4A6FA5` (Dream Blue); `--secondary:#C9A84C` (Desert Gold); `--bg-primary:#FFF8E7` (Soft Cream); `--bg-secondary:#F6ECD4`; `--text-primary:#1A1A2E` (Midnight); `--text-secondary:#5B3A6B` (Twilight Purple); `--text-success:#4A5A2A` (Deep Olive); `--text-error:#B3261E`; `--border-default:rgba(26,26,46,0.18)`; `--border-success:#4A5A2A`; `--border-error:#B3261E`; `--accent-cyan:#87CEEB`; `--accent-flesh:#E8B4A0`; `--accent-purple:#5B3A6B`; `--accent-midnight:#1A1A2E`; `--gradient-dream:linear-gradient(to bottom, #87CEEB 0%, #FFF8E7 48%, #5B3A6B 100%)`; never `#ffffff` (near-white max `#fefefe`)
- dark: `.dark` + `@media (prefers-color-scheme: dark)`: `--bg-primary:#1A1A2E` (Midnight); `--bg-secondary:#24243E`; `--text-primary:#FFF8E7` (Soft Cream); `--text-secondary:#C9A84C` (Desert Gold); `--primary:#8FAECF`; `--text-success:#A8C686`; `--text-error:#F2B8B5`; matched borders; `--gradient-dream:linear-gradient(to bottom, #2E2E52 0%, #1A1A2E 45%, #5B3A6B 100%)`
- shape: `--radius-sm:4px`; `--radius-md:12px`; `--radius-lg:28px` (organic); `--shadow-sm`; `--shadow-md`; `--shadow-impossible:-10px 20px 30px rgba(0,0,0,0.15)` (inconsistent shadow directions across cards); `--spacing-gap:1.5rem`; `--z-dropdown:1000`; `--z-modal:1050`; `--z-toast:1100`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; `@keyframes float` (`0%,100%{translateY(0)} 50%{translateY(-12px)}`, `4s ease-in-out infinite`, staggered `0s`/`0.8s`/`1.6s`); scroll-reveal `filter:blur(10px); opacity:0` -> sharp `opacity:1` via IntersectionObserver `.is-visible`; `prefers-reduced-motion: reduce` disables float/blur/parallax, keeps opacity-only fades

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-display:'Playfair Display', serif` (400/700/900 + italic) for all headings; `--font-base` Playfair Display or complementary Google serif (e.g. `Lora`), min 16px
- scale: surreal scale contrasts: hero `h1` `clamp(3.5rem, 12vw, 9rem)` next to tiny `0.75rem` uppercase captions; oversized `~18rem` floating decorative hero icon
- icons: Google Material Symbols (Rounded) only (clouds, eyes, keys, clocks, umbrellas, stars, `format_quote`, `expand_more`, sun/moon, social); decorative `aria-hidden="true"`; zero inline SVGs, local files, or emoji-as-icons

## COMPONENT OVERRIDES
- btn: `--radius-md`; primary = Dream Blue (`--primary`) bg + Soft Cream (`#FFF8E7`) text (both themes); secondary = Desert Gold (`--secondary`) bg + Midnight (`#1A1A2E`) text (both themes); focus ring via `--primary` (distortion must never hide focus); `.btn--danger` defined only if used
- card: `--bg-secondary`, `--border-default`, `--radius-lg`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-impossible` with deliberately inconsistent directions across cards (e.g. left vs upward); define empty-state styles even if unused
- other: Tailwind or custom CSS with `@layer`/`@apply` + BEM (`.btn`, `.card`, `.input-group`); 6 mandatory surreal effects: (1) unexpected absolute positioning (`top:-3rem; left:87%`, z-index < `--z-dropdown`, hidden/repositioned on mobile), (2) melting/distortion `transform:skew(-2deg) perspective(800px)` on decorative frames/medallions/input wrapper only with counter-skewed text children, (3) staggered `float`, (4) impossible inconsistent shadows, (5) `blur(10px)` scroll reveals + cyan->cream->purple gradient section dividers, (6) extreme scale contrasts

## SECTIONS
- header: fixed visible top-right theme toggle (sun/moon Material Symbol, `aria-label` "Switch to dark mode"/"Switch to light mode") + navigation
- hero: `min-height:100vh` with `--gradient-dream`; place text over verified contrast zones (Midnight on cream, Soft Cream on purple); mixed-size `h1` (`clamp(3.5rem,12vw,9rem)`), tiny `0.75rem` uppercase caption, short subline, primary + ghost CTAs, floating `~18rem` + scattered decorative icons
- features: 3 `.card`s with floating Material Symbol icon (`0s`/`0.8s`/`1.6s` stagger), Playfair title, copy
- how_it_works: 3 steps with oversized surreal numerals (`01`/`02`/`03`), dashed dreamlike CSS line, collapsing to column on mobile
- testimonials: 3 `.card`s with oversized decorative `format_quote` (`aria-hidden`), quote, name, role
- pricing: 3 equal-height `.card`s (`align-items:stretch`); middle tier visually larger + highlighted with "Most popular" badge text + border; all `.btn` states
- faq: 5-6 Q&As in ARIA button+region accordion (`expand_more` rotates, consistent single-vs-multi panel behavior)
- cta: centered flex layout, dramatic headline, primary `.btn`, optional email `.input-group` (input stays unskewed inside optional skewed wrapper)
- footer: secondary links (About, Features, Pricing, FAQ, Privacy, Terms, Contact), Material Symbol social icons with `aria-label`, copyright

## DO / DONT
- do: implement all 6 signature surreal effects; counter-skew text children when wrapping container is skewed; set `overflow-x:hidden` on `body`; gate float/blur/parallax behind `prefers-reduced-motion`
- dont: skew body copy or interactive controls; let decorative layers steal clicks (`pointer-events:none`) or fail contrast over `--gradient-dream`; use `#ffffff`, inline SVGs, or emoji-as-icons
