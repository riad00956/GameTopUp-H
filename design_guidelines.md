# Design Guidelines: Mobile Gaming Top-Up Platform (Bangla UI)

## Design Approach
**Reference-Based**: Drawing from leading gaming top-up platforms (Codashop, Razer Gold) combined with local Bengali e-commerce patterns. Gaming-focused aesthetic with strong trust signals for payment flow.

## Typography
**Bangla Font**: Use Noto Sans Bengali (Google Fonts) for all Bangla text
- Headings: 600-700 weight, 24-32px mobile, 32-48px desktop
- Body: 400 weight, 16-18px (larger for Bangla readability)
- Pricing/CTAs: 700 weight, bold emphasis

**English/Numbers**: Inter or Roboto for player IDs, prices (BDT)
- Keep hierarchy consistent with Bangla text sizes

## Layout System
**Spacing**: Tailwind units of 3, 4, 6, 8, 12 (p-4, gap-6, mb-8, py-12)
**Mobile-first breakpoints**: Design for 375px mobile, enhance at md: (768px), lg: (1024px)
**Max container width**: max-w-6xl for main content, max-w-4xl for forms/checkout

## Core Pages Structure

### Public Site (Customer-Facing)

**Hero Section**:
- Full-width gaming banner showcasing popular games (Free Fire, PUBG, Mobile Legends logos)
- Gradient overlay for text readability
- Primary CTA button with blurred background: "এখনই টপ আপ করুন" (Top Up Now)
- Trust badge strip below hero: "৫ মিনিটে ডেলিভারি • ১০০% নিরাপদ • ২৪/৭ সাপোর্ট"

**Product Grid**:
- Card-based layout: 1 column mobile, 2 columns tablet, 3 columns desktop
- Each card: game icon/logo, game name in Bangla, starting price "৳৫০ থেকে শুরু"
- Hover/tap: subtle lift effect (shadow-lg)

**Order Flow** (Multi-step):
1. **Product Selection**: Large product cards with game imagery
2. **Package Selection**: Radio button list with clear pricing tiers, popular packages highlighted
3. **Player ID Input**: Large input field, placeholder text in Bangla, validation feedback
4. **Review Order**: Summary card with product, package, price breakdown
5. **Payment Instructions**: bKash/Nagad logo cards, payment number with copy button, QR code placeholder, upload screenshot area

**Fixed Elements**:
- Floating WhatsApp button (bottom-right): "সাহায্য চান?" with phone icon (01650194635)
- Bottom navigation bar (mobile): Home, Orders, Help icons with Bangla labels

**Order Tracking Page**:
- Large search input for order ID
- Status timeline visualization (pending → processing → completed)
- Reorder quick action button

### Admin Panel

**Admin Navigation**: 
- Sidebar desktop, hamburger mobile
- Sections: Dashboard, Orders, Products/Prices, Settings, Export

**Dashboard Cards**:
- 2x2 grid on desktop, stacked on mobile
- Metrics: Today's Orders, Pending Orders, Total Revenue, Completion Rate
- Quick action buttons for common tasks

**Orders Table**:
- Responsive table: cards on mobile, full table on desktop
- Status badges: color-coded pills (pending/yellow, processing/blue, completed/green, cancelled/red)
- Action buttons per row: View, Confirm, Cancel
- Filters: dropdown for status, date range picker

**Settings Page**:
- Form sections with clear labels in Bangla/English
- Product price editor: table with inline editing
- Payment numbers: large input fields with save button
- WhatsApp number: separate section with update button

## Component Library

**Buttons**:
- Primary: Large (h-12), rounded-lg, prominent for CTAs
- Secondary: Outlined style for less critical actions
- Icon buttons: Square (w-10 h-10), for copy/actions
- All buttons: Clear active/focus states, loading spinner state

**Cards**:
- Product cards: Rounded corners (rounded-xl), shadow-md, hover shadow-lg
- Order cards: Border-left accent color based on status
- Admin stat cards: Icon + number + label layout

**Forms**:
- Input fields: h-12 minimum for touch targets, rounded-md
- Labels: Above inputs, Bangla text, required indicator (*)
- Validation: Inline error messages in Bangla, red border for errors
- Select dropdowns: Custom styled with chevron icon

**Badges/Pills**:
- Status indicators: Rounded-full, px-3 py-1, small text
- Trust badges: Icon + text horizontal layout

**Navigation**:
- Top bar: Logo left, user menu right, sticky on scroll
- Mobile bottom nav: 4-5 icons with labels, active state highlight

## Mobile Optimization

**Touch Targets**: Minimum 44px (h-11) for all interactive elements
**Spacing**: Extra padding on mobile (p-4 to p-6) for thumb-friendly tapping
**Typography**: Slightly larger base size (16-18px) for readability
**Forms**: Full-width inputs on mobile, auto-zoom prevention (font-size: 16px minimum)
**Images**: Lazy loading, optimized WebP format, gaming screenshots for product cards

## Gaming Aesthetic Elements

**Visual Treatment**:
- Vibrant accent colors for CTAs and highlights (keep energetic, gaming feel)
- Gradient overlays on hero/product images for depth
- Subtle glow effects on primary buttons (box-shadow with accent color)

**Icons**:
- Use Heroicons for UI elements
- Gaming-specific icons: diamonds, coins via custom SVG or icon font
- Payment method logos: bKash/Nagad official logos

**Trust Signals**:
- Security badges near payment section
- Customer count/success metrics on hero
- WhatsApp support prominently displayed (floating button + footer)

## Images

**Hero Image**: Gaming-themed composite showing popular games (Free Fire, PUBG, Mobile Legends characters), vibrant and energetic, 1920x600px min, WebP format

**Product Cards**: Individual game logo/icon images, 400x400px, transparent PNG

**Payment Method Icons**: bKash and Nagad official logos, 200x80px

**Admin Dashboard**: Optional small icon graphics for metrics cards

## Key Principles

1. **Mobile-First**: Design all interactions for thumb navigation, then enhance for desktop
2. **Bangla-First**: All primary UI text in Bengali, ensure font rendering quality
3. **Trust & Clarity**: Clear pricing, transparent process, visible support options
4. **Speed**: Fast-loading cards, minimal animations, instant feedback on interactions
5. **Conversion-Focused**: Clear CTAs at every step, reduce friction in order flow