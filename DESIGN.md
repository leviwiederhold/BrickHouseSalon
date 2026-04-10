```markdown
# Design System Strategy: The Tactile Editorial

## 1. Overview & Creative North Star
The North Star for this design system is **"The Tactile Editorial."** 

We are moving away from the clinical, flat "SaaS" aesthetic and toward the feeling of a premium, high-production lifestyle magazine. This system rejects generic "boxiness" in favor of an intentional, grounded layout that mimics physical layers—linen paper stacked on warm clay. By utilizing extreme typographic scale and intentional asymmetry, we establish "The Brick House Salon" not just as a business, but as a local institution of craft and heritage. 

We break the "template" look through:
- **Tonal Sectioning:** Eliminating lines to let color define the space.
- **Asymmetric Balance:** Off-setting text and imagery to create a modern, curated flow.
- **Material Depth:** Using surface tokens to create a "stacked" physical reality.

---

## 2. Colors & Surface Architecture

The palette is rooted in the earth. The interaction between the **Warm White (#FAF7F3)** and **Deep Brick Red (#8C3B2A)** creates an immediate sense of heat and hospitality.

### The "No-Line" Rule
Explicitly: **No 1px solid borders are permitted for sectioning.** To separate a testimonial section from a service menu, shift the background color from `surface` to `surface_container_low`. Boundaries must be felt, not seen.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the surface-container tiers to define importance:
- **Level 0 (Foundation):** `surface` or `background` for the primary page flow.
- **Level 1 (Sub-sections):** `surface_container_low` for large, full-bleed content blocks.
- **Level 2 (Interactive Elements):** `surface_container_lowest` for cards or "paper" elements that need to feel like they are sitting on top of the foundation.

### The Glass & Gradient Rule
To prevent the brand from feeling "stagnant," apply subtle depth:
- **CTAs:** Instead of flat `primary`, use a subtle linear gradient from `primary` (#6E2516) to `primary_container` (#8C3B2A). This adds a "fired clay" luminosity.
- **Floating Navigation:** Use Glassmorphism. Apply `surface` at 80% opacity with a `20px` backdrop-blur. This allows the "brick" textures of the site to bleed through the navigation, feeling integrated rather than pasted on.

---

## 3. Typography: The Editorial Voice

Our typography is a conversation between heritage and clarity.

- **Display & Headlines (Noto Serif):** This is our "Trust" layer. Use `display-lg` for hero statements. These should feel authoritative, like a masthead. Letter-spacing should be slightly tightened (-0.02em) to feel premium.
- **Body & Labels (Manrope):** This is our "Clarity" layer. Manrope provides a clean, modern counter-balance. 
- **The Contrast Strategy:** Pair `display-sm` (Serif) with a small, all-caps `label-md` (Sans-serif) using increased letter-spacing (0.1em) for category headers. This creates a high-fashion editorial hierarchy.

---

## 4. Elevation & Depth

We avoid traditional "Drop Shadows" which feel digital and dated. Instead, we use **Tonal Layering.**

- **The Layering Principle:** Place a `surface_container_lowest` card on a `surface_container_high` background. The difference in luminance creates a natural "lift" that mimics physical paper.
- **Ambient Shadows:** When a floating element (like a modal) is required, shadows must use the `on_surface` color at 5% opacity with a `40px` blur and `10px` Y-offset. It should feel like soft morning light hitting a wall.
- **The "Ghost Border" Fallback:** If a border is required for accessibility (e.g., input fields), use the `outline_variant` token at **20% opacity**. It should be a suggestion of a container, not a cage.

---

## 5. Components

### Buttons
- **Primary:** `primary` to `primary_container` gradient. Roundedness: `md` (0.375rem). Text should be `label-md` in `on_primary`.
- **Secondary:** No background. Use a "Ghost Border" (10% `on_surface`) and `primary` text.
- **Interaction:** On hover, the button should not grow; instead, shift the background to `primary_fixed_dim` for a "pressed" tactile feel.

### Cards & Lists
- **Rule:** Absolute prohibition of divider lines. 
- **Styling:** Use `surface_container_lowest` for the card body. Distinguish items through `title-md` and `body-sm` typography. 
- **Spacing:** Use generous vertical padding (32px+) to allow the eye to rest between list items.

### Input Fields
- **Background:** `surface_container_low`.
- **Border:** None, except for a 2px `primary` bottom-border on **Focus** only.
- **Labels:** Always use `label-sm` floating above the field in `secondary`.

### Signature Component: The "Heritage Card"
Specifically for showcasing stylists or signature services. A card using `surface_container_lowest`, an image with a `sm` (0.125rem) corner radius, and a subtle **Brick Texture Overlay** (a 3% opacity SVG pattern) applied only to the background of the card to reinforce the salon's physical identity.

---

## 6. Do’s and Don'ts

### Do:
- **Use "White Space" as a Tool:** If a section feels crowded, don't add a border; add 24px of padding.
- **Embrace Asymmetry:** Place a headline on the left and a supporting "Curated Quote" on the mid-right.
- **Check Contrast:** Ensure `on_surface_variant` text on `surface_container` meets AA standards for salon guests of all ages.

### Don't:
- **Don't use 100% Black:** Always use `tertiary` or `on_surface` for text to keep the "Warmth."
- **Don't use Rounded-Full:** Avoid pill-shaped buttons; they feel too "Tech." Stick to `md` or `lg` roundedness for a bespoke, architectural feel.
- **Don't use Standard Dividers:** Never use `<hr>` tags with high contrast. If a line is vital, use `outline_variant` at 10% opacity and stop it 10% short of the container edges.