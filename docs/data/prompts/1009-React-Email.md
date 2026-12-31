# THEME: React Email
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: dark "obsidian workshop" developer-tool aesthetic; pure black canvas, inset hairline white edges, thin borders, near-zero elevation, single cyan/teal glow and brand icon accent
- brand: invent fictional brand name, product, and realistic English copy; forbid "React Email", its logo, trademarks, or product names

## TOKENS
- light: optional inverted light mode (`#fefefe` bg, `#000000`/`#364153` text) preserving contrast pairing
- dark: `--color-obsidian:#000000` (canvas); `--color-carbon:#0f0f10` (card/elevated surface); `--color-graphite:#27272a` (borders, dividers, nav bg); `--color-filament:#e5e7eb` (hairline badge/outlined borders); `--color-paper:#ffffff` (primary text, filled CTA bg, icon strokes); `--color-fog:#abafb4` (secondary text); `--color-ash:#6e727a` (muted metadata); `--color-mist:#99a1af` (tertiary text, icon strokes, disabled fg); `--color-silver:#cad5e2` (decorative icon strokes); `--color-slate:#364153` (deep icon fills, secondary btn text); `--color-sleet:#f3f4f6` (inverted code/email preview chrome, light insets); `--color-neon-cyan:#52e1fe` (brand icon and link/tag accent only, never primary CTA); `--color-beacon-teal:#25aeba` (hero product glow halo); `--color-amber:#ffb86a` (syntax/decorative icon accent)
- shape: base 4px; spacing 4,8,12,16,20,24,32,40,48,56,64,80,96,104,160,216px; max-width 1200px, section gap 80px, card padding 20px, element gap 12px; radii: badges 2px, buttons 8px, cards 12px, largeSurfaces 18px, heroPanels 24px; shadows: inset hairline `rgba(255,255,255,0.1) 0 0 0 1px inset, rgba(255,255,255,0.15) 0 1px 0 0 inset`, subtle-2 `rgba(0,0,0,0.05) 0 1px 2px 0`, glow `rgba(37,174,186,0.1) 0 0 9px 4px`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`, `--z-dropdown`, `--z-modal`, `--z-toast`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:'Inter',sans-serif` (400, 460, 500; 700 allowed only inside email preview system font stack); `--font-mono:'JetBrains Mono','Fira Code',monospace` (400; terminal commands, file labels, CommitMono 13px style, badges, inline code)
- scale: caption 12px; body-sm 14px; body 16px/-0.008em; subheading 18px/-0.01em (1.40 leading); heading-sm 20px; heading 24px; heading-lg 35px/-0.025em (1.00 leading, 80px vertical rhythm, 16px gap to subhead); display 68px/-0.05em (0.94 leading, weight 500)
- icons: Google Material Symbols/Icons (no inline SVGs or local files); Brand App Icon: 36px square, 8px radius, `#52e1fe` bg with subtle radial glow, centered white interlocked atom/circle glyph (1.5px stroke)

## COMPONENT OVERRIDES
- btn: Primary CTA (`#ffffff` bg, `#000000` text, 8px radius, 16px 10px padding, Inter 500 14px, inset hairline shadow, right-arrow icon 6px after label); Ghost Secondary (transparent bg, `#e5e7eb` text, 8px radius, 16px 10px padding, inset hairline border, hover `#27272a` bg); Terminal Command Badge (mono 13px `#e5e7eb` on `#0f0f10`, 8px radius, 4px 12px padding, 1px `#27272a` border, copy icon right-aligned 6px from text, sits inline with Primary CTA)
- card: `#0f0f10` bg, 12px radius, 20px padding, inset hairline + `rgba(0,0,0,0.05) 0 1px 2px 0`
- other: Tab Switcher (`#0f0f10` bg, 24px pill radius, 8px padding, 2px gap; inactive transparent `#abafb4`, active `#27272a` fill `#ffffff` text, Inter 500 14px); Code Editor Window (`#0f0f10` bg, 12px radius, 1px `#27272a` border, 20px padding, traffic-light dots top-left 6px inset, centered mono 13px `#99a1af` file label, copy icon top-right, mono body with `#ffb86a` keywords, `#ffffff` strings, `#364153` comments); Email Preview Card (right split pane, `#f3f4f6` bg, 12px radius, system font stack, logo/heading/paragraph + `#ffffff` bg/`#000000` text 8px CTA); Editor Toolbar (`#f3f4f6` bar, 12px top radius, 16px `#364153` icons B/I/U/S/link/image/list/ordered/H1-H3/dropdown, 1px `#e5e7eb` separators at 16px, active fill `#000000`) + Editor Content Card (`#f3f4f6` bg, 12px bottom radius, 24px padding, Inter 16px `#000000`, H2 20px 600, 4px bullet indent, bottom mono "Try it! Type /" prompt); GitHub Star Badge (`#0f0f10` bg, 8px radius, 1px `#27272a` border, 8px padding, `#99a1af` octocat+star, `#ffffff` Inter 500 14px count)

## SECTIONS
- header: ~56px sticky top bar, `#27272a` bg, max-width 1200px centered, 40px horizontal padding; left compact Brand App Icon + `#ffffff` wordmark; center `#abafb4` nav links (hover `#ffffff`); right GitHub Star Badge
- hero: `#000000` bg, asymmetric split; left (40-45%): 68px Inter 500 `#ffffff` headline, 18px Inter 400 `#abafb4` subtext (max-width 480px), Primary CTA + Terminal Command Badge row; right: product visualization with `radial-gradient(rgba(37,99,235,0.1),transparent 80%)` and `rgba(37,174,186,0.1)` glow bleeding off canvas edge
- features: 3 cards in flex row (stacks on mobile) with Material Icon, title, description; interactive split-pane code/email preview and toolbar demo
- how_it_works: 3 numbered steps (icon, title, description), horizontal desktop / vertical mobile
- testimonials: 2-3 quote cards with Material Icon avatar, name, role, quote
- pricing: 3 tier cards (title, price, feature list, CTA); highlight middle tier
- faq: accordion (`details`/`summary` or JS) with question and answer
- cta: centered headline + subtext + Primary CTA + Terminal Command Badge
- footer: logo, 4-column secondary links, copyright, Material Symbol social icons

## DO / DONT
- do: use Inter 500 for headings/CTAs with -0.05em tracking at 68px scaling to -0.008em at 16px; pair every Primary CTA with Terminal Command Badge; apply inset hairline shadows on interactive surfaces; keep split-pane (code left / preview right) for code sections; use 80px section and 12px element gaps
- dont: never use "React Email" or real marks; no heavy drop shadows; no saturated colors beyond Neon Cyan, Beacon Teal, Amber; no Inter 600/700 in UI (700 only inside email preview system stack); no uniform corner radii (mix 2/8/12/18/24px); never use cyan/teal for text or button bg; no CTAs on light bgs; no UI element gradients (radial glow behind product visuals only)
