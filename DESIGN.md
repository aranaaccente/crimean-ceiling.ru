# Design System Document: The Celestial Canvas

## 1. Overview & Creative North Star
**Creative North Star: "The Digital Atrium"**
For 'Crimean Ceilings,' we are not just selling a product; we are selling the volume of space above one's head. The design must feel as expansive, airy, and premium as a master-crafted ceiling. We move away from the "flat web" by embracing **The Digital Atrium**—a philosophy where the UI feels like a high-end architectural visualization. 

We break the "template" look through **intentional asymmetry**. Hero sections should feature overlapping elements—typography that bleeds behind product imagery and glass containers that float over "nebulous" background blobs. This creates a sense of three-dimensional depth, mirroring the physical installation of a premium ceiling.

## 2. Colors & Surface Philosophy
The palette is rooted in the deep void of a night sky, contrasted by high-tech, luminous azures.

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders for sectioning. Structural separation must be achieved exclusively through:
- **Tonal Shifts:** Transitioning from `surface` (#13131a) to `surface_container_low` (#1b1b23).
- **Vertical Air:** Utilizing the high end of our Spacing Scale (16, 20, 24) to let content breathe.
- **Glass Boundaries:** Using `backdrop-blur` to define an edge without a stroke.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. 
- **Base Layer:** `background` (#13131a).
- **Secondary Sectioning:** `surface_container_low` (#1b1b23) for large content blocks.
- **Interactive Cards:** `surface_container` (#1f1f27) nested within the low-tier section to create a soft, natural "lift."

### The "Glass & Gradient" Signature
To achieve the "Tech-Focused" requirement, use **Glassmorphism** for floating UI elements (like price calculators or contact widgets). Use `surface_variant` at 40% opacity with a `20px` backdrop blur. 
*   **Signature Gradient:** For primary CTAs and high-impact accents, use a linear gradient from `primary_container` (#0ea5e9) to `secondary_container` (#0053db) at a 135-degree angle.

## 3. Typography
We utilize a high-contrast pairing: **Manrope** for architectural authority and **Inter** for technical precision.

| Role | Token | Font | Size | Case/Weight | Intent |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `display-lg` | Manrope | 3.5rem | Bold | Hero statements; high-end editorial feel. |
| **Headline**| `headline-lg`| Manrope | 2rem | Semi-Bold | Section introductions. |
| **Title** | `title-lg` | Inter | 1.375rem| Medium | Card titles and featured benefits. |
| **Body** | `body-lg` | Inter | 1rem | Regular | Content-heavy descriptions. |
| **Label** | `label-md` | Inter | 0.75rem | Bold/Caps | Technical specs, "Overlines," and Small CTAs. |

**Editorial Note:** Use `display-lg` with tight letter-spacing (-0.02em) to create a "heavy" premium look that contrasts with the "lightness" of the glass elements.

## 4. Elevation & Depth
Depth is the core of this system. We avoid the "drop shadow" of the 2010s in favor of **Ambient Tonal Layering**.

*   **The Layering Principle:** Instead of a shadow, place a `surface_container_highest` (#34343c) element on top of a `surface_dim` (#13131a) background. The delta in luminance creates the perception of height.
*   **Ambient Shadows:** If a floating state is required (e.g., a modal), use a shadow with a 60px blur, 0% spread, and a color derived from `on_primary_fixed_variant` at 8% opacity. This mimics light passing through blue-tinted glass.
*   **The "Ghost Border" Fallback:** If accessibility requires a border, use `outline_variant` (#3e4850) at **15% opacity**. It should be felt, not seen.

## 5. Components

### Buttons
- **Primary:** Gradient fill (`primary_container` to `secondary_container`), `9999px` (full) radius. Use a subtle inner-glow (white 10%) on the top edge to simulate a physical edge.
- **Secondary (Glass):** `surface_variant` at 20% opacity, backdrop-blur 12px, Ghost Border (15% opacity).
- **Tertiary:** Text-only in `primary`, using `label-md` for a tech-chic aesthetic.

### Cards & Lists
- **Rule:** No dividers. Use `Spacing: 8` (2.75rem) to separate list items.
- **Card Style:** `surface_container_low` background, `xl` (1.5rem) corner radius. For "Featured" cards, apply a 2px `primary` top-border only to lead the eye.

### Interactive "Tech" Elements
- **Floating Blobs:** Use `primary_fixed_dim` at 5% opacity. These should be placed behind content, animated with a slow `15s` pulse/move duration.
- **Animated Counters:** Use `display-md` in `primary` color. These represent technical precision (e.g., "1,200+ m² installed").

### Input Fields
- **Background:** `surface_container_lowest`.
- **Active State:** Border shifts to `primary`, with a soft `primary` outer glow (4px blur).

## 6. Do's and Don'ts

### Do:
- **Use "White Space" as a Luxury:** Treat empty space as a premium material. More space = more expensive feel.
- **Asymmetric Layouts:** Place a large heading on the left and a glass-morphic stat card offset to the right.
- **Subtle Grids:** Use `outline_variant` at 5% opacity to create a background "blueprint" grid that reinforces the tech/construction theme.

### Don't:
- **No Pure Black:** Never use `#000000`. Use the `background` token (#13131a) to maintain depth and color-bleed.
- **No Harsh Dividers:** Avoid horizontal rules `<hr>`. They "cut" the ceiling height we are trying to project.
- **No Stock Shadows:** Never use high-opacity, small-blur shadows. They make the UI feel "cheap" and "pasted on."