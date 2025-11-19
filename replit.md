# FoodieExpress - Food Ordering Mobile App

## Overview

FoodieExpress is a single-restaurant food ordering mobile application built with React Native and Expo. The app provides a modern, intuitive interface for browsing menu items, managing a shopping cart, and placing orders. Currently implemented with mock data, the architecture is designed to seamlessly integrate with a real backend API in the future.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React Native with Expo (managed workflow)
- Uses Expo SDK 54 with the new architecture enabled
- JavaScript-based codebase (no TypeScript for business logic, though type definitions are available)
- React 19.1.0 with React Compiler enabled for optimized performance

**Navigation Structure**: Three-tier navigation hierarchy
- **Root Level**: Bottom Tab Navigator with three main tabs (Home, Orders, Profile)
- **Stack Navigators**: Each tab contains its own stack navigator for nested screens
- **Screen Flow**: Splash → Home → Menu/Category → Item Detail → Cart → Order Confirmation
- Cart accessible globally via header icon with badge showing item count

**State Management**: Context API-based centralized state
- `AppContext` manages cart items, orders, and all business logic
- Provides functions for cart operations (add, remove, update quantity, clear)
- Handles order placement and tracking
- No external state management library; keeps complexity minimal

**UI/UX Design Patterns**:
- Theme system with light/dark mode support via `useTheme` hook
- Consistent elevation-based background colors (Root → Default → Secondary → Tertiary)
- Reusable component library (Button, Card, ThemedText, ThemedView, etc.)
- Animated interactions using Reanimated for smooth press states and transitions
- Platform-specific blur effects on iOS (BlurView for tab bar and headers)
- Safe area handling throughout all screens

**Component Architecture**:
- Atomic design approach with reusable components (`Button`, `Card`, `CategoryChip`, `MenuItemCard`, etc.)
- Screen-specific scroll views (`ScreenScrollView`, `ScreenFlatList`) with built-in safe area and keyboard handling
- Custom error boundary for production-grade error handling
- Themed components that automatically adapt to light/dark mode

### Data Layer

**Mock API Service** (`services/api.ts`):
- Centralized mock data for categories and menu items
- Exports TypeScript interfaces (`Category`, `MenuItem`) for type safety
- Functions return Promises to simulate async API calls
- Designed for easy replacement with real API endpoints

**Data Models**:
- `MenuItem`: id, name, description, price, image URL, categoryId
- `Category`: id, name, icon (Feather icon name)
- `CartItem`: extends MenuItem with quantity field
- `Order`: id, items array, total, status enum, createdAt, estimatedTime

**Cart & Order Logic**:
- Cart persists in memory during app session (cleared on restart)
- Order placement creates snapshot of current cart state
- Order status simulated with dummy values (Pending, Preparing, Out for Delivery, Delivered)
- No authentication or user management

### Styling & Theming

**Design System** (`constants/theme.ts`):
- Centralized color palette for light and dark modes
- Consistent spacing scale (xs: 4, sm: 8, md: 12, lg: 16, xl: 20, xxl: 24)
- Border radius constants for consistent rounded corners
- Typography scale (h1-h4, body, small, link)
- Primary accent color: #FF5722 (Material Orange)

**Responsive Design**:
- Mobile-first approach optimized for portrait orientation
- Safe area insets respected throughout
- Tab bar height adjustments for bottom navigation
- Keyboard-aware scroll views to prevent input obstruction

### Navigation Architecture

**Bottom Tab Navigator** (Root):
- Home Tab → HomeStackNavigator
- Orders Tab → OrdersStackNavigator  
- Profile Tab → ProfileStackNavigator

**Screen Options**:
- Transparent headers with blur effects on iOS
- Centered header titles
- Custom HeaderTitle component with app logo
- Gesture-based navigation enabled
- Platform-specific styling (iOS blur vs Android solid backgrounds)

### Error Handling

**Error Boundary Implementation**:
- Class component-based error boundary wraps entire app
- Custom ErrorFallback component with detailed error display in development
- Production mode shows user-friendly error message
- App restart capability via Expo's `reloadAppAsync`
- Error details expandable in modal for debugging

## External Dependencies

### Core Navigation
- `@react-navigation/native` (v7.1.8): Main navigation framework
- `@react-navigation/native-stack` (v7.3.16): Stack navigation for hierarchical screens
- `@react-navigation/bottom-tabs` (v7.4.0): Bottom tab bar for main navigation
- `@react-navigation/elements` (v2.6.3): Shared navigation UI elements

### UI & Interactions
- `react-native-reanimated` (v4.1.1): High-performance animations for interactions
- `react-native-gesture-handler` (v2.28.0): Native gesture recognition
- `react-native-screens` (v4.16.0): Native screen optimization
- `expo-blur` (v15.0.7): iOS blur effects for headers and tab bars
- `@expo/vector-icons` (v15.0.2): Icon library (Feather icons used throughout)
- `expo-haptics` (v15.0.7): Tactile feedback for interactions

### Platform Features
- `react-native-safe-area-context` (v5.6.0): Safe area handling for notches/edges
- `react-native-keyboard-controller` (v1.18.5): Advanced keyboard behavior management
- `expo-status-bar` (v3.0.8): Status bar styling
- `expo-system-ui` (v6.0.8): System UI customization

### Development Tools
- `babel-plugin-module-resolver`: Path aliasing (`@/` points to project root)
- `eslint` + `prettier`: Code quality and formatting
- `expo-web-browser`: Browser functionality (prepared for future features)

### Image & Media
- `expo-image` (v3.0.10): Optimized image component (not yet fully utilized in current implementation)

### Future Integration Points
- API service layer ready for backend integration
- No authentication dependencies yet (can add `expo-auth-session` or similar)
- No database dependencies (ready for Drizzle ORM + database of choice)
- Payment gateway integration points available in order confirmation flow
- Push notifications can be added via `expo-notifications`