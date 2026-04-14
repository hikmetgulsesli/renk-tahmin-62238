# Design System Document: The Chromatic Observer

## 1. Overview & Creative North Star
**Creative North Star: "The Neon Observatory"**

This design system moves away from the "gamified" clutter typical of educational apps, leaning instead into a high-end, editorial aesthetic. It treats color not just as a game mechanic, but as a scientific specimen. By utilizing deep obsidian voids and vibrant, neon-inflected feedback loops, we create an environment of "Focused Immersion." 

We break the "standard template" look through **intentional asymmetry**—large, heroic hex codes offset against minimalist controls—and **tonal depth**. The UI should feel like a sophisticated laboratory instrument: precise, premium, and calm, allowing the user’s focus to remain entirely on the nuances of color theory.

---

## 2. Colors & Surface Architecture
Our palette is rooted in the contrast between the infinite void of the background and the surgical precision of the accents.

### The Palette (Material Design 3 Logic)
- **Base Surfaces:** `background (#060e20)`, `surface (#060e20)`.
- **Accents (The Feedback Loop):** 
    - *Success:* `primary (#69f6b8)` / `primary_container (#06b77f)`
    - *Error:* `secondary (#ff716a)` / `secondary_container (#a80619)`
- **Atmospherics:** `tertiary (#699cff)` for neutral interactions or hints.

### The "No-Line" Rule
**Prohibit 1px solid borders for sectioning.** 
Structural boundaries must be defined solely through background color shifts. To separate a game board from the navigation, transition from `surface` to `surface_container_low`. If a container needs more prominence, escalate to `surface_container_high`.

### Surface Hierarchy & Nesting
Treat the UI as stacked sheets of obsidian glass.
*   **Level 0 (Base):** `surface` (#060e20) - The infinite background.
*   **Level 1 (Sections):** `surface_container_low` (#091328) - For grouping related game elements.
*   **Level 2 (Cards/Interactive):** `surface_container_highest` (#192540) - For the active color puzzle or input area.

### The "Glass & Gradient" Rule
To avoid a flat, "Bootstrap" feel, use **Glassmorphism** for floating overlays (e.g., "Doğru Bildiniz!" modals). Use `surface_bright` at 60% opacity with a `24px` backdrop blur. Main action buttons should utilize a subtle linear gradient from `primary` to `primary_container` to provide a tactile, "lit from within" quality.

---

## 3. Typography: The Editorial Edge
We pair the utilitarian clarity of **Inter** with the architectural character of **Space Grotesk**.

*   **The Hero (Display & Headline):** Use **Space Grotesk**. Its geometric quirks mirror the precision of color hex codes. 
    - `display-lg`: For the primary Hex Code display (#FFFFFF). It should feel like a piece of art.
*   **The Utility (Title & Body):** Use **Inter**. This handles all Turkish instructional text (e.g., "Rengi tahmin et," "Sonraki Bölüm").
    - **Turkish Language Note:** Pay close attention to the heights of 'İ' and 'ğ'. Increase `line-height` by 10% for body text to ensure Turkish diacritics don't feel cramped in the dark UI.

---

## 4. Elevation & Depth
In this system, light is the only thing that creates volume.

*   **Tonal Layering:** Instead of shadows, place a `surface_container_lowest` card inside a `surface_container_high` area to create "etched" depth.
*   **Ambient Shadows:** For floating elements, use a `48px` blur with 6% opacity. The shadow color should be sampled from the `surface_variant` (#192540), not pure black.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility, use `outline_variant` (#40485d) at **15% opacity**. It should be felt, not seen.
*   **Tactile Feedback:** On press, buttons should "sink" (scale 0.96) and lose their glass blur, simulating a physical depression into the obsidian surface.

---

## 5. Components

### Buttons (Tactile & Luminous)
- **Primary:** Gradient `primary` to `primary_container`. Large radius (`xl: 3rem`). No border. High-contrast `on_primary` text.
- **Secondary (Tertiary Variant):** `surface_container_highest` background with a `primary` Ghost Border.
- **State Change:** When a user selects a color, the button should "glow" by applying a soft `primary` outer shadow (12% opacity).

### Color Specimen Cards
- **Construction:** Use `surface_container_highest`. 
- **Rule:** Forbid divider lines. Use `md: 1.5rem` vertical spacing to separate the color preview from the Turkish label ("Tahmininiz").

### Hex Input Fields
- **Style:** Minimalist. No box, just a `surface_container_lowest` background with `xl` rounded corners. 
- **Active State:** The field background shifts to `surface_bright` with a subtle `tertiary` glow.

### Success/Failure Toasts
- **Style:** Full Glassmorphism. 
- **Correct:** `primary_container` at 40% opacity + backdrop blur + `on_primary_container` text.
- **Wrong:** `secondary_container` at 40% opacity + backdrop blur + `on_secondary_container` text.

---

## 6. Do's and Don'ts

### Do
- **DO** use generous whitespace (The "Breath" principle). 
- **DO** capitalize Hex Codes (e.g., #FF5733) to maintain the "Specimen" look.
- **DO** use the `xl` (3rem) corner radius for main containers to keep the "Modern Minimalist" vibe soft.
- **DO** ensure Turkish character support for all font weights.

### Don't
- **DON'T** use `000000` (Pure Black). It kills the depth of the glass effects. Use `surface_container_lowest`.
- **DON'T** use standard 1px borders. If you feel you need one, increase the background contrast instead.
- **DON'T** use bright white text for everything. Use `on_surface_variant` (#a3aac4) for secondary info to maintain the dark-mode hierarchy.
- **DON'T** use sharp corners. Everything should feel smooth and tactile to the touch.