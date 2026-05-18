---
name: Mechanical Precision & Heritage
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#444651'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#747782'
  outline-variant: '#c4c6d2'
  surface-tint: '#3d5ca2'
  primary: '#001a48'
  on-primary: '#ffffff'
  primary-container: '#002d72'
  on-primary-container: '#7a97e2'
  inverse-primary: '#b1c5ff'
  secondary: '#a04100'
  on-secondary: '#ffffff'
  secondary-container: '#fe6b00'
  on-secondary-container: '#572000'
  tertiary: '#171b33'
  on-tertiary: '#ffffff'
  tertiary-container: '#2c3049'
  on-tertiary-container: '#9498b6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b1c5ff'
  on-primary-fixed: '#001946'
  on-primary-fixed-variant: '#224489'
  secondary-fixed: '#ffdbcc'
  secondary-fixed-dim: '#ffb693'
  on-secondary-fixed: '#351000'
  on-secondary-fixed-variant: '#7a3000'
  tertiary-fixed: '#dee0ff'
  tertiary-fixed-dim: '#c1c4e5'
  on-tertiary-fixed: '#161a32'
  on-tertiary-fixed-variant: '#414560'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  display-lg:
    fontFamily: Metropolis
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Metropolis
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Metropolis
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Metropolis
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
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
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base-unit: 8px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
  max-width: 1280px
---

## Brand & Style

The brand personality for this design system bridges the gap between historic family craftsmanship and cutting-edge automotive technology. It is designed to evoke an emotional response of absolute reliability, safety, and meticulous attention to detail.

The visual style is **Corporate / Modern** with a lean toward **Minimalism**. It utilizes expansive white space to suggest a clean, organized workshop environment, while using bold, technical accents to communicate expertise. The interface avoids unnecessary flourishes, focusing instead on high-legibility typography and structured information hierarchy to serve a diverse audience—from long-time local residents to modern corporate fleet managers.

## Colors

The palette is anchored by a deep **Navy Blue**, representing the brand's long-standing authority and stability in the Bolzano region. A high-energy **Orange** is used exclusively for calls to action and critical status indicators, ensuring a high-contrast focal point that guides users toward conversion.

- **Primary (Navy Blue):** Used for headers, core branding, and primary navigation elements.
- **Secondary (Orange):** Reserved for "Book an Appointment," "Emergency Call," and primary buttons.
- **Tertiary (Slate):** Used for technical details, icons, and secondary backgrounds.
- **Neutrals:** A range of cool grays and pure whites maintain the technical, "clean room" aesthetic of a modern body shop.

## Typography

This design system uses a dual-font strategy to balance architectural strength with functional clarity. 

**Metropolis** is the headline face; its geometric structure feels engineered and precise, mirroring the technical nature of automotive repair. **Inter** is used for all body copy and labels, chosen for its exceptional legibility and neutral, professional tone. To maintain a technical aesthetic, labels often utilize small-caps or increased letter spacing to suggest a "spec-sheet" or blueprint feel.

## Layout & Spacing

The layout follows a **Fixed Grid** system for desktop to maintain a controlled, professional presentation, transitioning to a fluid model for mobile devices. 

- **Desktop:** 12-column grid with a 1280px max-width. Large 64px margins create a "gallery" feel for vehicle photography.
- **Tablet:** 8-column grid with 32px margins.
- **Mobile:** 4-column grid with 16px margins.

The spacing rhythm is built on an **8px base-unit**. All padding and margins must be multiples of 8 (e.g., 8, 16, 24, 32, 48, 64) to ensure mathematical consistency across the interface. Use generous vertical padding between sections (80px+) to emphasize the premium, unhurried nature of the family-run service.

## Elevation & Depth

To maintain a clean, modern aesthetic, this design system prioritizes **Tonal Layers** and **Low-contrast Outlines** over heavy shadows.

1.  **Level 0 (Base):** Solid white or very light gray (#F8F9FA) backgrounds.
2.  **Level 1 (Cards/Containers):** Defined by a 1px solid border (#E9ECEF) rather than a shadow. This creates a "blueprint" feel.
3.  **Level 2 (Interactive):** When a user interacts with a card or dropdown, a subtle, highly diffused ambient shadow (10% opacity Navy Blue) is applied to indicate lift without cluttering the UI.
4.  **Overlay:** Use backdrop blurs (Glassmorphism) for navigation bars and modals to maintain context of the underlying content.

## Shapes

The shape language is **Soft (0.25rem)**. While sharp edges can feel overly aggressive, and pill-shapes can feel too casual, the subtle 4px radius on buttons and containers strikes a balance of professional precision and approachability.

- **Small elements (Buttons, Inputs):** 4px (0.25rem) radius.
- **Medium elements (Cards, Modals):** 8px (0.5rem) radius.
- **Featured Imagery:** Should remain sharp (0px) to emphasize the "raw" technical reality of automotive metalwork and paint.

## Components

### Buttons
- **Primary:** Solid Orange with White text. Bold weight. Used exclusively for high-intent actions.
- **Secondary:** Solid Navy Blue with White text. Used for general navigation and information requests.
- **Tertiary:** Transparent background with a Navy Blue outline.

### Input Fields
Inputs should feature a subtle light-gray background (#F1F3F5) with a 1px bottom border that thickens and changes to Navy Blue on focus. Labels should always be visible (never placeholder-only) using the `label-sm` typography style.

### Service Cards
Cards used for listing services (e.g., "Carrozzeria," "Verniciatura") use a vertical stack: a high-quality image at the top, followed by a Metropolis headline, and a short Inter body description. The entire card has a 1px gray border.

### Status Chips
Used for "In Progress" or "Completed" repair updates. These use low-saturation background tints of the primary colors with high-saturation text to remain subtle but readable.

### Appointment List
For the user dashboard, lists are separated by clean horizontal hairlines with generous 24px vertical padding between items to ensure clarity and ease of touch on mobile devices.