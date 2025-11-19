# Design Guidelines: Food Ordering Mobile App

## Overview
A single-restaurant food ordering app with a modern, simple UI similar to Zomato/Swiggy. The app uses mock data with no backend or authentication required.

## Navigation Architecture

### Root Navigation: Bottom Tab Navigator
- **Home Tab**: Browse menu categories and items
- **Orders Tab**: View order history and details
- **Profile Tab**: User info and app settings

### Screen Flow
1. **Splash Screen** → Auto-navigate to Home after 2-3 seconds
2. **Home Screen** → Menu/Category Screen → Item Detail Screen → Cart Screen → Order Confirmation Screen
3. **Orders Screen** → Order Details Screen
4. **Profile Screen** (standalone)

Cart is accessible from all screens via a cart icon badge showing item count.

---

## Screen Specifications

### 1. Splash Screen
- **Purpose**: App branding and initial load
- **Layout**: 
  - Centered app logo/name
  - Full screen, no navigation elements
- **Behavior**: Auto-navigate to Home after 2-3 seconds

### 2. Home Screen
- **Purpose**: Browse restaurant menu and featured items
- **Layout**:
  - Header: Restaurant name, location, basic info
  - Search bar (UI only, optional filtering)
  - Horizontal scrollable category chips (Popular, Pizza, Burgers, Drinks, Desserts)
  - Vertical scrollable list of menu item cards
  - Cart icon badge in navigation header (right)
- **Components**:
  - Category chips (horizontal scroll)
  - Menu item cards with: image, name, short description, price, "Add" button
- **Interactions**: 
  - Tap category chip to filter items or navigate to Menu Screen
  - Tap item card to open Item Detail Screen
  - Tap "Add" button to add item to cart (show brief feedback)

### 3. Menu/Category Screen
- **Purpose**: Display items filtered by selected category
- **Layout**:
  - Header: Category name, back button, cart icon badge
  - Vertical scrollable list of menu item cards
- **Components**: Same menu card style as Home
- **Interactions**: Same as Home Screen

### 4. Item Detail Screen
- **Purpose**: View full item details and add to cart
- **Layout**:
  - Header: Back button, cart icon badge
  - Large item image (top)
  - Item name, description, price
  - Quantity selector (+ / - buttons with number display)
  - "Add to Cart" button (fixed at bottom or below content)
- **Interactions**:
  - Adjust quantity with +/- buttons
  - "Add to Cart" button adds item and provides feedback

### 5. Cart Screen
- **Purpose**: Review and manage cart items before placing order
- **Layout**:
  - Header: "Cart" title, back button
  - Scrollable list of cart items showing: image, name, quantity controls, per-item price, line total
  - Empty state: "Your cart is empty" message
  - Cart summary section: Subtotal, taxes/fees (if any), Total
  - "Place Order" button (fixed at bottom)
- **Components**:
  - Cart item cards with quantity controls and remove option
  - Price breakdown summary
- **Interactions**:
  - Increase/decrease quantity for each item
  - Remove item from cart
  - "Place Order" navigates to Order Confirmation

### 6. Order Confirmation Screen
- **Purpose**: Confirm order placement
- **Layout**:
  - Success icon/animation
  - Message: "Your order has been placed!"
  - Order ID (mock)
  - Estimated delivery time (mock)
  - "View Orders" button
  - "Back to Home" button
- **Interactions**: Navigate to Orders or Home

### 7. Orders/Order History Screen
- **Purpose**: View all previous orders
- **Layout**:
  - Header: "Orders" title
  - Scrollable list of order cards showing: Order ID, date/time, amount, status badge
  - Empty state: "No orders yet" message
- **Components**: Order summary cards
- **Interactions**: Tap order card to open Order Details Screen

### 8. Order Details Screen
- **Purpose**: View details of a specific order
- **Layout**:
  - Header: "Order Details" title, back button
  - Order ID and date/time
  - Status indicator (Pending, Preparing, Out for Delivery, Delivered)
  - List of items in order with quantities and prices
  - Total amount
- **Components**: 
  - Status timeline or status badge
  - Item list cards
  - Price summary

### 9. Profile/More Screen
- **Purpose**: User information and app settings
- **Layout**:
  - Header: "Profile" title
  - Static user info section: Name, phone, address (dummy data)
  - Menu list items: "Help & Support", "About App"
- **Components**: Simple list items with right chevron icons

---

## Visual Design System

### Color Palette
- **Primary Accent**: Red or Orange (#FF5722 or similar)
- **Background**: Clean white (#FFFFFF)
- **Text Primary**: Dark gray or black (#212121)
- **Text Secondary**: Medium gray (#757575)
- **Success**: Green for delivered status (#4CAF50)
- **Warning**: Yellow/orange for preparing status (#FF9800)

### Typography
- **Large headings**: 24-28px, bold
- **Screen titles**: 20-22px, semi-bold
- **Body text**: 16px, regular
- **Captions**: 14px, regular
- **Prices**: 16-18px, bold, accent color

Use large, readable fonts with good line spacing (1.4-1.6).

### Component Styling

**Menu Item Cards**:
- Rounded corners (8-12px border radius)
- Soft shadow (subtle elevation)
- Image on left or top (square or slightly rounded)
- Text section: name (bold), description (light gray), price (accent color, bold)
- "Add" button: Small rounded button with accent color, white text

**Buttons**:
- Primary: Accent color background, white text, rounded (8px)
- Secondary: White background, accent color border and text, rounded
- Pressed state: Slightly darker shade, scale down slightly (0.98)

**Category Chips**:
- Rounded pill shape (20-24px border radius)
- Inactive: Light gray background, dark text
- Active: Accent color background, white text
- Horizontal scrollable row with spacing

**Cards**:
- White background
- Rounded corners (8-12px)
- Subtle shadow (elevation 2-4)
- Padding: 12-16px

**Status Badges**:
- Small rounded pills with colored backgrounds
- Pending: Gray
- Preparing: Orange
- Out for Delivery: Blue
- Delivered: Green

### Spacing & Layout
- Screen padding: 16-20px
- Card margins: 12-16px between items
- Section spacing: 20-24px
- Component internal padding: 12-16px

### Icons
- Use standard icon library (e.g., Feather, MaterialIcons)
- Home: House icon
- Orders: List or receipt icon
- Profile: User icon
- Cart: Shopping cart with badge for item count
- Search: Magnifying glass

### Animations & Interactions
- Fade-in for lists when loading
- Subtle pressed states on buttons (scale 0.98, opacity 0.8)
- Smooth transitions between screens
- Loading indicators when fetching data
- Brief toast/feedback when adding to cart

### Empty States
- "Your cart is empty" with simple illustration or icon
- "No orders yet" with call-to-action to browse menu
- Center-aligned, friendly messaging

### Loading States
- Show spinner or skeleton screens while "fetching" data
- Use ActivityIndicator during API calls

---

## State Management
- Use React Context or simple state lifting
- Cart items persist during session while navigating
- Orders stored in-memory (local state)

---

## Mock Data & API Layer
- All API calls abstracted in `services/api.js`
- Simulate network delay with setTimeout (500-1000ms)
- Mock functions: `getMenuCategories()`, `getMenuItems()`, `placeOrder()`, `getOrders()`, etc.
- Comment clearly where real API integration will replace mock data

---

## Accessibility & UX
- Large touch targets (minimum 44x44px)
- Clear error messages when operations fail
- Confirmation dialogs for destructive actions (remove from cart)
- Loading feedback for all async operations
- Smooth keyboard handling for search input