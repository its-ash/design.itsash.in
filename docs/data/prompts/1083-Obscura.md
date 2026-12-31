# THEME: Obscura
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: 8-bit arcade floating on cool cloud paper; flat pixel sprites over airy mist canvas with warm ember crust footer
- brand: fictional product, English copy; NEVER use "Obscura", its logo, trademarks, or product names

## TOKENS
- light: default canvas `--color-cloud-mist:#e3f1fe` (never pure white); `--color-signal-orange:#ff5e24` (primary accent); `--color-ember-crust:#6c3200` (footer bg); `--color-graphite-ink:#232629` (primary text/headline line 1); `--color-paper-white:#ffffff` (`#fefefe` near-white); `--color-slate-pencil:#5c6066` (body text); `--color-ash-mist:#989ea4`; `--color-blush-shadow:#dbced0`; `--color-midnight-ink:#101828`
- dark: functional `.dark`/`@media (prefers-color-scheme: dark)` tokens preserving contrast pairing
- shape: 6px radius on primary CTA; 12px radius on cards; 1px `#e3f1fe` card border; 4-layer blue-tinted card shadow; active nav orange ring inset shadow; pixel art: flat 8-bit blocks, 1-3 colors/object, 1px darker outline, no anti-aliasing/gradients; cloud sprites 2-3/section in negative-space corners, <=120px, never cropped/behind text
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-display`: Jersey 10 (headings 36px+, FAQ questions); `--font-base`: Manrope (400,500,700; body/UI/nav)
- scale: hero headline Jersey 10 96px/60px two-line; feature headings Jersey 10 36-48px; nav Manrope 500 14px; body Manrope 400 16px max ~560px; logo Manrope 700 lowercase; footer links Manrope 400-500 14px
- icons: Google Material Symbols only; 8-bit pixel illustrations/mascots for feature/cloud motifs

## COMPONENT OVERRIDES
- btn: orange primary CTA (`#ff5e24` bg, 6px radius, "Get Started"); ghost link ("Manage Account")
- card: `#ffffff` surface, 12px radius, 16px pad, 1px `#e3f1fe` border, 4-layer blue-tinted shadow
- other: Pixel cloud sprites (2-3/section in corners, <=120px, uncropped, never centered or behind text)

## SECTIONS
- header: sticky transparent/white bar, no border; left Manrope 700 lowercase logo; center Manrope 500 14px links (active has orange ring inset shadow); right ghost "Manage Account" + `#ff5e24` "Get Started" (6px radius)
- hero: centered on `#e3f1fe`; Jersey 10 96px/60px two-line headline (line 1 `#232629`, line 2 `#ff5e24`); Manrope 400 16px `#5c6066` body max ~560px; centered orange CTA; floating uncropped pixel clouds left/right
- features: 3 white cards (12px radius, 16px pad, 1px `#e3f1fe` border, 4-layer blue-tinted shadow), pixel icon/illustration above Jersey 10 36-48px `#232629` heading, Manrope `#5c6066` body
- how_it_works: 3 numbered steps with pixel-art icons, Manrope body, subtle connectors
- testimonials: cards with pixel mascot/initial avatar, name, role, Manrope quote, `#e3f1fe` border, soft shadow
- pricing: 3 tiers (Free/Starter/Pro); middle tier highlighted with orange border/ring; check icons; primary CTA on highlighted, secondary on others
- faq: accordion with Jersey 10 question, Manrope answer, `aria-expanded`
- cta: centered pixel headline, short body, single orange CTA, corner cloud sprites
- footer: full-width `#6c3200` bg, 48px v-pad, white/warm-cream Manrope 400-500 14px links, secondary links, logo, copyright

## DO / DONT
- do: `#e3f1fe` light canvas; flat 8-bit pixel blocks (1-3 colors, 1px dark outline, no anti-aliasing/gradients); 2-3 corner cloud sprites <=120px/section; Jersey 10 for 36px+ headings and FAQ questions
- dont: use "Obscura" or real trademarks; pure white light canvas; gradients/anti-aliasing in pixel art; center clouds, place behind text, or crop sprites
