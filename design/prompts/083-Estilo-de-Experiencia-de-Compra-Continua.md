# THEME: Continuous Shopping Experience
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Corporate & SaaS; 2026+ E-commerce Evolution; functional, trustworthy, scalable; keywords: e-commerce, cloud, logistics, autonomous delivery, customer-centric, reliable, efficient, vast, seamless, modern; English copy only
- brand: Premium e-commerce subscription service (no real brand trademarks or lorem ipsum)

## TOKENS
- light: `--primary: #FF9900` (Retail Orange CTAs/highlights); `--secondary: #232F3E` (Dark Slate header/footer/dark surfaces); `--bg-primary: #fefefe`; `--bg-secondary: #FFFFFF` (cards/surfaces); hero/body gradient `linear-gradient(to bottom, #F7FAFA, #FFFFFF)`; `--text-primary: #000000`; `--text-secondary: #232F3E`; `--text-success: #008000`; `--text-error: #C40000`; `--border-default: #DDDDDD`; `--border-error: #C40000`; `--border-success: #008000`; `--accent-teal: #00A8E1` (links/route highlights/hover accents); `--accent-gold: #FFD700` (star ratings/"Most Popular" badge); `--accent-green: #008000` (savings/success badges)
- dark: `--bg-primary: #131A22`; `--bg-secondary: #232F3E`; `--text-primary: #fefefe`; `--text-secondary: #DDDDDD`; `--border-default: #3A4553`; `#FF9900` and `#FFD700` stay valid on dark surfaces; light-first spec must still ship full dark mode
- shape: `--radius-sm: 3px` (spec baseline); `--radius-md: 5px`; `--radius-lg: 8px`; `--shadow-sm: 0 1px 3px rgba(0,0,0,0.12)`; `--shadow-md: 0 4px 12px rgba(0,0,0,0.15)`; `--spacing-gap: 1rem`; `--z-dropdown: 100`; `--z-modal: 200`; `--z-toast: 300`
- motion: `--transition-fast: 0.15s`; `--transition-normal: all 0.2s ease-in-out`; `--ease-standard: ease-in-out`; `prefers-reduced-motion` disables `.delivery-animation` movement and transforms

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Roboto', Verdana, Arial, sans-serif` (Google Fonts `<link>` for Roboto or Open Sans, weights 400/500/700; retain `Verdana, Arial, sans-serif` strictly as fallback)
- scale: Sans-serif hierarchy from `--font-base` across hero display, section titles, cards, and trust microcopy
- icons: Google Material Symbols only (zero inline SVGs or local icon files, including route viz); glyphs: `local_shipping` or `flight` (moving courier), `lock`, `verified`, check icons, stars, sun/moon toggle, social icons

## COMPONENT OVERRIDES
- btn: Primary CTA `#FF9900` bg with `#000000` text; secondary CTA outlined `#232F3E`; pricing CTAs show temporary `"Added to Plan"` feedback via `--text-success`
- card: `.product-card-hover` shifts `--shadow-sm` to `--shadow-md` with `transform: translateY(-2px)` on `--bg-secondary` and `--radius-md`
- other: `.delivery-animation` draws autonomous route via CSS dashed borders/gradients/pseudo-elements, moving Material Symbol courier, and pulsing destination pin; modal supports "View Plan Details" and terms links; shared classes `.btn`, `.card`, `.input-group`, `.product-card-hover`, `.delivery-animation`

## SECTIONS
- header: `#232F3E` Dark Slate bar with nav links and sun/moon Material Symbols theme toggle (`aria-pressed`, `aria-label`)
- hero: `linear-gradient(to bottom, #F7FAFA, #FFFFFF)` bg; headline ("Your Essentials, Delivered Before You Run Out"), subheadline, primary CTA "Start Your Free Trial", secondary CTA "See How It Works", trust strip (`#FFD700` stars with accessible text, member count, `lock`/`verified` secure-checkout badge), and `.delivery-animation` route visualization
- features: 3 cards (Autonomous Delivery, Cloud-Synced Inventory, 24/7 Customer-Centric Support) with Material Symbol icon, title, description
- how_it_works: 3 numbered steps (Choose Your Plan -> Set Your Delivery Schedule -> Receive Autonomous Deliveries) connected by a visual line; stacks vertically on mobile
- testimonials: 3 cards with `#FFD700` star ratings (`aria-label`), reviewer name, role, location, quote emphasizing reliability and speed
- pricing: 3 tiers (Essentials, Plus, Premium); Plus highlighted with `#FFD700` "Most Popular" badge and `#FF9900` orange border; price, check-icon feature list, CTA button
- faq: 5-6 questions in accessible `<button>` accordion (`aria-expanded`) with smooth CSS height transition
- cta: Full-width `#232F3E` band with light text, headline, email-capture form, reassurance microcopy
- footer: `#232F3E` dark surface, 3 link columns (Company, Support, Legal), Material Symbols social icons, copyright line

## DO / DONT
- do: Pair `#FF9900` bg with `#000000` text; pair `#232F3E`/`#000000` bg with `#FFFFFF`/`#fefefe` text; restrict `#00A8E1` teal to large text, icons, or dark bgs; include text alternatives on star ratings
- dont: Never use `#FF9900` for small body text on white; never use inline SVGs or local icon files (even in `.delivery-animation`); never use lorem ipsum
