# THEME: Nuxt
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: crisp, compact developer-platform dark UI; deep void-canvas background, hairline 1px steel rings (no blurred drop shadows), terminal/code-editor polish, high-contrast Signal Green conversion accents
- brand: fictional developer platform brand, product, copy, metrics, testimonials, and pricing in English; NEVER use "Nuxt", its logos, trademarks, or real product names; decorative ecosystem accent colors (`--color-link-a/b/c`) must not reference real brands or semantic status

## TOKENS
- dark: canonical default (`color-scheme: dark` under `.dark` and `@media (prefers-color-scheme: dark)`); `--color-void-canvas:#020618` (page bg, header, command surfaces); `--color-midnight-panel:#080e21` (cards, code-editor body, product panels); `--color-deep-slate:#0f172b` (selected dark tabs, secondary dark buttons, inset controls); `--color-steel-outline:#1d293d` (hairline card outlines, image frames, raised dark buttons); `--color-blue-steel:#314158` (inset control rings, subdued borders, nav separators); `--color-muted-fog:#90a1b9` (body copy, inactive nav, secondary labels); `--color-pale-frost:#e2e8f0` (high-emphasis nav, secondary button labels, light icon strokes); `--color-signal-white:#ffffff` (display headings, selected tab labels, inverted button fills); `--color-signal-green:#00dc82` (filled conversion buttons, release markers, logo, isolated headline highlight); `--color-link-a:#42b883`, `--color-link-b:#a156fe`, `--color-link-c:#fb848e` (decorative accents only); semantic aliases `--bg-primary:var(--color-void-canvas)`, `--bg-secondary:var(--color-midnight-panel)`, `--bg-tertiary`, `--text-primary:var(--color-signal-white)`, `--text-secondary:var(--color-muted-fog)`, `--primary:var(--color-signal-green)`, `--secondary:var(--color-pale-frost)`, `--border-default`, `--border-subtle`, `--text-success:#22c55e`, `--text-error:#f87171`, `--border-error`, `--border-success`
- light: accessible light-mode token set derived from the same blue-black hue family; never default to `#ffffff` page bg (`#fefefe` only if near-white genuinely needed); validate contrast in both themes
- shape: base 4px, compact density; scale `4,8,12,16,20,24,32,40,44,48,64,80,96,128px`; max-width `1440px`; section gap `64px`; card padding `12px`; element gap `8px`; radii: tabs/images/inputs/buttons `6px`, cards `8px`, pills `16777200px` (compact release markers & badge status controls only); shadows (`--shadow-sm`, `--shadow-md`): exact 1px perimeter or inset rings only, zero blur or vertical offset; `--spacing-gap`, `--z-dropdown`, `--z-modal`, `--z-toast`
- motion: `--transition-fast`, `--transition-normal`, `--ease-standard`

## TYPOGRAPHY & ICONS
- fonts: Google Fonts `Public Sans` (400, 500, 600, 700) -> `--font-public-sans` / `--font-base`; code text uses system monospace stack `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, Liberation Mono, monospace`
- scale: micro-label 500 10px/1.2; caption 400 12px/1.33; nav 500 14px/1.43; feature title 600 14px/1.43; body 400 16px/1.5; body strong 500 16px/1.5; eyebrow 500 18px/1.56; section display 700 48px/1.0 tracking `-1.2px` (`-0.025em`); hero display 700 72px/1.0 tracking `-1.8px` (`-0.025em`); code 400 14px/1.71 normal tracking
- icons: Google Material Symbols/Icons (outline style for feature/card icons)

## COMPONENT OVERRIDES
- btn: conversion CTA = Signal Green filled (`6px` radius) with 16px/24px Public Sans 500 Deep Slate text; secondary control = dark outlined (`6px` radius) with Pale Frost text + 1px inset Blue Steel ring; keep utility buttons dark/white, not all green
- card: Midnight Panel fill, `8px` radius, 1px Steel Outline ring, `12px` padding, zero blurred shadows; Module Repository Card uses `16px/500` Pale Frost pkg text + `14px/400` Muted Fog desc + `8px` gaps; Feature Capability Item sits flush on Void Canvas with no card fill or shadow (`8px` vertical gap)
- other: Tailwind CSS allowed (external) mapped to CSS variables/reusable classes + BEM in `style.css`; Release Announcement Pill (`12px/600` Signal Green, full pill, 6px rhythm); Editor Demonstration Panel (Midnight Panel, `8px` radius, 1px Steel Outline, Deep Slate selected file row, `14px/400` monospace code); Editor Tab (`6px` radius, `6px 10px` pad, Deep Slate + Signal White selected, transparent + Muted Fog unselected); Command Snippet (Void Canvas, 1px Steel Outline, `6px` radius, `8px 12px` pad, `14px/400` mono Pale Frost + trailing copy icon); Carousel Pagination Dots (6px gap, active Signal White, inactive Steel Outline)

## SECTIONS
- header: 64px Void Canvas bar, 1px Steel Outline bottom divider; brand, doc links, utility controls, repo count; 14px/500 Muted Fog links (Pale Frost for active utility labels), 8px grid spacing
- hero: left-aligned text on Void Canvas; Release Announcement Pill above 72px/72px 700 Signal White headline (`-1.8px` tracking) with one short Signal Green phrase; primary/secondary button pair + Command Snippet below; right Midnight Panel code editor demonstration (`8px` radius)
- features: 3 contained Midnight Panel cards (`8px` radius, 1px Steel Outline, Signal Green outline icon, 14px/600 Pale Frost title, 14px/400 Muted Fog copy, 8px vertical gap); optional flush borderless capability items
- how_it_works: 3 steps with Signal Green numbered markers, concise titles, supporting copy, responsive row -> column
- testimonials: 3 Midnight Panel cards (`8px` radius, 1px Steel Outline) with quote, author, role, Material Symbol avatar/icon
- pricing: 3 contained tier cards; recommended tier distinguished via Signal Green border or label without turning all buttons green
- faq: accessible accordion, >=5 questions with concise answers
- cta: contained panel, strong heading, supporting copy, public action button pair
- footer: secondary links, optional newsletter form, copyright, small decorative ecosystem accent links

## DO / DONT
- do: outline panels/controls with 1px Steel Outline or inset Blue Steel rings; set display headlines at Public Sans 700 (72px/72px or 48px/48px, `-1.8px` or `-1.2px` tracking); keep body/inactive nav in Muted Fog and headings/selected states in Signal White
- dont: no gradients; no shadows with blur or vertical offset; no `9999px` pill radius except compact release markers/status badges; never turn all buttons green; never wrap borderless capability items in large soft cards; no semibold weights or positive tracking on display headings; never use ecosystem accent colors as global semantic status colors
