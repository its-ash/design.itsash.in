# THEME: Skeuomorphism (Artisan)
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: tactile skeuomorphic craft aesthetic; rich leather, warm wood-grain, brushed metal, brass/bronze, corkboard, paper; multi-layer lighting, beveled edges, noise grain, debossed/embossed type
- brand: "Artisan" (premium handcrafted goods); realistic English product copy, no lorem ipsum

## TOKENS
- light: warm parchment/linen base (`#f5efe4` range, never pure white; `#fefefe` only where near-white needed); dark text paired on light surfaces; required tokens `--primary`, `--secondary`, `--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--text-success`, `--text-error`, `--border-default`, `--border-error`, `--border-success`; material tokens `--leather`, `--wood`, `--metal`, `--metal-highlight`, `--texture-noise` (data-URI grain/noise or layered `radial-gradient`), `--gradient-primary` (8-12 stops), `--gradient-inset` (inner bevel highlight)
- dark: `.dark` and `@media (prefers-color-scheme: dark)` preserving tactile materials (dark leather, gunmetal/brushed-steel gradients, warm wood stains; never flat solid colors); high-contrast light-on-dark pairings
- shape: `--radius-sm`, `--radius-md`, `--radius-lg`, `--shadow-sm`, `--shadow-md`, `--shadow-realistic` (multi-layer ambient + contact + cast, e.g. `inset 0 1px 0 rgba(255,255,255,.4), inset 0 -2px 4px rgba(0,0,0,.35), 0 2px 4px rgba(0,0,0,.3), 0 12px 24px rgba(0,0,0,.25)`), `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast` (300ms), `--transition-normal` (500ms), `--ease-standard` (`cubic-bezier(0.25, 0.1, 0.25, 1)`); `prefers-reduced-motion` disables transforms and keeps opacity fades

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Lora` (serif, `--font-heading`, luxury feel) + `Inter` (body, `--font-base`)
- scale: subtle CSS-variable-driven `text-shadow` emboss/deboss on headings; mobile-first stacking `<=768px`, desktop refinement `>=1024px`
- icons: Google Material Symbols only (no raw inline SVGs or local icon files); FAQ chevron rotates 180deg; CSS `radial-gradient` brass screws and metal push-pins

## COMPONENT OVERRIDES
- btn: physical brass/bronze push button (`.btn-primary`); hover light-source shift (brighter gradient, larger shadow); embossed focus ring (`--primary` `outline` + `box-shadow`); `:active` physical press (`scale(0.97)` + deeper inset shadow); loading uses metallic-ring CSS spinner; `.btn-danger` uses red-stained wood/leather treatment
- card: `--bg-secondary` tactile material with subtle borders and beveled `inset` edge highlights/shadows; hover `translateY(-2px)` + shadow lift
- other: theme toggle styled as realistic physical switch (embossed track, 3D knob); `.input-group` input styled as recessed engraved slot (`inset` shadow); leather-bound FAQ tabs with stitched detail

## SECTIONS
- header: sticky brushed-metal bar with logo, nav, physical switch theme toggle
- hero: full-viewport leather-textured panel (8-12 stop brown gradient + noise grain overlay) framed by brushed-metal edge; subtle `perspective`/`rotateX` depth; debossed headline; physical brass/bronze push CTA button
- features: 3 wooden plaque cards (8-12 stop wood-grain gradient, beveled edges via top-left `inset` highlight + bottom-right shadow, `radial-gradient` brass screws in each corner, engraved/debossed titles)
- how_it_works: 3 steps with metallic step indicators / stitched-leather number badges connected by stitched leather strap (dashed border on gradient strip)
- testimonials: 3 paper quote cards pinned to corkboard background (paper texture gradient, realistic drop shadows, `radial-gradient` metal push-pin with cast shadow per card)
- pricing: 3 metal nameplate tiers; middle tier elevated on raised pedestal (`translateY(-8px)`, stronger multi-layer shadow, "Most Popular" brass badge)
- faq: 5 items in leather-bound accordion; stitched leather tabs, smooth height/opacity transition, 180deg rotating Material Symbols chevron
- cta: recessed metal panel (`inset` shadow) with email capture (recessed engraved input slot) + embossed brass button
- footer: dark leather strip with engraved/debossed secondary links

## DO / DONT
- do: author CSS-only 8-12 stop gradients per surface; layer ambient/contact/cast shadows and grain overlays; verify readable contrast on debossed/engraved text in both modes; keep dark mode materials tactile
- dont: use pure `#ffffff` for light base backgrounds; flatten dark mode materials to solid colors; use raw inline SVGs, local icon files, inline `style=""`, or lorem ipsum
