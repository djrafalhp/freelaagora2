---
name: Agile Shift
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#434656'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#737688'
  outline-variant: '#c3c5d9'
  surface-tint: '#004ced'
  primary: '#003ec7'
  on-primary: '#ffffff'
  primary-container: '#0052ff'
  on-primary-container: '#dfe3ff'
  inverse-primary: '#b7c4ff'
  secondary: '#006d37'
  on-secondary: '#ffffff'
  secondary-container: '#6afe9c'
  on-secondary-container: '#00743a'
  tertiary: '#3f4f65'
  on-tertiary: '#ffffff'
  tertiary-container: '#57677e'
  on-tertiary-container: '#d6e6ff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dde1ff'
  primary-fixed-dim: '#b7c4ff'
  on-primary-fixed: '#001452'
  on-primary-fixed-variant: '#0038b6'
  secondary-fixed: '#6afe9c'
  secondary-fixed-dim: '#4ae183'
  on-secondary-fixed: '#00210c'
  on-secondary-fixed-variant: '#005228'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  headline-xl:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
  headline-md:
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
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 14px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 48px
---

## Brand & Style
The design system is engineered for a high-velocity labor marketplace. The brand personality centers on **Agility, Security, and Professionalism**, moving away from the "gig economy" chaos toward a structured, reliable "shift-based" economy.

The visual style is **Corporate Modern with a Tech-Forward edge**. It utilizes a clean, airy layout with generous white space to reduce cognitive load for users making quick hiring decisions. The interface prioritizes clarity through high-quality typography and a systematic approach to depth, ensuring that trust is established the moment a user interacts with a shift card or payment modal.

## Colors
The color palette is strategic and functional:
- **Primary (Electric Blue):** Used for primary actions, navigation, and brand-critical touchpoints. It evokes professional confidence and technological precision.
- **Secondary (Soft Mint):** Reserved for success states, payment confirmations, and "Verified" status indicators. It is designed to be calming and positive.
- **Neutral (Slate & Steel):** A sophisticated range of cool greys used for text, borders, and backgrounds to maintain a clean, "SaaS-like" professional environment.
- **Semantic Colors:** Warning (Amber) for pending shifts and Error (Red) for cancellations follow standard accessibility patterns.

## Typography
This design system utilizes **Inter** exclusively to leverage its exceptional legibility and neutral, modern character. 

- **Headlines:** Use a tighter letter-spacing for large titles to create a strong visual "anchor" for shift details.
- **Body:** Standardized on a 16px base for optimal readability on mobile devices.
- **Labels:** Used for badges and status indicators, often paired with medium or semi-bold weights to ensure they stand out even at small sizes.

## Layout & Spacing
The system follows a **4px baseline grid** to ensure mathematical harmony between elements. 

- **Mobile:** Uses a single-column fluid layout with 16px horizontal margins. Shift cards span the full width of the container.
- **Desktop:** Employs a 12-column fixed grid (max-width 1280px). Content is centered with ample gutters to prevent information density fatigue.
- **Rhythm:** Vertical spacing between unrelated sections should use `xl` (32px), while spacing between elements within a card (e.g., Title to Price) should use `sm` (8px).

## Elevation & Depth
To convey security and professionalism, depth is achieved through **Soft Ambient Shadows** rather than harsh borders.

- **Level 0 (Base):** Used for the main background (`#F8FAFC`).
- **Level 1 (Surface):** White backgrounds (`#FFFFFF`) with a subtle 1px border in a very light neutral tint.
- **Level 2 (Cards):** Used for Shift Cards. Features a diffuse shadow: `0px 4px 12px rgba(0, 0, 0, 0.05)`.
- **Level 3 (Overlay):** Used for Modals and Bottom Sheets. Features a deeper shadow: `0px 12px 32px rgba(0, 0, 0, 0.12)`.

## Shapes
The shape language is friendly yet structured, utilizing **Rounded (8px-16px)** corners.

- **Standard Elements:** Buttons and Input fields use 8px (`rounded-md`).
- **Containers:** Shift cards and Modals use 16px (`rounded-xl`) to create a distinct, modern containerized look.
- **Badges:** Use a fully rounded pill shape (100px) to distinguish them from interactive buttons.

## Components
Consistent implementation of these components is vital for the platform's efficiency:

- **Shift Cards:** The centerpiece component. Must include a clear Headline (Job Title), a Secondary Color badge for "Pay Rate," and a clear status indicator. Use `elevation-2` and `rounded-xl`.
- **Action Buttons:**
    - *Primary:* Filled Electric Blue with white text. High contrast for "Apply Now" or "Post Shift."
    - *Secondary:* Outlined or ghost buttons for "View Details" or "Cancel."
- **Status Badges:** 
    - *Pendente:* Amber background with dark amber text.
    - *Aceito:* Primary Blue tint with Primary Blue text.
    - *Pago:* Secondary Green tint with dark green text.
- **Input Fields:** Use a 1px border in Neutral-300. On focus, the border transitions to Primary Blue with a 2px soft glow.
- **Category Chips:** Small, low-contrast grey backgrounds with 12px labels. They should be easily scannable and non-intrusive.
- **Bottom Sheets (Mobile):** For quick shift filtering and sorting, using a 16px top-radius and a subtle handle indicator.