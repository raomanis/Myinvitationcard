---
name: Ethereal Elegance
colors:
  surface: '#faf9f8'
  surface-dim: '#dadad9'
  surface-bright: '#faf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f2'
  surface-container: '#eeeeed'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e3e2e1'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4f434c'
  inverse-surface: '#2f3130'
  inverse-on-surface: '#f1f0f0'
  outline: '#80737d'
  outline-variant: '#d2c2cd'
  surface-tint: '#844981'
  primary: '#300033'
  on-primary: '#ffffff'
  primary-container: '#4a154b'
  on-primary-container: '#be7db9'
  inverse-primary: '#f6afef'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#27053d'
  on-tertiary: '#ffffff'
  tertiary-container: '#3d1d53'
  on-tertiary-container: '#aa85c2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd6f8'
  primary-fixed-dim: '#f6afef'
  on-primary-fixed: '#370139'
  on-primary-fixed-variant: '#693168'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#f3daff'
  tertiary-fixed-dim: '#e0b7f8'
  on-tertiary-fixed: '#2b0a42'
  on-tertiary-fixed-variant: '#5a3970'
  background: '#faf9f8'
  on-background: '#1a1c1c'
  surface-variant: '#e3e2e1'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
The brand personality is rooted in **sophistication, heritage, and celebration**. It aims to evoke a sense of premium craftsmanship and emotional significance, positioning the product as the "perfect start" to a momentous occasion.

The design style is **Modern Corporate with Editorial influence**. It leans heavily on high-end minimalism, utilizing expansive whitespace and precise typography to allow the intricate floral textures and card designs to be the hero. The visual narrative combines the reliability of a professional service with the tactile, artistic beauty of traditional invitation design.

## Colors
The palette is anchored by a **Deep Royal Plum** (Primary), providing depth and a sense of luxury. **Burnished Gold** (Secondary) is used sparingly for accents, call-to-actions, and decorative dividers to signify premium quality. 

A **Muted Lavender** (Tertiary) serves as a bridge for hover states and secondary UI elements. The background is a **Warm Alabaster** (Neutral), which feels more inviting and "paper-like" than a sterile digital white. Text is primarily a very dark charcoal rather than pure black to maintain softness.

## Typography
This design system utilizes a high-contrast typographic pairing. **Playfair Display** provides a classic, high-fashion editorial feel for headlines, evoking the scripted nature of traditional invitations. 

**Manrope** is used for body text and functional labels to ensure clarity, high legibility, and a modern technical balance against the serif headings. Letter spacing is increased for small labels to add a sense of luxury and "breathing room."

## Layout & Spacing
The layout follows a **Fluid Grid** model with a maximum content width of 1280px for desktop. It uses a 12-column structure on desktop and a 4-column structure on mobile.

Spacial rhythm is intentionally generous. We utilize "Editorial Whitespace"—larger than standard margins—to create a sense of calm and exclusivity. Vertical spacing between sections (e.g., `spacing.xl`) is significant to prevent the intricate floral patterns of the product images from feeling cluttered.

## Elevation & Depth
Depth is created through **Tonal Layers** and **Soft Ambient Shadows**. Surfaces do not use harsh borders; instead, they rely on subtle shifts in background color (from Alabaster to a faint Pearl Grey) and very diffused, low-opacity shadows (10% opacity) that use a hint of the Primary Plum color in the tint.

This creates a "lifted paper" effect, mimicking the physical stacking of cardstock. High-priority items like "New In" banners may use a faint gradient or a Gold-tinted border to draw attention without breaking the minimalist aesthetic.

## Shapes
The shape language is **Soft (0.25rem)**. While the product images contain organic, floral curves, the UI containers remain structured and mostly rectilinear to maintain professional authority. 

Slightly rounded corners are applied to buttons and cards to avoid the "sharpness" of brutalism, ensuring the interface feels approachable. Decorative elements, such as image masks or dividers, may use more organic or ornate shapes to mirror the laser-cut card details.

## Components
- **Buttons:** Primary buttons use a solid Primary Plum background with white text and a subtle Gold bottom-border for a "metallic" edge effect. Ghost buttons use a 1px Gold border with Serif uppercase labels.
- **Cards:** Product cards should be borderless with a very soft ambient shadow on hover. The product name uses `headline-md` and the price uses `body-lg` in Gold.
- **Input Fields:** Use a minimalist "bottom-border only" style or a very thin Neutral-Grey outline to keep the forms feeling light and elegant.
- **Chips/Badges:** Small, pill-shaped tags for "Handmade" or "Gold Foil" should use low-opacity versions of the Primary color with dark text.
- **Dividers:** Instead of simple lines, use thin 1px lines that fade out at the edges, or a small floral glyph centered between sections.
- **Navigation:** A clean, centered top-bar navigation with high-density icons for Search, Account, and Cart.