# THEME: EdTech Course Platform
> Extends `common.md`. Theme rules override `common.md` on conflict.

## IDENTITY
- vibe: Vibrant, gamified, motivational 2020s Corporate/SaaS EdTech; XP progress badges, streaks, gradient washes, connected learning path; energetic English copy
- brand: Fictional EdTech course platform; Material Symbol + wordmark logo

## TOKENS
- light: DEFAULT; `--primary:#FF6B00` (darken stop e.g. `#F05D00` if `#fefefe` text fails 4.5:1 on gradient); `--secondary:#7C3AED`; `--accent:#2563EB`; `--accent-gold:#FFC107` (XP/stars/"Most Popular", never text on light bg); `--bg-primary:#fefefe` (never `#ffffff`); `--bg-secondary:#F8FAFC`; `--text-primary:#1A1A1A`; `--text-secondary:#4B5563`; `--text-success:#16A34A`; `--text-error:#DC2626`; `--border-default:#E2E8F0`; derived `--border-success`/`--border-error`; `--gradient-brand:linear-gradient(135deg,#FF6B00,#7C3AED)`; `--gradient-cool:linear-gradient(135deg,#7C3AED,#2563EB)`
- dark: `.dark` on `<html>` + `@media (prefers-color-scheme: dark)` guarded by `:root:not(.light)`; `--bg-primary:#0F172A`; `--bg-secondary:#1E293B`; `--text-primary:#F1F5F9`; `--text-secondary:#94A3B8`; `--border-default:#334155`; blue text lightened to `#60A5FA` for AA; deepened shadows `rgba(0,0,0,0.45)`
- shape: `--radius-sm:8px`; `--radius-md:12px` (default card/button); `--radius-lg:20px`; `--radius-full:999px`; `--shadow-sm:0 2px 6px rgba(0,0,0,0.08)`; `--shadow-md:0 4px 12px rgba(0,0,0,0.1)`; `--shadow-lg:0 12px 28px rgba(0,0,0,0.14)`; `--spacing-gap:1.5rem`; `--z-dropdown:100`; `--z-modal:200`; `--z-toast:300`
- motion: `--transition-fast:150ms`; `--transition-normal:300ms`; `--ease-standard:cubic-bezier(0.4,0,0.2,1)`; card hover `translateY(-2px)` + `--shadow-lg`; staggered IntersectionObserver `.is-visible` entrance animations gated under `.js` on `<html>`; disabled under `prefers-reduced-motion`

## TYPOGRAPHY & ICONS
- fonts: `--font-base:"Poppins",sans-serif` (400, 500, 600, 700, 800)
- scale: headings 700-800, body 400-500, fluid `clamp()`; gradient clipped text or underline bar accent on headings
- icons: Google Material Symbols Rounded only; glyphs: `rocket_launch`, `school`, `emoji_events`, `military_tech`, `workspace_premium`, `star`, `check_circle`, `expand_more`, `menu`, `close`, `dark_mode`, `light_mode`, `progress_activity`

## COMPONENT OVERRIDES
- btn: `.btn--primary` (`--gradient-brand` fill, `#fefefe` text), `.btn--secondary` (2px `--primary` border, dark-adapted), `.btn--ghost`, `.btn--danger` (distinct in both themes); `--radius-md`, `font-weight:600`; `.is-loading` CSS spinner or rotating `progress_activity`
- card: `--bg-secondary`, 1px `--border-default`, `--radius-md`, `--shadow-sm`; hover `translateY(-2px)` + `--shadow-lg`; `:focus-within` border shifts to `--primary`; `.card--skeleton` shimmer + `.card--empty`; real DOM progress badge chips (XP/level/"Most Popular") using gradient/gold tokens
- other: `.input-group` email capture with `aria-describedby` + `aria-live="polite"`; `.toast` at `--z-toast`; modal optional (`--z-modal`, do not add unless needed); custom `style.css` (Tailwind only via `@layer`/`@apply` inside CSS, never HTML utility classes)

## SECTIONS
- header: skip link; sticky; Material Symbol + wordmark; nav (Features, How It Works, Testimonials, Pricing, FAQ); `dark_mode`/`light_mode` toggle (`localStorage` key `theme`); gradient "Start learning" CTA; mobile menu at `--z-dropdown`
- hero: full-width `--gradient-brand` wash; single `<h1>` with one gradient-clipped accent word; motivational subcopy; dual CTAs (gradient primary + outlined secondary); trust row ("50,000+ students", 5-star icons, achievement badges); load entrance animation
- features: 3 cards; gradient-tinted icon chip, `<h3>`, copy, progress badge chip (e.g. "+250 XP", "Beginner -> Pro")
- how_it_works: 3 connected steps; numbered gradient badge (`01`/`02`/`03`), `<h3>`, copy; `::before`/`::after` gradient connector line (horizontal desktop, vertical rotated mobile)
- testimonials: 3 cards; quote, 5 `star` icons (`aria-label="Rated 5 out of 5"`), CSS initials avatar circle, name + role
- pricing: 3 tiers (Free / Pro / Team); Pro highlighted with "Most Popular" gold/gradient chip + gradient border or elevated style; `check_circle` feature lists; Pro gradient CTA, others outlined
- faq: 5-6 items; rotating `expand_more` chevron
- cta: full-width gradient banner; headline, subcopy, email `.input-group` + gradient submit `.btn`; valid submit triggers loading -> success + toast at `--z-toast`
- footer: columns (Platform, Company, Resources, Legal), social icons, copyright line

## DO / DONT
- do: enforce strict BEM (`.is-visible`, `.is-loading`, `.is-valid`, `.is-invalid`, `.dark` only non-BEM exceptions); apply stored theme at top of `script.js`; link real page sections (`href="#"` only if destination unspecified)
- dont: never use `#ffffff` (`#fefefe` only); never use `--accent-gold` as text on light bg; never place meaningful badge text in CSS `content:""`; no inline `<style>`, `onclick=`, SVGs, or emojis
