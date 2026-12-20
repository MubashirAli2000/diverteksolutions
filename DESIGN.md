---
name: Divertek Academy
colors:
  surface: '#f9f9ff'
  surface-dim: '#d3daee'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f3ff'
  surface-container: '#e9edff'
  surface-container-high: '#e2e8fc'
  surface-container-highest: '#dce2f6'
  on-surface: '#151b2a'
  on-surface-variant: '#3b4a41'
  inverse-surface: '#2a3040'
  inverse-on-surface: '#edf0ff'
  outline: '#6b7b70'
  outline-variant: '#bacbbe'
  surface-tint: '#006c46'
  primary: '#006c46'
  on-primary: '#ffffff'
  primary-container: '#2deba0'
  on-primary-container: '#006541'
  inverse-primary: '#16e298'
  secondary: '#006878'
  on-secondary: '#ffffff'
  secondary-container: '#37defd'
  on-secondary-container: '#005f6e'
  tertiary: '#516072'
  on-tertiary: '#ffffff'
  tertiary-container: '#c1d1e7'
  on-tertiary-container: '#4b5a6c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#4dffb2'
  primary-fixed-dim: '#16e298'
  on-primary-fixed: '#002112'
  on-primary-fixed-variant: '#005234'
  secondary-fixed: '#a7eeff'
  secondary-fixed-dim: '#2bd9f7'
  on-secondary-fixed: '#001f25'
  on-secondary-fixed-variant: '#004e5b'
  tertiary-fixed: '#d4e4fa'
  tertiary-fixed-dim: '#b8c8de'
  on-tertiary-fixed: '#0d1d2d'
  on-tertiary-fixed-variant: '#39485a'
  background: '#f9f9ff'
  on-background: '#151b2a'
  surface-variant: '#dce2f6'
typography:
  headline-xl:
    fontFamily: Outfit
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Outfit
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Outfit
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Outfit
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Outfit
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Outfit
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1.5rem
  margin: 1.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

This design system establishes a modern, authoritative, and approachable visual identity for an IT and cybersecurity training academy. It balances technical credibility with educational warmth, speaking to aspiring cybersecurity professionals, IT practitioners, and enterprise teams seeking structured, hands-on upskilling.

The visual language blends **Corporate / Modern** structure with **Minimalist** clarity and subtle **High-Contrast** accents:
- **Authoritative & Trustworthy:** Deep navy hero and footer anchors convey security, stability, and institutional rigor.
- **Energetic & Forward-Looking:** A signature mint-to-cyan gradient injects momentum and highlights key conversion paths without overwhelming the content.
- **Approachable & Structured:** Generous whitespace, curved wave dividers, and softly elevated rounded cards break down complex technical curricula into scannable, inviting modules.

## Colors

The palette pairs high-contrast dark anchors with crisp light surfaces and a vibrant, tech-forward gradient accent.

- **Primary & Secondary Gradient (`#2DEBA0` to `#1AD2F0`):** Use a linear gradient (135deg) from mint green (`#2DEBA0`) to cyan (`#1AD2F0`) for primary CTA buttons, active states, course price badges, and key highlights. Solid `#2DEBA0` or `#1AD2F0` may be used for small icons, focus rings, and decorative accents.
- **Deep Navy (`#0B1B2B`):** Reserved for the dark hero section, footer background, and high-impact dark feature bands.
- **Near-Black (`#0B1220`):** Primary text color on light surfaces, ensuring crisp legibility. Muted slate tones derived from `#0B1220` (at 65%–75% opacity) should be used for secondary body copy and metadata.
- **Page Backgrounds (`#FFFFFF` and `#F3FAF9`):** Alternate between pure white (`#FFFFFF`) and very light mint-gray (`#F3FAF9`) across page sections—separated by curved wave dividers—to create natural visual rhythm without heavy borders.

## Typography

The typographic hierarchy pairs **Outfit** for geometric, modern headlines with **Plus Jakarta Sans** for highly legible body copy and UI labels.

- **Headlines:** Use `Outfit` with tight letter-spacing (`-0.01em` to `-0.02em`) to give section titles and hero statements a sharp, contemporary presence.
- **Body & Metadata:** Use `Plus Jakarta Sans` at `16px` (`body-md`) for standard descriptions and `14px` (`body-sm`) for course card metadata (lesson counts, student enrollment, ratings).
- **Section Eyebrows:** Pair `label-sm` in uppercase with `0.04em` letter-spacing above section headlines to categorize content (e.g., *POPULAR COURSES*, *SERVICES*, *TESTIMONIALS*).
- **Responsive Scaling:** Switch `headline-xl` and `headline-lg` to their `-mobile` variants below `768px` to preserve comfortable line lengths and above-the-fold balance.

## Layout & Spacing

This design system uses a **12-column fluid grid** with a maximum content container width of `1280px`, centered on the viewport.

- **Desktop (`>= 1024px`):** 12 columns with `1.5rem` (`24px`) gutters and generous outer section padding (`4rem` to `6rem` vertically). Course grids display 3 or 4 cards per row; feature/service grids display 3 cards per row.
- **Tablet (`768px – 1023px`):** 8-column adaptation with `1.5rem` gutters. Course and service grids reflow to 2 cards per row.
- **Mobile (`< 768px`):** 4-column layout with `1rem` (`16px`) gutters and `1.5rem` (`24px`) outer margins. Cards stack into a single column with `space-lg` (`1.5rem`) vertical gaps.
- **Wave Dividers:** Full-bleed curved SVG wave dividers transition between `#0B1B2B` (hero/footer), `#FFFFFF`, and `#F3FAF9` sections, maintaining seamless visual flow.

## Elevation & Depth

Visual hierarchy relies on **ambient shadows** and **tonal surface contrast** rather than heavy borders.

- **Cards & Interactive Containers:** Elevate white (`#FFFFFF`) cards above `#F3FAF9` or `#FFFFFF` backgrounds using soft, diffused ambient shadows (`0 10px 30px -5px rgba(11, 18, 32, 0.06)`).
- **Hover States:** On hover, cards lift subtly (`translateY(-4px)`) with a slightly deeper shadow (`0 16px 36px -6px rgba(11, 18, 32, 0.1)`) and an optional subtle mint-cyan glow on primary CTAs (`0 8px 20px -4px rgba(26, 210, 240, 0.35)`).
- **Tonal Separation:** Use `#F3FAF9` alternating bands and `#0B1B2B` dark anchors to separate major page regions without horizontal rules.

## Shapes

A **Rounded** shape language (`0.5rem` base radius, `1rem` for `rounded-lg`, `1.5rem` for `rounded-xl`) softens the technical subject matter and creates an approachable, modern learning environment.

- **Cards & Modals:** Use `1rem` (`rounded-lg`) for course cards, testimonial cards, and FAQ accordions.
- **Buttons & Inputs:** Use `0.5rem` (`rounded`) for standard rectangular buttons and form inputs, or full pill (`9999px`) for compact status badges and price tags.
- **Avatars & Icon Containers:** Use circular (`9999px`) or `1rem` rounded-square containers for instructor avatars and service icons.

## Components

- **Buttons:**
  - *Primary:* Mint-to-cyan gradient (`#2DEBA0` to `#1AD2F0`) background, `#0B1220` or `#FFFFFF` bold label (`label-lg`), `0.5rem` radius, and soft cyan-tinted shadow on hover.
  - *Secondary / Outline:* Transparent background with a `1px` border (`#1AD2F0` or `#FFFFFF` on dark hero), transitioning to a subtle tinted fill on hover.
- **Course Cards:**
  - White (`#FFFFFF`) surface, `1rem` radius, soft ambient shadow.
  - Top 16:9 thumbnail image with a floating pill badge (e.g., duration or price) in the mint-cyan gradient or `#0B1B2B`.
  - Body contains star rating, `headline-sm` course title, metadata row (lessons, students, level) in `body-sm`, and instructor/price footer separated by a `1px` `#F3FAF9` divider.
- **Chips & Badges:**
  - Pill-shaped (`9999px`) with `space-xs` vertical and `space-sm` horizontal padding. Use `#F3FAF9` background with `#0B1220` text for category tags, or the mint-cyan gradient for featured/price badges.
- **Lists & Accordions (FAQ):**
  - Rounded (`1rem`) white containers with `space-md` padding. Active/expanded items highlight the header with the mint-to-cyan gradient or a `#F3FAF9` tinted header and a rotating chevron icon.
- **Input Fields:**
  - `0.5rem` radius, `1px` low-contrast border (`rgba(11, 18, 32, 0.12)`), `#FFFFFF` background (or `rgba(255, 255, 255, 0.08)` on dark footer). Focus state applies a `2px` `#1AD2F0` ring.
- **Checkboxes & Radio Buttons:**
  - `0.25rem` radius for checkboxes, circular for radios. Unchecked state uses a `1.5px` muted border; checked state fills with `#2DEBA0` / `#1AD2F0` gradient and a crisp `#0B1220` checkmark.