---
name: Heritage & Heart
colors:
  surface: '#fff8f7'
  surface-dim: '#eed4d1'
  surface-bright: '#fff8f7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff0ef'
  surface-container: '#ffe9e6'
  surface-container-high: '#fce2df'
  surface-container-highest: '#f6ddda'
  on-surface: '#261817'
  on-surface-variant: '#59413e'
  inverse-surface: '#3c2d2b'
  inverse-on-surface: '#ffedea'
  outline: '#8d706d'
  outline-variant: '#e1bfbb'
  surface-tint: '#b02d29'
  primary: '#760009'
  on-primary: '#ffffff'
  primary-container: '#991b1b'
  on-primary-container: '#ffaaa1'
  inverse-primary: '#ffb4ac'
  secondary: '#904d00'
  on-secondary: '#ffffff'
  secondary-container: '#fe932c'
  on-secondary-container: '#663500'
  tertiary: '#3c3632'
  on-tertiary: '#ffffff'
  tertiary-container: '#534d49'
  on-tertiary-container: '#c7beb8'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad6'
  primary-fixed-dim: '#ffb4ac'
  on-primary-fixed: '#410002'
  on-primary-fixed-variant: '#8e1214'
  secondary-fixed: '#ffdcc3'
  secondary-fixed-dim: '#ffb77d'
  on-secondary-fixed: '#2f1500'
  on-secondary-fixed-variant: '#6e3900'
  tertiary-fixed: '#eae1da'
  tertiary-fixed-dim: '#cec5bf'
  on-tertiary-fixed: '#1f1b17'
  on-tertiary-fixed-variant: '#4b4641'
  background: '#fff8f7'
  on-background: '#261817'
  surface-variant: '#f6ddda'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  navbar_height: 72px
  sidebar_width: 280px
  container_max_width: 1280px
---

## Brand & Style

The design system is centered on the concept of "Eternal Elegance." It balances the deep-rooted traditions of matrimony with a modern, high-fidelity digital experience. The target audience includes individuals and families seeking lifelong partnerships, requiring an interface that feels both prestigious and approachable.

The aesthetic follows a **Modern Editorial** style. It leverages high-contrast serif typography and a sophisticated warm palette to evoke feelings of warmth, legacy, and trust. The UI utilizes generous whitespace and clean structural lines to ensure the focus remains on the community members and their stories, avoiding cluttered "portal" aesthetics in favor of a curated, high-end experience.

## Colors

The palette is anchored by **Maroon 700**, a color associated with strength and auspicious beginnings, used for core branding and primary actions. **Gold 600** serves as the accent for premium status, verification, and high-priority calls to action, adding a sense of value and exclusivity.

- **Neutral Foundations:** The use of Stone 50 for backgrounds and Stone 200 for borders provides a soft, organic warmth that feels more inviting than pure grayscale.
- **Functional States:** Success states should utilize a deep forest green, while destructive states use a classic red, though both should be muted to match the overall sophisticated tone.
- **Text Hierarchy:** Stone 900 ensures maximum legibility for body text, while Stone 500 is reserved for metadata and secondary information.

## Typography

This design system employs a classic pairing of a high-contrast serif for headings and a highly legible sans-serif for functional text.

- **Playfair Display:** Used for headings and quotes. It brings a sense of tradition and "editorial" quality to user profiles and landing pages.
- **Inter:** Used for all body copy, inputs, and labels. Its neutral, systematic nature balances the expressive serif and ensures high readability in data-dense areas like search results and chat interfaces.
- **Styling Note:** For large display headings, use a slightly tighter letter-spacing to enhance the premium feel.

## Layout & Spacing

The layout utilizes a **12-column fixed grid** for desktop, centering the content at a maximum width of 1280px. 

- **Vertical Rhythm:** A 4px/8px base unit is used for all internal component spacing.
- **Standard Layout:** The main navigation is fixed at 72px high. Sidebars (280px) are used for filtering in search views or navigation in user dashboards.
- **Margins & Gutters:**
    - **Desktop:** 32px margins, 24px gutters.
    - **Tablet:** 24px margins, 16px gutters.
    - **Mobile:** 16px margins, 12px gutters. Content should reflow to a single column, with the sidebar transitioning to a bottom sheet or a hidden drawer.

## Elevation & Depth

To maintain an elegant and trustworthy feel, this design system avoids heavy, dark shadows in favor of subtle depth and tonal layering.

- **Surface Tiers:** The background uses Stone 50, while active containers (cards, modals) use White. This 1-step tonal shift creates a natural sense of elevation without relying on heavy effects.
- **Shadows:** Use an ambient "Soft Glow" shadow style: `0 1px 3px 0 rgba(28, 25, 23, 0.05)`. For interactive elements like cards on hover, transition to a slightly deeper shadow: `0 4px 6px -1px rgba(28, 25, 23, 0.1)`.
- **Borders:** Thin 1px borders in Stone 200 are the primary method for defining sections. This keeps the interface crisp and light.

## Shapes

The shape language is refined and varied to distinguish between content types. 

- **Cards:** Use `rounded-xl` (1.5rem / 24px) to feel soft, welcoming, and high-end. 
- **Buttons & Inputs:** Use `rounded-lg` (1rem / 16px) for a more structured and modern feel.
- **Pills/Chips:** Use `rounded-full` for status indicators (e.g., "Verified", "Active Now") to create a clear visual distinction from interactive buttons.
- **Images:** Profile photos should use `rounded-xl` for consistency with cards, or a full circle for small avatars.

## Components

### Buttons
- **Primary:** Maroon 700 background, White text. Semi-bold Inter.
- **Secondary (Premium):** Gold 600 background, White text. Reserved for "Upgrade" or "View Premium" actions.
- **Outline:** Maroon 700 border and text. Used for secondary actions on white surfaces.

### Cards
- White background with Stone 200 border and the "Soft Glow" shadow. 
- Use 24px internal padding for desktop, 16px for mobile.
- Images within cards should have no top border radius, bleeding to the edges if used as a header.

### Input Fields
- Stone 200 border, Stone 50 background. 
- Placeholder text in Stone 500. 
- On focus: Border changes to Maroon 700 with a subtle Maroon-tinted outer glow.

### Chips & Badges
- **Verified Badge:** Gold 600 text and icon, with a 10% opacity Gold background.
- **Community Tag:** Stone 100 background, Stone 900 text.

### Navigation
- **Navbar:** White background with a 1px Stone 200 bottom border. Links use Stone 900 with a Maroon 700 underline on active/hover.
- **Sidebar:** Clean vertical list with 8px spacing between items. Active items use a Maroon 10% background tint and a 4px left-edge Maroon indicator.