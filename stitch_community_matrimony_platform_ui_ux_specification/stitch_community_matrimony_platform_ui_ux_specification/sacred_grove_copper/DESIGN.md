---
name: Sacred Grove & Copper
colors:
  surface: '#fff8f4'
  surface-dim: '#e2d8d1'
  surface-bright: '#fff8f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fcf2ea'
  surface-container: '#f6ece5'
  surface-container-high: '#f0e6df'
  surface-container-highest: '#eae1d9'
  on-surface: '#1f1b16'
  on-surface-variant: '#424844'
  inverse-surface: '#34302b'
  inverse-on-surface: '#f9efe7'
  outline: '#727973'
  outline-variant: '#c1c8c2'
  surface-tint: '#466555'
  primary: '#183628'
  on-primary: '#ffffff'
  primary-container: '#2f4d3e'
  on-primary-container: '#9cbdaa'
  inverse-primary: '#adcebb'
  secondary: '#8e4e12'
  on-secondary: '#ffffff'
  secondary-container: '#fda866'
  on-secondary-container: '#763b00'
  tertiary: '#591d00'
  on-tertiary: '#ffffff'
  tertiary-container: '#763312'
  on-tertiary-container: '#fd9d74'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c8ebd6'
  primary-fixed-dim: '#adcebb'
  on-primary-fixed: '#022114'
  on-primary-fixed-variant: '#2f4d3e'
  secondary-fixed: '#ffdcc4'
  secondary-fixed-dim: '#ffb781'
  on-secondary-fixed: '#2f1400'
  on-secondary-fixed-variant: '#703800'
  tertiary-fixed: '#ffdbcd'
  tertiary-fixed-dim: '#ffb597'
  on-tertiary-fixed: '#360f00'
  on-tertiary-fixed-variant: '#763312'
  background: '#fff8f4'
  on-background: '#1f1b16'
  surface-variant: '#eae1d9'
typography:
  display:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-lg:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
  label-sm:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: '500'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  container-max: 1280px
---

## Brand & Style

The design system is rooted in an organic, premium aesthetic that balances the grounded stability of a forest with the industrial warmth of aged metal. It is designed for high-end lifestyle, architectural, or boutique botanical brands seeking to evoke a sense of heritage, tranquility, and craftsmanship.

The visual style blends **Minimalism** with **Tactile** elements. It utilizes heavy whitespace and sophisticated serif typography, but softens the digital "coldness" through subtle grain textures, warm-tinted shadows, and organic gradients. The emotional response should be one of "Refined Serenity"—an atmosphere that feels both curated and naturally evolved.

## Colors

The palette is a sophisticated interplay of deep forest tones and oxidized minerals.

- **Primary (Deep Banyan):** Used for core branding, navigation backgrounds, and primary structural elements.
- **Secondary (Aged Copper):** Reserved for high-priority Call to Action (CTA) elements and key highlights to provide warmth against the green.
- **Accent (Terracotta Clay):** Employed for interaction states (hover/active), notification badges, and decorative accents.
- **Surface (Silk & Linen):** The foundation of the UI. Silk (#faf8f3) is the primary page background, while Linen (#f5f0e6) provides subtle contrast for sectioning and inset components.
- **Text (Ironwood):** A warm, dark neutral that ensures high legibility while avoiding the harshness of pure black.

**Gradients & Textures:**
- **Hero/Banners:** A linear gradient from Banyan-900 to Clay-900 at a 135-degree angle.
- **Ambient Orbs:** Large, low-opacity radial gradients (Silk-50 to Banyan-50/20) should be placed in the background of hero sections to create depth.
- **Texture:** A 5% opacity noise/grain overlay should be applied globally to eliminate digital flatness.

## Typography

This design system utilizes a classic serif-on-sans pairing to communicate authority and modern utility.

- **Playfair Display** is used for all headings. Its high-contrast strokes reflect the luxury and craftsmanship of the brand. For large display sizes, a slight negative letter spacing is applied to maintain visual tension.
- **Inter** handles all functional and body text. It provides a clean, neutral counterpoint to the decorative headings, ensuring maximum readability in dense information areas.

**Scale:**
On mobile devices, large headlines scale down to prevent excessive word wrapping, while body sizes remain constant to ensure accessibility.

## Layout & Spacing

This design system uses a **Fixed Grid** model for desktop and a **Fluid Grid** for mobile devices.

- **Grid:** A 12-column grid system with 24px gutters. The layout is centered with a maximum width of 1280px.
- **Rhythm:** Spacing follows an 8px base unit. Component internal padding should favor larger values (24px, 32px, 48px) to reinforce the sense of "luxury through space."
- **Breakpoints:**
  - **Mobile:** < 768px (4 columns, 16px margins)
  - **Tablet:** 768px - 1024px (8 columns, 32px margins)
  - **Desktop:** > 1024px (12 columns, 64px margins)

## Elevation & Depth

Hierarchy is established through **Tonal Layering** and **Soft Ambient Shadows**.

- **Shadow Style:** Rather than neutral grays, shadows are tinted with the Primary color (Deep Banyan). Use a hex like `#15201b` at 8-12% opacity with a large blur radius (20px - 40px) to create a "lifting" effect from the warm Silk backgrounds.
- **Layers:**
  - **Level 0 (Base):** Silk background.
  - **Level 1 (Cards):** Linen color with a 1px border (#e5e0d6) or the soft green shadow.
  - **Level 2 (Modals/Popovers):** Higher elevation with more pronounced green-tinted shadows to imply physical proximity to the user.

## Shapes

The shape language is organic and approachable, utilizing generous radii to soften the UI.

- **Cards & Containers:** Use `rounded-2xl` (16px) to create a soft, modern container feel.
- **Buttons & Inputs:** Interactive elements follow a "Pill" philosophy where possible. Primary buttons must be `rounded-full` to stand out as distinct objects.
- **Decorative Elements:** Soft circles and organic "blob" shapes are encouraged in background illustrations.

## Components

- **Buttons:**
  - **Primary:** Rounded-full, Aged Copper (#c97d3f) background, Ironwood or White text.
  - **Secondary:** Rounded-full, Deep Banyan (#2f4d3e) background.
  - **Tertiary:** Text-only with a bottom border that expands on hover.
- **Cards:** White or Linen (#f5f0e6) backgrounds with `16px` corners and the signature soft green-tinted shadow.
- **Input Fields:** Soft-rounded (8px), Linen background with a subtle Ironwood border. On focus, the border transitions to Aged Copper.
- **Chips/Badges:** Small, `rounded-full` elements using Terracotta Clay (#c06c47) for high-visibility status updates.
- **Lists:** Use wide spacing (16px+) between items, separated by very faint Linen dividers.
- **Icons:** Use medium-stroke weight icons, rendered in Deep Banyan or Aged Copper to maintain the metallic-organic theme.