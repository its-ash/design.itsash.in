# THEME: Bevel (Health Journal Bento)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: bright Paper White health-journal aesthetic with mist-blue bento surfaces, softly glowing wearable dashboard imagery, and spacious `80px` vertical rhythm
- brand: invent fictional brand, product, and English copy; never use "Bevel", its logo, trademarks, or real product names

## TOKENS
- light: `--color-paper-white:#ffffff` (explicit brand canvas token); `--color-charcoal:#1f2025`; `--color-ink:#222326`; `--color-cloud-card:#ebf0f8`; `--color-body-gray:#747679`; `--color-signal-gold:#ffca00`; `--color-coral-signal:#ffab94`; `--color-recovery-green:#31ce01`; `--color-metric-blue:#415eee`; `--color-sleep-lilac:#b9a6ff`; `--color-hero-sky:linear-gradient(#d2e5ff, #fff9ee)`
- dark: `@media (prefers-color-scheme: dark)` and `.dark` switching bg/text tokens seamlessly; light bg + dark text, dark bg + light text
- shape: `--radius-sm`; `--radius-md` (`24px` Cloud cards); `--radius-lg` (`32px` nav/cards); `16px-24px` product/inset imagery; `128px` download pill; `--shadow-md:rgba(0, 0, 0, 0.25) 0px 0px 16px -8px` (floating imagery); `--shadow-subtle:rgb(255, 255, 255) 0px 1px 0px 0px inset`; `--shadow-lg:rgb(255, 255, 255) 0px 0px 24px 0px inset`; `--shadow-md-2:rgba(0, 0, 0, 0.15) 0px 2px 16px 0px` (QR card); `--shadow-subtle-2:rgba(255, 255, 255, 0.36) 0px 1px 0px 0px inset`; spacing scale base `8px`: `--spacing-8, 16, 24, 32, 40, 48, 80, 96, 160` (`80px` section gaps, `32px` Cloud card padding)
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`; `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base` = `Inter` (Google Fonts substitute for SF Pro, weights `400, 500, 600`)
- scale: `--text-hero-display`: Ink `80px/80px` weight `600`, `-2.4px` (`-0.03em`) tracking; `--text-display`: Ink `64px` weight `600`, `-0.03em` tracking; `--text-card-heading`: Ink `40px/40px` weight `600`, `-1.2px` (`-0.03em`) tracking; `--text-section-label`: Ink `24px/21.6px` weight `600`, `-0.24px` tracking; `--text-body`: Body Gray `24px/31.2px` weight `400`; `--text-brand-nav`: Ink `18px/25.2px` weight `500`, `+0.16px` tracking; `--text-nav`: Body Gray `16px/22.4px` weight `500`; `--text-caption`: Body Gray `12px`
- icons: Google Material Symbols/Icons only (no inline SVGs/local icon files)

## COMPONENT OVERRIDES
- btn: Charcoal Download Pill = Charcoal (`#1f2025`) fill, Cloud Card (`#ebf0f8`) label & Apple/device icon, `128px` radius, `8px 16px` padding, `16px/22.4px` weight 500 (capsule, never square)
- card: Cloud Feature Card = `#ebf0f8` surface, `24px` radius, `32px` padding, no border, no shadow; Community Story Carousel Card = portrait photographic/app-capture tile, `16px` radius, `--shadow-md`, outer tiles fade into page edge; Elevated QR Download Card = Charcoal bg, Cloud Card text + high-contrast QR code, `16px` radius, `--shadow-md-2`
- other: Inset Metric Visualization = compact health charts, circular scores, metric chips inside `16px-24px` rounded visuals using Recovery Green, Metric Blue, Sleep Lilac, Coral Signal as data-category accents only against pale surfaces; Hero Rating Strip = compact Signal Gold stars + `12px` Body Gray metadata

## SECTIONS
- header: floating Paper White capsule nav bar over hero, `32px` radius, `12-20px` backdrop blur, `16px` internal gap; Ink `18px/25.2px` (`+0.16px`) brand text, Body Gray `16px/22.4px` links, theme toggle
- hero: full-width rounded field with `--color-hero-sky` (`linear-gradient(#d2e5ff, #fff9ee)`); centered 2-line Ink `80px/80px` weight 600 (`-2.4px` tracking) headline, Body Gray `24px/31.2px` copy, Charcoal Download Pill, Hero Rating Strip below pill, overlapping iPhone & Apple Watch renders centered beneath (raw, dimensional, no card border)
- features: 3 Cloud Feature Cards (`#ebf0f8`, `24px` radius, `32px` padding, no border/shadow); `40px/40px` Ink title (`-1.2px` tracking), `24px/31.2px` Body Gray copy, Inset Metric Visualizations
- how_it_works: 3 numbered steps on Cloud Card or Paper White bands; `80px` section gaps
- testimonials: Community Story Carousel Cards (`16px` radius, portrait photo + app-capture, `--shadow-md` lift, outer tiles fade to page edge)
- pricing: 3 tiers; Cloud Card for standard tiers, Charcoal for highlighted tier; Charcoal Download Pill primary CTA
- faq: accessible accordion with keyboard & ARIA support
- cta: centered headline, supporting copy, Charcoal Download Pill
- footer: Ink `18px/25.2px` weight 500 links under compact headings on Paper White; `16px` vertical link spacing, `160px` footer section padding, secondary links
- extra: Wearable Partner Row (Ink `24px/21.6px` weight 600 `-0.24px` heading above single horizontal row of monochrome Charcoal partner wordmarks, `24px` gaps, no enclosing cards); Recognition Laurel Pair (two small neutral-gray laurel marks + Body Gray award labels centered above display headline, `16px` gap); Elevated QR Download Card

## DO / DONT
- do: use Paper White `#ffffff` default canvas and Cloud Card `#ebf0f8` feature surfaces; set display headings in Ink `#222326` weight 600 `-0.03em` tracking (`40px, 64px, 80px`); maintain `80px` section gaps, `32px` Cloud card padding, `128px` pill download buttons, `24px/32px` card radii, `16px-24px` imagery radii; restrict metric colors to health-data visuals and soft washes
- dont: never use saturated metric colors as page backgrounds or filled public conversion buttons; never set large headings >600 weight or remove `-0.03em` tracking; never use square buttons; never add borders or shadows to Cloud Feature Cards; never replace `80px` rhythm with dense `24px-40px` stacked sections; never apply heavy drop shadows to cards (`--shadow-md` reserved for floating imagery); never turn Body Gray copy into black or weight 600
