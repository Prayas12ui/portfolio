# Design System Document: The Neural Narrative

## 1. Overview & Creative North Star
**Creative North Star: "The Synthetic Intelligence"**
This design system moves away from the "standard dashboard" aesthetic and toward a high-end, editorial experience tailored for the AI/ML space. The goal is to evoke the feeling of a sophisticated neural network—fluid, layered, and luminous. We break the "template" look by utilizing heavy asymmetric layouts, overlapping "glass" surfaces, and a typography scale that favors dramatic contrast between massive Display titles and precision-tuned Label text. 

The experience should feel like a premium terminal from the future: dark, focused, and pulsing with data.

---

## 2. Colors & Surface Philosophy
The palette is rooted in deep space (`background: #0b0e14`) with accents that mimic the bioluminescence of an active AI processor.

- **The "No-Line" Rule:** Under no circumstances should 1px solid borders be used to section off the page. Boundaries are defined exclusively through tonal shifts. For instance, a main content block using `surface-container-low` should sit on the `surface` background. The change in hex value is the divider.
- **Surface Hierarchy & Nesting:** Treat the UI as a series of physical, stacked layers.
    - **Base:** `surface-dim` (#0b0e14)
    - **Sectioning:** `surface-container-low` (#10131a)
    - **Interaction Cards:** `surface-container-high` (#1c2028)
    - **Floating Modals:** `surface-bright` (#282c36)
- **The "Glass & Gradient" Rule:** Use `primary` (#6dddff) to `secondary` (#dd8bfb) gradients for high-impact moments. For glassmorphism, use `surface-container` at 60% opacity with a `20px` backdrop-blur.
- **Signature Textures:** Apply a subtle radial gradient (e.g., `primary` at 5% opacity) in the corner of large sections to provide a "glow" that feels like data processing under the surface.

---

## 3. Typography
We utilize a dual-font system to balance technical precision with editorial authority.

- **Display & Headlines (Space Grotesk):** This is our "Editorial" voice. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) for hero sections. It should feel intentional and slightly aggressive.
- **Body & Labels (Inter):** This is our "Functional" voice. Inter provides the clean, modern sans-serif look requested.
    - **Contrast is King:** Pair a `headline-lg` title with a `label-md` uppercase subtitle (using `on-surface-variant`) to create a professional, tiered hierarchy.
    - **Readability:** Ensure `body-lg` maintains a line-height of 1.6 for long-form project descriptions to prevent eye fatigue in dark mode.

---

## 4. Elevation & Depth
In this system, depth is a result of light and layering, not shadows.

- **The Layering Principle:** To lift a card, move it from `surface-container-low` to `surface-container-highest`. The eye perceives the lighter shade as being closer to the viewer.
- **Ambient Shadows:** Only use shadows for "Floating" elements (e.g., navigation bars or tooltips). Use a diffuse shadow: `box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4)`. Avoid grey shadows; if the background is navy, the shadow should be a deeper, desaturated navy.
- **The "Ghost Border" Fallback:** If a container lacks enough contrast against its parent, use a 1px border with `outline-variant` (#45484f) at **15% opacity**. This creates a "glint" on the edge rather than a hard line.
- **Interactive Glass:** Hovering over a card should increase its `backdrop-blur` and shift its background from `surface-container-high` to `surface-bright`, simulating a physical object catching light.

---

## 5. Components

### Buttons
- **Primary:** Gradient background (`primary` to `tertiary`) with `on-primary-fixed` text. Radius: `full`.
- **Secondary:** Transparent background with a `Ghost Border`. On hover, fill with `surface-container-highest`.
- **Tertiary/Ghost:** Text-only using `primary` color. Use for low-emphasis actions like "Read More."

### Cards & Lists
- **The Card Rule:** No borders. Use `md` (0.75rem) or `lg` (1rem) corner radius. Use `surface-container-low` as the base.
- **Forbid Dividers:** Do not use `<hr>` tags. Separate list items using 16px of vertical white space or a subtle `0.5rem` stagger in the horizontal layout.

### Input Fields
- **Styling:** Use `surface-container-lowest` for the field background. 
- **States:** On focus, the `outline` should glow with a `primary_dim` soft outer shadow (blur: 10px).

### Chips
- **Selection Chips:** Use `secondary_container` with `on-secondary_container` text. These should feel like "pills" of data. Use the `sm` (0.25rem) radius for a more "technical/modular" look.

### Additional Signature Component: "The Neural Pulse"
- **The Activity Indicator:** For ML project states, use a small 8px circle with `primary` color and a CSS pulse animation. It reinforces the "live" AI enthusiast theme.

---

## 6. Do's and Don'ts

### Do:
- **Do** embrace negative space. Let the `background` breathe.
- **Do** use `on-surface-variant` (#a9abb3) for secondary text to maintain a soft visual hierarchy.
- **Do** use intentional asymmetry. A project image can bleed off the right edge of the grid to create motion.
- **Do** ensure all "glass" elements have a `backdrop-filter: blur(12px)` for legibility.

### Don't:
- **Don't** use pure white (#ffffff) for text. Use `on-background` (#ecedf6) to reduce harsh contrast on dark backgrounds.
- **Don't** use 100% opaque borders. They break the "Neural" fluid feel.
- **Don't** use standard "Drop Shadows" on cards; stick to tonal layering.
- **Don't** mix more than two accent colors in a single component. Keep the gradients sophisticated (e.g., Neon Blue to Purple), not chaotic.