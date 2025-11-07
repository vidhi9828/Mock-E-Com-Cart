# Design Guidelines: Vibe Commerce Shopping Cart

## Design Approach
**Reference-Based:** Drawing inspiration from modern e-commerce leaders (Shopify, Etsy, Vercel's commerce templates) to create a conversion-focused shopping experience that balances visual appeal with functional clarity.

## Typography System
- **Primary Font:** Inter or Manrope via Google Fonts for clean, modern readability
- **Hierarchy:**
  - Product names: text-lg font-semibold
  - Prices: text-2xl font-bold 
  - Body text: text-base
  - Labels/meta: text-sm font-medium
  - Cart totals: text-3xl font-bold
  - Section headings: text-4xl font-bold

## Layout & Spacing
**Spacing Primitives:** Use Tailwind units of 2, 4, 6, 8, 12, and 16 for consistency (p-4, gap-6, mb-8, etc.)

**Container Strategy:**
- Max-width: max-w-7xl for main content areas
- Product grid: Responsive grid (grid-cols-1 md:grid-cols-3 lg:grid-cols-4)
- Generous padding: px-4 md:px-8 lg:px-12 for breathing room

## Component Library

### Product Grid
- Card-based layout with subtle elevation (shadow-md hover:shadow-xl transition)
- Product image: aspect-square object-cover with rounded corners (rounded-lg)
- Stacked content: Image → Name → Price → Add to Cart button
- Gap between cards: gap-6
- Hover state: Slight scale transform (hover:scale-105) for interactivity

### Cart Interface
- Sidebar drawer (slide-in from right) OR dedicated cart page
- Line items: Horizontal layout with thumbnail (w-20 h-20), details, quantity controls, remove button
- Quantity controls: Outlined buttons with +/- and number input between
- Running subtotal after each item
- Sticky footer with total and checkout button
- Empty cart state: Centered message with icon and "Continue Shopping" CTA

### Checkout Form
- Single column form with clear visual grouping
- Input fields: Generous padding (p-3), rounded borders (rounded-md), clear focus states
- Two-column grid for name/email on desktop
- Large, prominent submit button (w-full py-4 text-lg)
- Form validation: Inline error messages below inputs in small text

### Success Modal/Receipt
- Centered overlay with backdrop blur
- Card design: max-w-md with ample padding (p-8)
- Order summary: Line items with quantities and prices
- Total highlighted prominently
- Timestamp and mock order number
- Primary CTA: "Continue Shopping" button

## Navigation
- Header: Sticky top bar with logo left, cart icon with item count badge right
- Cart badge: Small circular indicator showing item count (absolute positioning)
- Mobile: Hamburger menu if adding product categories (optional for MVP)

## Images
**Hero Section:** Full-width banner (h-96) with abstract geometric pattern or lifestyle product photography showing shopping experience. Overlay text: "Vibe Commerce" heading with tagline. CTA button with backdrop blur effect (backdrop-blur-sm bg-white/20).

**Product Images:** Square aspect ratio placeholders using pattern backgrounds or stock product images from Unsplash (fashion, electronics, home goods). Each product card includes one primary image.

**No Images Needed For:** Cart interface, checkout form, modals (icon-based only)

## Icons
Use **Heroicons** via CDN for all interface icons:
- Shopping cart icon in header
- Plus/minus for quantity controls
- Trash icon for remove actions
- Check circle for success states
- X for close modals

## Responsive Behavior
- Mobile-first approach
- Product grid: 1 column mobile → 3 columns tablet → 4 columns desktop
- Cart: Full-screen overlay on mobile, slide-in drawer on desktop
- Checkout form: Single column mobile, thoughtful grouping on desktop
- Touch-friendly tap targets: Minimum 44px height for all interactive elements

## Animations
Use sparingly:
- Product card hover: scale and shadow transition (duration-200)
- Cart drawer: slide-in animation (transform transition)
- Modal: fade-in with scale (duration-300)
- Add to cart: Brief success indicator (optional micro-animation)

## Accessibility
- Semantic HTML throughout (nav, main, section, article)
- ARIA labels for icon-only buttons
- Focus visible states on all interactive elements
- Color-agnostic contrast (design system will handle)
- Keyboard navigation support for cart and modals

This creates a polished, conversion-optimized e-commerce experience that feels modern and trustworthy while maintaining excellent usability across devices.