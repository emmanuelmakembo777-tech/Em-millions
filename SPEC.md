# Shez Cafe & Art Gallery — Ultra Premium Website Specification

## Concept & Vision

This website embodies the essence of walking into a luxury Zambian restaurant at golden hour — warmth, celebration, pride, and culinary excellence. Every pixel evokes emotion: hunger, desire, trust, and the sophistication of Kabulongo's finest dining establishment. The design merges African heritage with contemporary elegance, featuring rich textures, purposeful animations, and seamless interactions that rival Michelin-star establishments worldwide.

## Design Language

### Aesthetic Direction
**Reference:** The warm intimacy of a candlelit supper club meets the pride of Zambian heritage. Think The Row (LA) meets local Lusaka elegance — deep blacks, warm creams, African gold accents, and bold crimson moments.

### Color Palette (CSS Variables)
```css
--primary-dark: #0a0a0a;
--primary-light: #f5f0e8;
--pure-white: #ffffff;
--accent-red: #c0392b;
--accent-red-dark: #962d22;
--accent-gold: #c9a84c;
--accent-gold-light: #e8c96d;
--whatsapp-green: #25d366;
--text-dark: #1a1a1a;
--text-muted: #666666;
--text-light: #a0a0a0;
--card-dark: #141414;
--card-border: #2a2a2a;
```

### Typography
- **Headings:** Playfair Display (700, 900 weight) — serif elegance
- **Script accents:** Satisfy — warm cursive labels
- **Body/UI:** Poppins (300, 400, 500, 600, 700) — modern clarity
- **Scale:** Fluid typography using clamp() for responsive sizing

### Spatial System
- Section padding: 100px vertical (desktop), 60px (mobile)
- Container max-width: 1400px
- Grid gaps: 24px (cards), 40px (sections)
- Border-radius: 8px (buttons), 16px (cards), 24px (large elements)

### Motion Philosophy
- **Entrance animations:** Fade-up with stagger, 400ms ease-out
- **Hover states:** 200ms transitions, lift with shadow
- **Floating elements:** Gentle bob with 3-4s infinite loops
- **Scroll-triggered:** IntersectionObserver at 0.1 threshold
- **Page loader:** 1.5s branded animation sequence

### Visual Assets
- **Icons:** Emoji-based for universal rendering
- **Food images:** Large emoji with gradient backgrounds
- **Decorative:** SVG brush strokes, grain textures, gradient meshes
- **Patterns:** Subtle noise overlay on dark sections

## Layout & Structure

### Page Flow (Z-Pattern Optimized)
1. Page Loader (full-screen branded)
2. Announcement Bar (sticky top)
3. Navigation (sticky, transforms on scroll)
4. Hero Section (100vh, parallax-ready)
5. Wave Divider: Dark → Cream
6. Features Strip
7. About/Our Story
8. Wave Divider: White → Cream
9. Special Menu (filterable)
10. Wave Divider: Cream → Dark
11. Promo Banner
12. Wave Divider: Dark → White
13. Events Section (with booking modal)
14. Stats Bar
15. Photo Gallery (masonry + lightbox)
16. Testimonials
17. Wave Divider: Cream → Dark
18. Contact & Reservation
19. Footer (4-column)
20. Floating Elements (WhatsApp, Back to Top, Cart)

### Responsive Strategy
- Desktop: 1200px+ (full layouts)
- Tablet: 768px-1199px (2-column grids)
- Mobile: <768px (single column, overlay nav)

## Features & Interactions

### Core Features
1. **Menu Filtering** — JS-powered instant category filtering
2. **Cart System** — Full add/remove/qty/total with WhatsApp checkout
3. **Reservation Form** — Validated with WhatsApp integration
4. **Event Booking Modal** — Pre-filled WhatsApp messages
5. **Image Lightbox** — Full-screen gallery view
6. **Toast Notifications** — Contextual feedback system

### Interaction Details
- **Custom Cursor:** Red dot following mouse with scale on hover
- **Scroll Progress:** Thin red bar at viewport top
- **Back to Top:** Appears after 400px scroll
- **Active Nav:** Highlights current section
- **Form Validation:** Shake + red border on empty required fields
- **Card Hovers:** Lift 4px, shadow intensifies, optional left border

### Edge Cases
- Empty cart: "Your cart is empty" message with CTA
- Form errors: Field-level error messages
- Success states: Green toast with checkmark
- WhatsApp fallback: Direct phone link if wa.me blocked

## Component Inventory

### Buttons
- **Primary (Red):** bg-accent-red, white text, hover: darker + lift
- **Outline:** border only, transparent bg, hover: fill
- **Ghost:** text only, underline on hover
- **WhatsApp Green:** bg-whatsapp-green for order actions

### Cards
- **Menu Item:** Dark bg, emoji image, name, description, badge, price, add button
- **Event Card:** Header emoji area, content, full-width CTA
- **Testimonial:** Quote, stars, author info
- **Promo Card:** Gradient overlay, emoji background

### Form Elements
- **Text/Number inputs:** Dark bg, border-bottom style, focus: gold border
- **Date picker:** Native with custom styling
- **Dropdown:** Custom styled select
- **Textarea:** Resizable, dark style

### Overlays
- **Modal:** Centered, dark bg, blur backdrop
- **Lightbox:** Full-screen, centered content
- **Cart Drawer:** Right-side slide-in
- **Mobile Nav:** Full-screen overlay

## Technical Approach

### Architecture
- Single HTML file
- Inline `<style>` block with CSS variables
- Inline `<script>` at end of body
- No external dependencies except Google Fonts

### JavaScript Features
- Vanilla JS only (no frameworks)
- IntersectionObserver for scroll animations
- Event delegation for dynamic elements
- localStorage consideration for cart persistence
- WhatsApp API URL construction

### Performance Considerations
- CSS animations hardware-accelerated (transform, opacity)
- Lazy-load consideration for below-fold content
- Debounced scroll handlers
- prefers-reduced-motion support

### Accessibility
- Semantic HTML structure
- ARIA labels on interactive elements
- Keyboard navigation support
- Focus states visible
- Motion reduced when preferred
