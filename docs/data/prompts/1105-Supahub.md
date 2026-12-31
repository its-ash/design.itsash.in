# THEME: Supahub-Style Voltage Violet SaaS
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp feedback/SaaS aesthetic; voltage violet primary accents, lavender bands, macOS-style preview mockups backed by soft gradient orbs
- brand: invent fictional feedback/SaaS brand name, product, logo, English copy; never use "Supahub", its logo, trademarks, or product names

## TOKENS
- light: `--color-voltage-violet` (`--primary`): #862fe7 (primary CTA, active nav, accent text); `--color-ultra-violet` (`--secondary`): #5f259e (hover/emphasis); `--color-lavender-mist`: #ad6df4 (card bg, icon tints, gradient mid-stop); `--color-orchid-wash`: #bd8ff0 (lightest violet wash behind cards); `--color-magenta-spark`: #ff5fe4 (pink wash, orbs only); `--color-hot-pink-ray`: #e22ba4 (pink orb stop); `--color-amber-pulse`: #dc5f05 (amber orb accent); `--color-midnight-ink` (`--text-primary`): #111827 (primary text, borders, dark CTA bg); `--color-graphite` (`--text-secondary`): #3f4654 (secondary text, nav borders); `--color-slate`: #6b7589 (tertiary text, icons, helper copy); `--color-pure-white` (`--bg-primary`): #fefefe (never #ffffff); `--color-fog` (`--bg-secondary`): #f1f5f9; `--color-mist`: #d8e0ea (hairlines, input borders, focus rings); `--color-mint-wash`: #d6fcf4 (highlighted panels, tag bg); `--color-lavender-field`: #ebdafd (feature/CTA band bg); stars #f59e0b; traffic dots #ff5f57, #febc20, #28c840; impact badge #1f2534
- dark: define dark tokens under `@media (prefers-color-scheme: dark)` and `.dark`; preserve light/dark contrast pairing
- shape: max-width 1200px centered; base unit 4px, scale `--spacing-4` to `--spacing-240`; section gap 80px; section-header-to-content gap 48px; card padding 24px; element gap 16px; radii: nav 8px, buttons 12px, images 16px, cards 24px, featured-card 40px, pills/avatars/tags/chips 9999px; shadows: `--shadow-subtle`: `inset 0 0 0 1px rgba(11,61,121,0.16)`, mockup depth `0 20px 40px rgba(124,58,237,0.15)`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `--font-bricolage-grotesque` (Bricolage Grotesque 400, 600) for display/headings >= 20px only; `--font-inter` (Inter 400, 500, 600, 700) for body <= 20px; tracking -0.025em on Bricolage 32px+ (-1.4px at 56px); Inter uppercase eyebrows use +0.1em tracking
- scale: `--text-caption`: 12px; `--text-body-sm`: 14px; `--text-body`: 16px; `--text-subheading`: 20px; `--text-heading-sm`: 24px; `--text-heading`: 32px; `--text-display`: 56px
- icons: Google Material Symbols/Icons only; 5 gold stars #f59e0b; close icon top-right on testimonial cards #d8e0ea; no inline SVGs or local icon files

## COMPONENT OVERRIDES
- btn: 12px radius (never 9999px pill); primary filled #862fe7 on white; dark filled #111827 on lavender #ebdafd; ghost outlined
- card: 24px radius, #fefefe bg, 1px #d8e0ea border, 24px padding (featured-card 40px); product preview card: white surface, 16px radius, `0 20px 40px rgba(124,58,237,0.15)` shadow, top-left macOS traffic-light dots (10px circles, 4px gap: #ff5f57, #febc20, #28c840), uppercase tracked section header #862fe7
- other: gradient orbs behind product mockups only (max 3 per composition; violet radial, pink linear, amber radial at 0.2-0.4 opacity); impact score badge: 9999px pill, #1f2534 bg, white text, Inter 12px w700, 2px 8px padding

## SECTIONS
- header: active nav #862fe7, nav borders #3f4654, 8px radius, theme toggle
- hero: centered stack over #fefefe; eyebrow Inter 12px w700 uppercase +0.1em #862fe7 (16px above headline); headline Bricolage 56px w600 #111827 -1.4px tracking (max-width 680-720px); subcopy Inter 18px #6b7589; primary filled #862fe7 + ghost CTA row; below: 4 overlapping 40px circular avatars (-12px margin, 2px white border) + 5 gold stars + "loved by 300+ customers"
- features: 3-column card grid (#fefefe bg, 1px #d8e0ea border, 24px radius, 24px padding; Material icon, Bricolage 24px heading, Inter 16px #6b7589 body)
- how_it_works: 3-column numbered steps with numbered pill badge, heading, body
- testimonials: 4-column masonry-style grid (#fefefe bg, 1px #d8e0ea border, 24px radius, 24px padding; 48px circular avatar, name Inter 16px w600, handle #6b7589 14px, quote Inter 15px #111827, top-right #d8e0ea dismiss icon, bottom 5 gold stars #f59e0b)
- pricing: 3-column pricing cards; middle tier highlighted with #ebdafd bg and dark #111827 CTA
- faq: keyboard-accessible accordion list
- cta: full-width #ebdafd band, 80px padding; Bricolage 48px headline + dark #111827 filled CTA button
- footer: secondary links grid, logo, copyright

## DO / DONT
- do: keep Bricolage >= 20px and Inter <= 20px; place #862fe7 CTA on white and #111827 CTA on #ebdafd; enforce 80px section gap and 48px header-to-content gap
- dont: use Bricolage below 20px or mix fonts at same size; add new sans-serif families; place #862fe7 CTA on #ebdafd; use 9999px pills on buttons; use 0px/4px radii on primary surfaces; place gradient orbs behind text/CTAs or exceed 3 orbs; use pinks/amber outside orbs; use heavy drop shadows or pure #ffffff (use #fefefe)
