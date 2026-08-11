# WatchHub - Complete Project Report

**Project:** WatchHub - Premium Watch Shopping Mobile Application
**Version:** 1.0.0
**Platform:** Android / iOS / Web / Desktop (Flutter)

---

## 1. Introduction

WatchHub is a fully-featured premium watch shopping mobile application built with **Flutter**. It provides a complete e-commerce experience including product browsing, searching and filtering, shopping cart, wishlist, secure authentication, order placement, order tracking, customer reviews, and a full-featured admin panel for managing products, users, orders, and reviews.

The application is backed by a **Node.js / Express.js REST API** and can operate in two data modes:

1. **Firebase mode** - Uses Firebase Firestore, Firebase Auth, and Firebase Storage (cloud)
2. **Mock mode** - Uses an in-memory data store on the Express server (fallback)

This dual-mode design allows the application to run and be demonstrated even when Firebase services are unavailable.

---

## 2. Objectives

- Build a complete, production-style e-commerce mobile application for watches.
- Provide a smooth, premium user experience with modern UI (Material 3, dark/light themes, animations).
- Implement a scalable backend with REST APIs and JWT-based authentication.
- Provide role-based access control (customer vs. admin).
- Support offline/fallback operation through mock data so the demo never breaks.
- Include an admin panel (both in-app Flutter screens and a web HTML panel) for store management.
- Add value-added features: push notifications, biometric login, multilingual support (English/Urdu), order tracking, and live chat support links.

---

## 3. Key Features

### 3.1 Customer Features
- **Onboarding** - Three swipeable onboarding screens on first launch (with Skip option).
- **Authentication** - Sign up, login, forgot password, auto-login session restore, biometric (fingerprint) login.
- **Home Screen** - Popular watches, new arrivals, all watches, category chips, and "See All" shortcuts.
- **Search** - Full-text search by name/brand, sorting (price, rating, popularity), advanced filters (brand, type, price range).
- **Product Details** - Image gallery with zoom (photo_view), specifications, stock status, ratings, and customer reviews.
- **Reviews** - Write reviews with 1-5 star rating; sort reviews by most recent, highest rated, lowest rated, or most helpful.
- **Shopping Cart** - Add/remove items, quantity adjustment, live total, persistence across sessions.
- **Wishlist** - Save favorite watches, persisted across sessions.
- **Checkout & Payment** - Shipping address entry and a simulated payment screen.
- **Orders** - Order history with status (Pending, Confirmed, Shipped, Delivered, Cancelled) and tracking numbers.
- **Address Management** - Save and manage multiple shipping addresses.
- **Profile** - Edit profile picture via camera/gallery, view personal info.
- **Support** - Live chat link, email, phone, FAQ section, and a feedback/issue reporting form.
- **Push Notifications** - Firebase Cloud Messaging integration.
- **Multilingual** - English and Urdu language support with in-app switching.

### 3.2 Admin Features
- **Dashboard** - Stats cards (products, orders, users, reviews) with quick navigation.
- **Product Management** - Add, edit, and delete watches.
- **User Management** - View users, edit roles, grant admin access, delete users.
- **Order Management** - Update order status and add tracking numbers.
- **Review Management** - Moderate and delete reviews.

### 3.3 Web Admin Panel
A Bootstrap 5 + Vanilla JS admin panel is served by the Express server at `http://localhost:3000/admin` and mirrors the in-app admin features.

---

## 4. Technology Stack

| Layer | Technology |
|---|---|
| Mobile Frontend | Flutter 3.x (Dart SDK 3.12+) |
| State Management | Provider (ChangeNotifier) |
| Backend | Node.js 18+, Express.js |
| Authentication | JWT (jsonwebtoken), Firebase Auth |
| Database | Firebase Firestore (primary) / In-memory mock data (fallback) |
| Cloud Storage | Firebase Storage |
| Push Notifications | Firebase Cloud Messaging |
| Local Storage | SharedPreferences |
| Admin Panel (Web) | Bootstrap 5, Vanilla JavaScript |
| Image Handling | cached_network_image, photo_view, image_picker |
| Biometrics | local_auth |
| Localization | flutter_localizations, custom l10n (EN/UR) |
| Sharing | share_plus |

### Key Packages (pubspec.yaml)
`provider`, `http`, `shared_preferences`, `cached_network_image`, `intl`, `image_picker`, `photo_view`, `flutter_rating_bar`, `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage`, `google_fonts`, `share_plus`, `local_auth`, `firebase_messaging`, `url_launcher`, `flutter_localizations`

---

## 5. System Architecture

```
┌──────────────────────────┐        ┌──────────────────────────┐
│    Flutter Mobile App    │        │     Express Server       │
│  (lib/ - UI, Providers)  │        │  (server/ - REST API)    │
│                          │  HTTPS │                          │
│  FirebaseService ────────┼───────▶│  /api/auth               │
│  ApiService (singleton)  │  JSON  │  /api/watches            │
│  AuthService             │        │  /api/orders             │
│  NotificationService     │        │  /api/users              │
│                          │        │  /api/reviews            │
└──────────┬───────────────┘        │  /api/categories         │
           │                        └──────────┬───────────────┘
           │ Firebase SDK                       │ serves
           ▼                                    ▼
┌──────────────────────────┐        ┌──────────────────────────┐
│  Firebase (Firestore,    │        │  Web Admin Panel         │
│  Auth, Storage, FCM)     │        │  (admin/index.html)      │
└──────────────────────────┘        └──────────────────────────┘
```

### 5.1 Dual Data Source Pattern
- `FirebaseService.initialize()` attempts Firebase initialization with a health check.
- If Firebase is available, `ApiService` reads/writes to **Firestore**.
- Otherwise, it automatically falls back to the **Express in-memory API** (mock data).
- This is controlled by `FirebaseService.isFirestoreAvailable` in `lib/services/firebase_service.dart`.

### 5.2 State Management (Provider pattern)
| Provider | Responsibility |
|---|---|
| `ThemeProvider` | Dark / light theme switching |
| `LanguageProvider` | English / Urdu localization |
| `AuthProvider` | Login state, auto-login, admin flag |
| `WatchProvider` | Watch listings, filters, search, categories |
| `CartProvider` | Cart items with SharedPreferences persistence |
| `WishlistProvider` | Wishlist with persistence |
| `ReviewProvider` | Reviews across all watches |
| `NotificationService` | Push notification handling |

### 5.3 Authentication Flow
1. User submits credentials on Login / Signup screen.
2. `AuthService` attempts Firebase authentication (with a timeout).
3. On Firebase failure, falls back to SharedPreferences-based mock authentication.
4. Email `admin@watchhub.com` is automatically granted the admin role.
5. JWT tokens are issued by the Express server for API calls.
6. Route guard (`AppRoutes.generateRoute`) redirects unauthenticated users to Login; admin-only routes reject non-admin users.

---

## 6. Project Structure

```
watchhub/
├── lib/                        # Flutter app source
│   ├── main.dart               # Entry point, provider setup
│   ├── app.dart                # MaterialApp, routing, themes
│   ├── firebase_options.dart   # Firebase platform config
│   ├── config/                 # routes.dart, theme.dart, constants.dart
│   ├── l10n/                   # English/Urdu localization
│   ├── models/                 # Watch, User, Order, Review, CartItem, Category, FeedbackItem
│   ├── providers/              # State management (ChangeNotifier)
│   ├── screens/                # UI screens
│   │   ├── auth/               # Login, Signup, Forgot Password, Onboarding
│   │   ├── home/               # Home with tabs
│   │   ├── search/             # Search & filter
│   │   ├── product/            # Product detail + reviews
│   │   ├── cart/               # Cart + payment
│   │   ├── profile/            # Profile, order history, addresses
│   │   ├── wishlist/           # Wishlist
│   │   ├── support/            # Support, FAQ
│   │   └── admin/              # Dashboard, manage products/users/orders/reviews
│   ├── services/               # api_service, auth_service, firebase_service,
│   │                           # notification_service, payment_service, tracking_service, image_service
│   ├── utils/                  # validators, helpers, constants, logger
│   └── widgets/                # Reusable widgets (WatchCard, ShimmerLoading, etc.)
├── server/                     # Express.js backend
│   ├── middleware/auth.js      # JWT + admin middleware
│   ├── routes/                 # auth, watches, categories, reviews, orders, users
│   ├── data/                   # Seed data (in-memory)
│   └── server.js               # Entry point
├── admin/                      # Bootstrap HTML admin panel
├── admin-panel/                # (Unused) Next.js starter template
├── assets/images/              # Local image assets
└── test/                       # Flutter unit & widget tests
```

---

## 7. API Reference (Express Server)

Base URL: `http://localhost:3000` - All API routes are prefixed with `/api`.

### Health
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/health` | Server health check | No |

### Authentication
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| POST | `/api/auth/login` | Login, returns JWT token | No |
| POST | `/api/auth/signup` | Create a new account | No |
| POST | `/api/auth/reset-password` | Request password reset | No |

### Watches
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/watches` | List watches (filter, sort, search) | No |
| GET | `/api/watches/popular` | Popular watches | No |
| GET | `/api/watches/new-arrivals` | New arrivals | No |
| GET | `/api/watches/:id` | Single watch details | No |
| POST | `/api/watches` | Create a watch | Admin |
| PUT | `/api/watches/:id` | Update a watch | Admin |
| DELETE | `/api/watches/:id` | Delete a watch | Admin |

### Categories
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/categories` | List categories | No |

### Reviews
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/reviews` | List reviews (filter by watchId) | JWT |
| POST | `/api/reviews` | Create a review | JWT |
| DELETE | `/api/reviews/:id` | Delete a review | Admin |

### Orders
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/orders` | List orders (filter by userId) | JWT |
| POST | `/api/orders` | Create an order | JWT |
| PUT | `/api/orders/:id/status` | Update order status | Admin |
| PUT | `/api/orders/:id/tracking` | Update tracking number | Admin |

### Users
| Method | Endpoint | Description | Auth |
|---|---|---|---|
| GET | `/api/users` | List users | Admin |
| POST | `/api/users` | Create a user | Admin |
| PUT | `/api/users/:id` | Update a user | Admin |
| DELETE | `/api/users/:id` | Delete a user | Admin |

### Security Middleware
- **`authMiddleware`** - Verifies the `Bearer` JWT token and sets `req.user`.
- **`adminMiddleware`** - Ensures `req.user.isAdmin === true`.
- Admin write operations chain both middlewares: `router.post('/', authMiddleware, adminMiddleware, handler)`.

---

## 8. Data Models (lib/models/)

| Model | Description |
|---|---|
| `Watch` | Product with name, brand, type, price, stock, images, specifications |
| `User` | Account info, admin flag, saved shipping addresses |
| `Order` | Items, status enum, tracking number, shipping details |
| `Review` | Star rating, comment, helpful-vote count |
| `CartItem` | Watch reference, quantity, computed line total |
| `Category` | Watch category name and image |
| `FeedbackItem` | Issue reports submitted from the support screen |

All models implement `fromMap()` / `toMap()` serialization for Firebase and API compatibility.

---

## 9. Screens Overview

| Screen | Route | Description |
|---|---|---|
| Onboarding | `/onboarding` | 3-swipe intro with Skip |
| Login | `/login` | Email/password + biometric option |
| Sign Up | `/signup` | Create account |
| Forgot Password | `/forgot-password` | Reset flow |
| Home | `/home` | Tabs: Home, Search, Cart, Profile |
| Product Detail | `/product-detail` | Gallery, specs, reviews, add-to-cart |
| Search | `/search` | Search, sort, filter |
| Cart | `/cart` | Items, quantities, checkout |
| Payment | - | Simulated payment screen |
| Profile | `/profile` | User info, menu |
| Order History | `/order-history` | Orders + track-only mode |
| Manage Addresses | `/addresses` | Saved addresses CRUD |
| Wishlist | `/wishlist` | Saved watches |
| Support | `/support` | Chat/email/phone/FAQ/feedback |
| FAQ | `/faq` | Frequently asked questions |
| Admin Dashboard | `/admin` | Stats & management links |
| Admin Products | `/admin/products` | CRUD watches |
| Admin Users | `/admin/users` | CRUD users, roles |
| Admin Orders | `/admin/orders` | Status + tracking |
| Admin Reviews | `/admin/reviews` | Moderation |

**Protected routes** require login; **admin routes** additionally require `isAdmin == true` (see `lib/config/routes.dart`).

---

## 10. Setup & Installation

### Prerequisites
- Flutter SDK 3.12+ (Dart SDK 3.12+)
- Node.js 18+
- (Optional) A Firebase project for cloud features

### Run the Flutter App
```bash
flutter pub get
flutter run                 # Run on device/emulator
flutter build apk           # Android release
flutter build ios           # iOS release
flutter build web           # Web build
```

### Run the Express Server + Web Admin Panel
```bash
cd server
npm install
node server.js
# API:      http://localhost:3000
# Admin:    http://localhost:3000/admin
```

### Default Admin Credentials
- Email: `admin@watchhub.com`
- Password: `admin123`

### Run Tests
```bash
flutter test
```

---

## 11. Testing

| Test File | Covers |
|---|---|
| `test/models_test.dart` | Model serialization round-trips (fromMap/toMap) |
| `test/widget_test.dart` | Basic widget rendering |

---

## 12. Key Implementation Details

- **Shimmer Loading** - Custom `ShaderMask` + `AnimationController` shimmer widget (`lib/widgets/shimmer_loading.dart`) shown while data loads on Home and Search screens.
- **Custom Page Transitions** - Slide + fade + scale transition (350ms) via `PageRouteBuilder` in `lib/config/routes.dart`.
- **Image Zoom** - `photo_view` for full-screen zoomable product images.
- **Rating Bars** - `flutter_rating_bar` for review input and display.
- **Order Statuses** - Pending → Confirmed → Shipped → Delivered (or Cancelled).
- **Persistent Cart/Wishlist** - Saved in SharedPreferences and restored at app startup (`main.dart`).
- **Admin Stats** - Dashboard aggregates products, orders, users, reviews, pending orders, and admin count.

---

## 13. Future Scope

- Real payment gateway integration (Stripe / Razorpay / PayPal).
- Live chat backend instead of contact links.
- Product recommendations based on purchase history.
- Push notification scheduling for order status updates.
- Multi-currency pricing and international shipping.
- Mobile data persistence (SQLite/Hive) for full offline support.
- Warehouse inventory and supplier management.
- Analytics dashboard with charts for admin.

---

## 14. Conclusion

WatchHub demonstrates a complete, production-oriented e-commerce solution built with modern technology. The combination of a polished Flutter frontend, a robust Express.js API, Firebase cloud services, and a web admin panel delivers a full-stack shopping experience. The dual data-source pattern ensures reliability and demo-ability, while features such as biometric login, push notifications, multilingual support, and order tracking elevate it beyond a basic CRUD application into a realistic commercial-grade product.
