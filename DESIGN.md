---
name: Luminous Emerald System
colors:
  surface: '#121413'
  surface-dim: '#121413'
  surface-bright: '#383a38'
  surface-container-lowest: '#0d0f0e'
  surface-container-low: '#1a1c1b'
  surface-container: '#1e201f'
  surface-container-high: '#282a29'
  surface-container-highest: '#333534'
  on-surface: '#e2e3e0'
  on-surface-variant: '#bdcabf'
  inverse-surface: '#e2e3e0'
  inverse-on-surface: '#2f3130'
  outline: '#88948a'
  outline-variant: '#3e4941'
  surface-tint: '#76daa3'
  primary: '#76daa3'
  on-primary: '#003921'
  primary-container: '#3ca270'
  on-primary-container: '#00311c'
  inverse-primary: '#006d44'
  secondary: '#c6c7c5'
  on-secondary: '#2f3130'
  secondary-container: '#454746'
  on-secondary-container: '#b5b5b3'
  tertiary: '#45dfa4'
  on-tertiary: '#003825'
  tertiary-container: '#00a574'
  on-tertiary-container: '#003120'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#92f7be'
  primary-fixed-dim: '#76daa3'
  on-primary-fixed: '#002111'
  on-primary-fixed-variant: '#005232'
  secondary-fixed: '#e2e3e0'
  secondary-fixed-dim: '#c6c7c5'
  on-secondary-fixed: '#1a1c1b'
  on-secondary-fixed-variant: '#454746'
  tertiary-fixed: '#68fcbf'
  tertiary-fixed-dim: '#45dfa4'
  on-tertiary-fixed: '#002114'
  on-tertiary-fixed-variant: '#005137'
  background: '#121413'
  on-background: '#e2e3e0'
  surface-variant: '#333534'
typography:
  display-lg:
    fontFamily: Manrope
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.03em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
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

This design system is built upon a foundation of **Modernism** fused with **Glassmorphism**, specifically tailored for a premium dark-mode experience. The brand personality is high-performance, sophisticated, and energetic. It aims to evoke a sense of precision and technological advancement through the use of deep, obsidian surfaces contrasted against a singular, hyper-vibrant accent.

The aesthetic relies on the interplay between void-like backgrounds and luminous "emerald" bioluminescence. It is designed for users who value high-density information presented with editorial clarity and a luxurious, futuristic edge.

## Colors

The palette is anchored by **Luminous Forest Green (#1b8a5a)**, a high-chroma emerald that serves as the primary action color. This vibrant hue is engineered to "glow" against the ultra-dark backgrounds, creating a clear visual hierarchy and a sense of depth.

- **Primary:** The core driver for CTA buttons, active states, and critical branding.
- **Secondary/Surface:** Deep, desaturated greens and charcoals used to define UI boundaries without breaking the dark-mode immersion.
- **Accents:** A lighter, minty tertiary (#34d399) is used sparingly for success states and data visualization to provide tonal range within the green spectrum.
- **Neutral:** A range of cool greys with a slight forest-green tint to maintain color harmony across the entire interface.

## Typography

The design system utilizes **Manrope** as the primary typeface for its modern, geometric construction and exceptional legibility in dark environments. For technical metadata and system labels, **JetBrains Mono** is introduced to reinforce the "high-performance" brand narrative.

Headlines should utilize tighter letter-spacing and heavier weights to command attention. Body text maintains a generous line-height to prevent "haloing" (the visual vibration of light text on dark backgrounds). Labels are set in uppercase monospaced type to distinguish them clearly from interactive body content.

## Layout & Spacing

The layout follows a **12-column fluid grid** for desktop and a **4-column grid** for mobile. A strict 8px base unit (the "spacing power-of-two") dictates all margins, paddings, and component heights to ensure mathematical harmony.

On desktop, the layout utilizes wide margins to create a focused, "letterboxed" experience for content. Mobile layouts prioritize vertical density while maintaining a minimum 16px safe area on the horizontal axis. Spacing between sections should be aggressive (80px+) to allow the premium glassmorphic elements enough breathing room to be appreciated.

## Elevation & Depth

Depth is achieved through **Backdrop Blurs** and **Tonal Layering** rather than traditional drop shadows. 

1.  **Level 0 (Floor):** The deepest background color (#0a0c0b).
2.  **Level 1 (Card):** A slightly lighter surface (#161817) with a subtle 1px inner border (Emerald at 10% opacity) to define edges.
3.  **Level 2 (Floating):** Semi-transparent surfaces with a `20px` blur radius, simulating frosted glass. 
4.  **Interactive Glow:** Primary elements (like buttons) utilize a soft, 20px spread "Ambient Glow" using the primary color at 20% opacity to simulate light emission.

Outlines are preferred over heavy shadows to maintain the "clean and sharp" aesthetic.

## Shapes

The design system employs a **Rounded (0.5rem)** shape language. This softens the technical aesthetic, making the interface feel approachable yet engineered. 

- **Containers:** 1rem (rounded-lg) for main content cards.
- **Components:** 0.5rem (base) for buttons and input fields.
- **Pill Elements:** Full rounding is reserved exclusively for "Status Chips" and "Search Bars" to distinguish them from actionable buttons.

## Components

### Buttons
Primary buttons use a solid Luminous Emerald (#1b8a5a) fill with white text. Hover states should introduce a "brightness" increase and a soft emerald outer glow. Ghost buttons use a 1px emerald stroke.

### Input Fields
Inputs feature a dark surface with a subtle 1px border. Upon focus, the border transitions to a solid Emerald with a faint background tint (5% opacity) to indicate activity. Labels are always monospaced and positioned above the field.

### Cards
Cards are the primary container. They utilize the Level 1 elevation (Surface) with a 1px "Emerald-tinted" border. In some instances, a glassmorphic effect with 15% opacity is used for overlay panels to maintain context of the background.

### Chips & Tags
Small, pill-shaped elements using a desaturated version of the primary color for the background and the Luminous Emerald for the text. This ensures readability without competing with primary CTA buttons.

### Lists
List items are separated by thin, low-contrast dividers (#1a1c1b). Active list items are signaled by a 4px vertical "emerald bar" on the left edge.