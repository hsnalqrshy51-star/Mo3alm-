---
name: San3i Design System
colors:
  surface: '#f9f9ff'
  surface-dim: '#d3daea'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eefe'
  surface-container-high: '#e2e8f8'
  surface-container-highest: '#dce2f3'
  on-surface: '#151c27'
  on-surface-variant: '#57423b'
  inverse-surface: '#2a313d'
  inverse-on-surface: '#ebf1ff'
  outline: '#8b7169'
  outline-variant: '#dec0b6'
  surface-tint: '#a43c12'
  primary: '#a43c12'
  on-primary: '#ffffff'
  primary-container: '#ff7f50'
  on-primary-container: '#6c2000'
  inverse-primary: '#ffb59c'
  secondary: '#4059aa'
  on-secondary: '#ffffff'
  secondary-container: '#8fa7fe'
  on-secondary-container: '#1d3989'
  tertiary: '#006c49'
  on-tertiary: '#ffffff'
  tertiary-container: '#13ba82'
  on-tertiary-container: '#00432c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcf'
  primary-fixed-dim: '#ffb59c'
  on-primary-fixed: '#380c00'
  on-primary-fixed-variant: '#822800'
  secondary-fixed: '#dce1ff'
  secondary-fixed-dim: '#b6c4ff'
  on-secondary-fixed: '#00164e'
  on-secondary-fixed-variant: '#264191'
  tertiary-fixed: '#6ffbbe'
  tertiary-fixed-dim: '#4edea3'
  on-tertiary-fixed: '#002113'
  on-tertiary-fixed-variant: '#005236'
  background: '#f9f9ff'
  on-background: '#151c27'
  surface-variant: '#dce2f3'
typography:
  display-lg:
    fontFamily: beVietnamPro
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: beVietnamPro
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: beVietnamPro
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: beVietnamPro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: beVietnamPro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: beVietnamPro
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
  label-sm:
    fontFamily: beVietnamPro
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
  container-margin: 20px
  gutter: 16px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
---

## Brand & Style
The design system is engineered for a high-trust, on-demand service marketplace. It balances the energy of a proactive workforce with the reliability required for home maintenance. The visual language is **Corporate/Modern** with a focus on high legibility and clear action states.

The aesthetic prioritizes utility and speed, ensuring users can book services with minimal cognitive load. It utilizes a mobile-first philosophy, emphasizing thumb-friendly touch targets and a clean, airy interface that feels professional and institutional yet accessible to a wide demographic across Saudi Arabia.

## Colors
The palette is rooted in a high-contrast relationship between action and authority. 

- **Primary (Coral):** Used for primary calls to action, active states, and "Live" indicators. It suggests energy and service.
- **Secondary (Navy):** Used for headers, structural elements, and navigation to instill a sense of professionalism and trust.
- **Tertiary (Green):** Specifically reserved for "Verified" statuses, successful payment indicators, and completed task states.
- **Surface:** The background remains a very light cool grey to allow white cards to pop with subtle elevation.

## Typography
While the system defaults to a contemporary sans-serif for global consistency, the implementation in the Saudi market uses **Tajawal** for all Arabic strings. 

Typography follows a strict hierarchy to manage complex data like pricing and addresses. Numerical data (prices, ratings) should use a medium weight to ensure they are the first thing a user sees on service cards. All text alignment must default to Right-to-Left (RTL).

## Layout & Spacing
This design system utilizes a **fluid mobile grid** with a fixed 20px outer margin. 

The vertical rhythm is based on an 8px base unit. Component spacing follows a "Stack" model:
- **8px (Small):** Internal spacing for list items or grouping related labels.
- **16px (Medium):** Standard padding for cards and distance between distinct UI sections.
- **24px (Large):** Separation between primary content blocks or around floating action buttons.

On desktop/tablet, the content is constrained to a 768px max-width container to maintain the focused, mobile-app feel.

## Elevation & Depth
The system uses **Ambient Shadows** to define the z-axis. Depth is used sparingly to indicate interactable surfaces against the light grey background.

- **Level 0 (Flat):** Used for background and decorative containers.
- **Level 1 (Soft):** 0px 4px 12px rgba(0, 0, 0, 0.05). Used for service cards and input fields.
- **Level 2 (Floating):** 0px 8px 24px rgba(0, 0, 0, 0.12). Reserved for "Book Now" floating bars and active map markers.
- **Overlay:** Backdrop blurs (10px) are used behind modals to maintain context of the underlying map or list.

## Shapes
A consistent **16px (rounded-lg)** corner radius is applied to all primary containers, cards, and buttons. This high radius value softens the "industrial" nature of maintenance services, making the app feel more inviting and modern.

Smaller elements like badges and checkboxes use a **4px (soft)** radius to maintain clarity at small scales. Profile avatars and "Live Tracking" status dots remain perfectly circular.

## Components

### Service Cards
Cards must have a white background and Level 1 elevation. Images are top-aligned with a 16px radius on top corners only. The footer of the card should clearly display the service name (Secondary Color) and the starting price (Primary Color).

### Map Integration
Map markers use the Primary Color for active selections and the Secondary Color for general service clusters. The user's location is a pulsing blue dot. Live-tracking path lines should be a dashed Primary Color line.

### Verification Badges
Used for handyman profiles. A small 24x24px badge with the Tertiary (Green) color and a white checkmark. This should always appear next to the provider's name.

### Wallet Cards
Gradient-based containers using the Secondary Navy as the base, featuring a high-contrast white "Balance" display. These cards should have an inner padding of 24px to feel premium.

### Inputs & Selectors
Fields use a 1px border (#E5E7EB) which thickens and changes to the Secondary color on focus. Labels are always RTL aligned and positioned above the field.

### Buttons
- **Primary:** Solid Coral with White text. Minimum height 56px for mobile accessibility.
- **Secondary:** White background with Navy border and Navy text.
- **Status Indicators:** Small caps, bold labels used for "In Progress" (Orange) or "Completed" (Green).