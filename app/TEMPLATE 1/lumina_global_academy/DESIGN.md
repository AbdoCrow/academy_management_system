---
name: Lumina Global Academy
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#434653'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#737784'
  outline-variant: '#c3c6d5'
  surface-tint: '#2059c0'
  primary: '#1c56be'
  on-primary: '#ffffff'
  primary-container: '#3e70d8'
  on-primary-container: '#fefcff'
  inverse-primary: '#b1c5ff'
  secondary: '#665785'
  on-secondary: '#ffffff'
  secondary-container: '#dcc9fe'
  on-secondary-container: '#615280'
  tertiary: '#894d00'
  on-tertiary: '#ffffff'
  tertiary-container: '#ac6200'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b1c5ff'
  on-primary-fixed: '#001946'
  on-primary-fixed-variant: '#00419d'
  secondary-fixed: '#eaddff'
  secondary-fixed-dim: '#d1bef3'
  on-secondary-fixed: '#21133d'
  on-secondary-fixed-variant: '#4e3f6c'
  tertiary-fixed: '#ffdcc0'
  tertiary-fixed-dim: '#ffb875'
  on-tertiary-fixed: '#2d1600'
  on-tertiary-fixed-variant: '#6b3b00'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
  hub-arabic-gold: '#D4AF37'
  hub-english-crimson: '#C8102E'
  hub-french-azure: '#0055A4'
  status-attended: '#2D6A4F'
  status-noshow: '#D90429'
  status-upcoming: '#5080E9'
  surface-white: '#FFFFFF'
typography:
  headline-xl:
    fontFamily: Hanken Grotesk
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  button-text:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-margin-sm: 16px
  container-margin-lg: 32px
  gutter: 16px
  card-padding: 20px
  section-gap: 48px
---

## Brand & Style

The design system is engineered for a premium international language academy, balancing academic rigor with modern accessibility. The brand personality is **authoritative, polyglot, and technologically advanced**. It seeks to evoke a sense of global connection and personal growth through structured learning.

The visual style follows a **Modern Corporate** aesthetic with a **Glassmorphic** twist. It utilizes clean, high-contrast surfaces, ample white space, and subtle depth layers to organize complex information (like class schedules and language hubs). The UI is optimized for a Flutter-based multi-platform experience, ensuring that whether a student is on a mobile device or a desktop, the interface feels cohesive and high-performance. 

Key visual principles:
- **Clarity first:** Information hierarchy is strictly enforced through typography and color-coded hubs.
- **Dynamic accents:** While the core remains professional, each language vertical (Arabic, English, French) receives a distinct accent to aid navigation and visual identity.
- **Precision:** Tight alignment and consistent geometry reflect the discipline of language learning.

## Colors

The color strategy uses a hierarchy of "Professional Trust" and "Functional Vibrancy."

- **Primary & Secondary:** A vibrant "Lumina Blue" (`#5080E9`) serves as the primary action color, symbolizing technology and education. This is grounded by a deep "Midnight Navy" (`#12032E`) used for high-level branding, typography, and navigation to establish authority.
- **Language Hubs:** Specific accents are used sparingly to identify language tracks. Gold represents the rich heritage of Arabic, Crimson for the English program, and Azure for French. These should appear in progress bars, category tags, and subtle card borders.
- **Functional Semantics:** Status indicators for attendance use high-visibility green and red, while "Upcoming" sessions default to the primary blue.
- **Backgrounds:** Use `#F5F5F5` for page backgrounds to reduce eye strain, reserving `#FFFFFF` for elevated cards and input areas.

## Typography

The typography system is designed for high legibility across Latin and Arabic scripts (where Be Vietnam Pro offers excellent vertical metrics that align well with modern Arabic typefaces).

- **Headlines:** Use **Hanken Grotesk**. Its sharp, contemporary geometry feels professional and precise. Bold weights should be used for course titles and section headers.
- **Body Text:** Use **Be Vietnam Pro**. It is warmer and more approachable than standard system fonts, making long-form educational content easier to digest.
- **Utility & Data:** Use **JetBrains Mono** for status labels, timers, and metadata. The monospaced nature helps in aligning class times and countdowns perfectly, reinforcing the "high-tech" feel.

**Scaling:** On mobile devices, `headline-xl` should be avoided; use `headline-lg-mobile` to ensure the title fits the viewport width.

## Layout & Spacing

This design system uses a **Fluid Grid** model based on an 8px rhythm to ensure perfect alignment in Flutter.

- **Desktop:** A 12-column grid with 32px side margins and 24px gutters. Content should be centered with a max-width of 1280px.
- **Tablet:** An 8-column grid with 24px margins. 
- **Mobile:** A 4-column grid with 16px margins. Course cards should stack vertically.

**Spacing Rhythm:** Use "base" increments (8, 16, 24, 32, 48, 64) for all paddings and margins. Grouped elements (like a label and an input) should use 8px spacing, while distinct sections should use 48px to maintain the "clean" and "organized" mood.

## Elevation & Depth

Visual hierarchy is established through **Tonal Layers** and **Subtle Ambient Shadows**.

- **Level 0 (Background):** `#F5F5F5` - The base canvas.
- **Level 1 (Cards/Surface):** `#FFFFFF` - Used for course cards and main content areas. It features a very soft, diffused shadow: `0px 4px 20px rgba(18, 3, 46, 0.05)`.
- **Level 2 (Active/Floating):** Used for dropdowns and modals. These use a more pronounced shadow and a 1px border using `#12032E` at 5% opacity to define the edges against the background.
- **Glassmorphism:** For the navigation bar and the "Live Timer" overlay, use a backdrop blur (12px) with a semi-transparent white fill (80% opacity). This maintains the "high-tech" educational aesthetic while keeping the UI feeling light.

## Shapes

The shape language is **"Rounded"** to balance professionalism with accessibility. 

- **Standard Elements:** Buttons, input fields, and cards use the `rounded-md` (0.5rem) setting. This provides a modern, clean-edge look without being too sharp or aggressively circular.
- **Indicators:** Status chips (e.g., "Attended") and Language Hub tags use the `rounded-xl` (1.5rem) setting to create a "pill" effect, making them easily distinguishable from actionable buttons.
- **Imagery:** Course thumbnails should follow the standard `rounded-md` corner radius to maintain grid harmony.

## Components

### Buttons
- **Primary:** Solid `#5080E9` with white text. High-emphasis for "Book Now" or "Start Lesson."
- **Secondary:** Outlined with `#5080E9` and a 2px stroke. Used for secondary actions.
- **Timer/Action:** Uses the `secondary_color` (`#12032E`) for a high-contrast, "urgent" feel when a class is live.

### Course Cards
- Cards feature a top-aligned image, followed by a `hub-accent` tag (Gold/Crimson/Azure).
- Content includes the course title (`headline-md`), a brief description (`body-sm`), and a bottom-aligned status indicator.
- Hover/Active states should subtly lift the card (increase shadow spread).

### Status Indicators
- **Attended:** Pill-shaped, light green background with dark green text.
- **No-Show:** Pill-shaped, light red background with dark red text.
- **Upcoming:** Pill-shaped, primary blue background with white text.

### Input Fields
- Clean, white backgrounds with a 1px border. 
- On focus, the border transitions to `primary_color` with a subtle 2px outer glow.
- Labels are always positioned above the field using `label-caps`.

### Language Hub Switcher
- A persistent toggle or segmented control that allows users to switch between the Arabic, English, and French academies. Each segment, when active, adopts the corresponding hub's accent color.