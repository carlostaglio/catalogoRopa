---
name: Atelier Minimalist
colors:
  surface: '#faf9f7'
  surface-dim: '#dadad8'
  surface-bright: '#faf9f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f1'
  surface-container: '#efeeec'
  surface-container-high: '#e9e8e6'
  surface-container-highest: '#e3e2e0'
  on-surface: '#1a1c1b'
  on-surface-variant: '#444748'
  inverse-surface: '#2f3130'
  inverse-on-surface: '#f1f1ef'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#8d4d38'
  on-secondary: '#ffffff'
  secondary-container: '#fdaa8f'
  on-secondary-container: '#783c28'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#161e10'
  on-tertiary-container: '#7e8773'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#ffb59e'
  on-secondary-fixed: '#390c01'
  on-secondary-fixed-variant: '#713623'
  tertiary-fixed: '#dce6cf'
  tertiary-fixed-dim: '#c0cab4'
  on-tertiary-fixed: '#161e10'
  on-tertiary-fixed-variant: '#414939'
  background: '#faf9f7'
  on-background: '#1a1c1b'
  surface-variant: '#e3e2e0'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '500'
    lineHeight: 48px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '500'
    lineHeight: 38px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '400'
    lineHeight: 34px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 22px
    fontWeight: '400'
    lineHeight: 28px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.04em
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.08em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 10px
    fontWeight: '500'
    lineHeight: 12px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 0.75rem
  gutter-desktop: 1.5rem
  margin: 1rem
  margin-desktop: 2.5rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style
The design system positions the mobile catalog experience at the intersection of high-fashion print editorial and utilitarian contemporary commerce. The interface evokes quiet luxury, curatorial discernment, and tactile calm. It targets aesthetically discerning tastemakers and intentional shoppers seeking heirloom-grade wardrobe staples.

The aesthetic fuses **Warm Editorial Minimalism** with structural precision:
- Expansive, airy off-white canvas spaces that give photography room to breathe.
- High-contrast editorial typographic pairings evoking luxury lookbooks.
- Tactile, subtle border framing that mimics gallery labels and curated exhibition catalogs.
- High visual discipline: absence of noisy promotional banners, neon tags, or aggressive purchase nudges.

## Colors
The palette leverages warm organic undertones rather than stark cold clinical whites.

- **Primary (`#111111`)**: Deep obsidian charcoal for maximum typographic authority, dominant buttons, and primary actions. Never pure `#000000`.
- **Secondary (`#9E5A44`)**: Earthy Tuscan terracotta for deliberate focal accents: seasonal campaign indicators, editorial highlights, and selected states.
- **Tertiary (`#5A6351`)**: Subdued olive patina reserved for curated sustainable badges, material annotations, or alternate product swatches.
- **Neutral Canvas (`#F9F8F6`)**: Warm atelier cream providing an organic, tactile background. Pure `#FFFFFF` is strictly designated for elevated product containers and floating navigation sheets.
- **Divider & Line Work (`#E5E5E0`)**: Soft stone grey hairline dividers creating delicate structure without visual clutter.
- **Muted Text (`#6B6964`)**: Warm slate for secondary metadata, product specifications, and breadcrumbs.

## Typography
Typographic rhythm depends on the juxtaposition between the romantic elegance of **Playfair Display** and the rational geometric clarity of **Plus Jakarta Sans**.

- **Editorial Headings**: Utilize Playfair Display for narrative moments, collection titles, and product detail names. Maintain looser tracking in italics for signature highlights.
- **Catalog Navigation & Data**: Utilize Plus Jakarta Sans for catalog filtering, pricing, garment sizing, technical attributes, and micro-labels.
- **Letter Spacing**: Apply uppercase tracking (`0.08em` to `0.1em`) exclusively to micro-labels, categorization pills, and technical specifications to impart an artisanal atelier aesthetic.

## Layout & Spacing
The layout model employs a fluid, mobile-first grid architecture engineered for touch engagement and scannability:

- **Mobile Canvas**: 4-column fluid layout with `1rem` (`16px`) outer margins and `0.75rem` (`12px`) gutters. Product listings render in a rhythmic 2-column format with occasional full-bleed hero lookbook breaks.
- **Tablet & Mobile Horizontal**: Expands to 6 columns with `1.5rem` margins.
- **Desktop/Tablet Reflow**: Centers content within an `80rem` max-width container, transitioning to an asymmetric 12-column layout.
- **Spacing Cadence**: Strictly modular increments based on a 4px baseline, emphasizing generous vertical margins (`space-xl`) between editorial modules to preserve catalog calm.

## Elevation & Depth
Depth is articulated primarily through **tonal transitions** and **hairline contours** rather than heavy drop shadows, reinforcing a flat, tactile editorial feel.

- **Level 0 (Base Canvas)**: Background rendered in `#F9F8F6`.
- **Level 1 (Surface Cards & Trays)**: Rendered in `#FFFFFF` with a crisp `1px` border of `#E5E5E0`. No drop shadow.
- **Level 2 (Sticky Elements & Modals)**: Bottom sheets, sticky purchase trays, and floating filters utilize a background of `rgba(255, 255, 255, 0.88)` with a `16px` backdrop-blur and a subtle diffused ground shadow: `0 8px 32px rgba(17, 17, 17, 0.05)`.
- **Level 3 (Quick-view Overlays)**: Full modal drawers use `#FFFFFF` anchored with a translucent scrim (`rgba(17, 17, 17, 0.4)`).

## Shapes
The shape system employs an intentional architectural language: structured geometric perimeters tempered by softened touch targets.

- **Catalog Imagery & Frames**: Kept sharp or with `rounded-sm` (4px) micro-radii to honor high-fashion photography proportions without clipping silhouette boundaries.
- **Interactive Micro-Details**: Secondary buttons, badge chips, and category selectors utilize `rounded-md` (8px) to `rounded-lg` (12px).
- **Floating Overlays & Sheets**: Bottom-sheet drawers and floating search bars feature `rounded-xl` (16px) top edges, presenting a warm, human interface against the sharp structure of the lookbook.

## Components

### Buttons
- **Primary Action**: Solid `#111111` background, `#F9F8F6` typography, `rounded-sm` geometry, `48px` minimum touch target height. Bold, full-width on mobile checkout/bag actions.
- **Secondary Action**: Clear background with a `1px` solid `#111111` stroke, obsidian label, hover/active fill to `#F9F8F6`.
- **Tertiary / Text**: Understated underline text button with a `1px` border offset by 4px; uppercase `label-md`.

### Product Cards (Aspect Ratio 3:4)
- **Visual Presentation**: Strict `3:4` vertical framing optimal for full-length garments.
- **Surface**: High-resolution photography over `#FFFFFF` or pale studio grey.
- **Metadata Stack**: Immediate left-aligned typographic hierarchy beneath the asset: Designer/Collection in `label-sm` (uppercase `#6B6964`), Product Title in `body-md` (`#111111`), Price in `body-md` (`#111111`).
- **Interactive Affordance**: Minimalist circular floating bookmark/favorite action in top-right corner (`36x36px`, `rgba(255, 255, 255, 0.9)` background with a 1px border).

### Chips & Filter Badges
- **Inactive**: Solid `#FFFFFF` fill, `#E5E5E0` 1px border, `#6B6964` text, `rounded-md`, 32px height.
- **Selected**: Solid `#111111` fill, `#FFFFFF` text, borderless.
- **Editorial Badges ("New Season", "Curated")**: Terracotta tint (`#9E5A44` at 10% fill) with `#9E5A44` text, uppercase `label-sm`, no border.

### Inputs & Form Fields
- Minimalist baseline or boxed variant: 1px `#E5E5E0` border transitioning to `#111111` upon active focus.
- Placeholder text in `#6B6964` using `body-md`. Error states handled cleanly with `#9E5A44` without disruptive thick red outlines.

### Navigation & Header
- **Top Bar**: Minimalist, sticky, 56px height, translucent atelier cream backdrop blur, fine hairline bottom border (`#E5E5E0`). Centered brand display mark in Playfair Display with compact icon pairings (Search, Bag).
- **Sticky Bottom Action Bar (PDP)**: Fixed `64px` conversion tray on mobile housing quick-select size pills and direct "Add to Bag" primary trigger.