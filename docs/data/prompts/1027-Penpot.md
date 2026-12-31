# THEME: Penpot
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Crisp, high-contrast open-source design-tool landing page; alternating deep-violet dark stages and off-white light surfaces; zero shadows; UI chrome stays monochrome/violet while product screenshots supply color
- brand: Fictional design-tool product, brand name, and English copy; NEVER use "Penpot", its trademarks, logos, or product names

## TOKENS
- light: `--color-off-white: #fafafa` (light canvas, never `#ffffff`); `--color-light-gray: #eeeeee` (1px hairline borders on light); `--color-silver: #d3d3d3` (button borders, disabled outlines); `--color-pure-black: #000000` (body text on light, max-contrast borders); `--color-bright-teal: #1ccac7` (CTAs, single emphasis headline word, active tab indicator only)
- dark: `--color-deep-space-violet: #151035` (dark hero/nav/CTA/footer block); `--color-rich-violet: #2f226c` (subtle borders/dividers on dark); `--color-off-white: #fafafa` (body/heading text and 1px ghost control borders on dark); `--color-bright-teal: #1ccac7` (CTAs, emphasis word, active tab)
- shape: `--radius-sm: 8px` (controls: buttons, inputs, links); `--radius-md: 20px` (cards); `--radius-lg: 9999px` (pills); shadows: none (`no drop shadows anywhere`, depth via contrast + 1px hairlines); spacing base 4px (4,8,12,16,20,24,32,40), max-width 1200px, section gap 80-120px, card padding 20-24px, element gap 8-12px
- motion: subtle `translateY(-2px)` or elevation shift on card hover; `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: `--font-base: 'Work Sans', sans-serif` (Google Fonts only; 400 body, 500 UI labels, 700 headlines); letter-spacing `-0.028em` uniformly across all sizes
- scale: caption 12px; body-sm 14px; body 16px; body-lg 18px; subheading 24px (700 card title); heading 48px; heading-lg 52px; display 72px; line-height: 1.10 display, 1.20 headings, 1.50 body
- icons: Google Material Symbols only; never color icons with `#1ccac7`

## COMPONENT OVERRIDES
- btn: 8px radius; filled `#1ccac7` primary CTA; ghost outlined on dark with 1px `#fafafa` border; `#d3d3d3` silver borders on light/disabled
- card: `#fafafa` bg on light, 20px radius, 1px `#eeeeee` border, 20-24px padding, zero shadow; hover `translateY(-2px)` or elevation shift; focus-within highlight border
- other: dark (`#151035`) and light (`#fafafa`) sections separate cleanly by color block with no shadow or divider

## SECTIONS
- header: dark `#151035` nav shell matching hero; includes theme toggle
- hero: full-viewport `#151035` centered stage, 80-120px vertical padding; 48-72px Work Sans 700 `#fafafa` headline (`-0.028em` tracking, 1.10-1.20 leading) with final word in `#1ccac7`; centered CTA pair (filled teal primary + ghost `#fafafa` outlined); large product screenshot frame below (8-20px radius, slightly cropped at viewport bottom)
- features: 3 cards on light `#fafafa` canvas (20px radius, 1px `#eeeeee`, 20-24px padding, no shadow); 24px 700 title, 16px 400 `#000000` body
- how_it_works: 3 numbered steps on `#fafafa` canvas; flex row (column on mobile); number badge, title, description per step
- testimonials: cards on `#fafafa` canvas; 20px radius, 1px hairline border, no shadow
- pricing: 3 tiers on `#fafafa` canvas; 20px radius cards; highlighted tier uses `#1ccac7` accent border or teal CTA
- faq: keyboard-operable ARIA accordion on light canvas with hairline borders
- cta: dark `#151035` block; centered headline (final word `#1ccac7`) + filled teal CTA
- footer: dark `#151035`; logo mark, secondary links, subtle `#fafafa` text

## DO / DONT
- do: use `#fafafa` for light canvas (overrides `common.md` `#fefefe`); ration `#1ccac7` strictly to CTAs, final hero/CTA headline word, and active tab indicators; let product screenshots carry color
- dont: never use `#ffffff`; never use drop shadows; never apply `#1ccac7` to body text, icons, or backgrounds; never introduce extra chromatic UI chrome colors
