# THEME: Buymeacoffee
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Warm, playful, creator-friendly paper-and-ink aesthetic; cream paper canvas alternating with floating rounded white cards, soft three-layer elevation, pill controls, and hand-drawn illustration charm
- brand: Fictional creator-support brand, product, and English copy; NEVER use "Buy Me a Coffee", its logo, trademarks, or product names

## TOKENS
- light: `#faf8f0` (cream paper universal canvas, overrides `common.md`); `#ffffff` (card surfaces, modals); `#e5e7eb` (hairline gray borders/dividers); `#000000` (ink black primary text/icons); `#222222` (charcoal body/heading text); `#717171` (fog gray muted helper text, small-caps labels, icons); `#ffdd00` (Marigold: creator-facing signup CTA ONLY); `#f7d046` (Buttercup: decorative yellow wash ONLY); `#d8573f` (Terracotta: supporter payment actions ONLY); `#f5d5cf` (Blush Border: warm notification borders); green star row trust signal
- dark: invert `#faf8f0` canvas to warm dark tone and `#ffffff` cards to slightly lighter dark surface with light text contrast pairing; keep Marigold/Terracotta action-only; preserve three-layer shadow with adjusted alpha
- shape: radius: 8px small, 24px cards, 32px modals, 40px hero-cards, 9999px buttons/tags/pill inputs; single shadow recipe: `rgba(0,0,0,0.15) 0px 0px 2px 0px, rgba(0,0,0,0.04) 0px 8px 40px 0px, rgba(0,0,0,0.05) 0px 2px 5px 0px`; spacing base 4px, max-width 1200px (hero full-bleed), section gap 80px, card padding 24px (24-40px internal padding, wide external margins), element gap 16px
- motion: `--transition-normal` respecting `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts substitute for Circular (`Inter`, `Manrope`, or `Plus Jakarta Sans`) bound to `--font-base`; weights 700 display/bold, 500 subheads, 400 regular/book for body & section titles; section labels uppercase Bold 12px at `0.125em` tracking
- scale: caption 10px; body 14px; body-lg 16px (`-0.34px` tracking); subheading 20px (`-0.6px`); heading-sm 24px (`-0.5px`); heading 30px (`-0.63px`); heading-lg 40px (`-1.24px`); display 64px (`-2.7px`); hero 96px (`-4px`); body copy strictly 14-18px
- icons: Google Material Symbols (2px-stroke line art in `#000000` or `#717171`, occasionally filled active); playful hand-drawn illustration motifs (coffee-cup mascot, coffee beans in warm yellows/terracotta); circular avatars 40-100px with thin white ring; no photography on marketing surfaces

## COMPONENT OVERRIDES
- btn: 9999px pill radius; `#ffdd00` Marigold strictly for creator signup CTAs; `#d8573f` Terracotta strictly for supporter payment actions
- card: `#ffffff` bg, 24px radius (40px hero-cards), 1px `#e5e7eb` hairline, three-layer shadow stack; never sharp corners (0-4px)
- other: modals 32px radius with three-layer shadow; pill inputs 9999px radius; warm notifications `#f5d5cf` border; no colored shadows or glows

## SECTIONS
- header: minimal top bar, non-sticky; includes theme toggle
- hero: full-bleed `#faf8f0` canvas; centered stack (green star trust signal -> 96px bold `-4px` headline -> 16px subtext -> `#ffdd00` Marigold pill CTA -> micro-copy); floating creator profile cards (40px radius) rotated +/-2-4deg on left/right margins (scrapbook effect)
- features: full-width `#faf8f0` band (80px gap, 1200px max-width); small-caps label (`12px` Bold `0.125em`) -> centered description -> 3 white cards (24px radius, three-layer shadow)
- how_it_works: 3 steps on `#faf8f0` band (small-caps label, centered intro, visual demo)
- testimonials: polaroid-style floating rotated cards with circular avatars (40-100px, thin white ring)
- pricing: 3 tiers on `#faf8f0` band
- faq: accordion with `#e5e7eb` dividers
- cta: centered band with `#ffdd00` Marigold pill button
- footer: secondary links on `#faf8f0` canvas

## DO / DONT
- do: use `#faf8f0` as universal canvas; alternate cream bands with `#ffffff` floating cards; apply 9999px radius to buttons/tags/pill inputs and three-layer shadow to cards/modals; format section labels as uppercase Bold 12px at `0.125em` tracking
- dont: never use accent colors (`#ffdd00`, `#f7d046`, `#d8573f`) for body text, links, borders, or unapproved fills; never add extra accent colors; never use 0-4px corners on cards/buttons; never use colored shadows/glows; never set body text <14px or >18px or use bold/black weight for long-form copy; no photography on marketing surfaces
