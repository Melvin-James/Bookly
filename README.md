# Bookly

**Bookly** is a full-stack online bookstore and e-commerce management platform built with **Node.js**, **Express**, **MongoDB (Mongoose)**, and **EJS**. It provides a server-rendered customer storefront for discovering books, managing carts and wishlists, applying coupons, paying via Cash on Delivery or Razorpay, and tracking orders alongside a dedicated administrative console for catalog, inventory, offer, coupon, order, and sales analytics management.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Engineering Highlights](#key-engineering-highlights)
- [Feature Overview](#feature-overview)
  - [Customer Experience](#customer-experience)
  - [Administration](#administration)
- [Screenshots and Application Preview](#screenshots-and-application-preview)
- [Technology Stack](#technology-stack)
- [Application Architecture](#application-architecture)
- [Core Application Workflows](#core-application-workflows)
  - [Authentication and Onboarding](#authentication-and-onboarding)
  - [Shopping, Checkout, and Razorpay Payment](#shopping-checkout-and-razorpay-payment)
  - [Order Lifecycle, Returns, and Wallet Refunds](#order-lifecycle-returns-and-wallet-refunds)
- [Database Design](#database-design)
- [Project Structure](#project-structure)
- [External Services and Integrations](#external-services-and-integrations)
- [Installation and Local Development](#installation-and-local-development)
  - [Prerequisites](#prerequisites)
  - [Setup Steps](#setup-steps)
  - [Environment Variables](#environment-variables)
  - [Running the Application](#running-the-application)
  - [Troubleshooting](#troubleshooting)
- [Route and Endpoint Reference](#route-and-endpoint-reference)
  - [Customer and Storefront Routes](#customer-and-storefront-routes)
  - [Administrator Routes](#administrator-routes)
- [Security and Engineering Practices](#security-and-engineering-practices)
- [Testing and Code Quality](#testing-and-code-quality)
- [Known Limitations and Future Roadmap](#known-limitations-and-future-roadmap)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

Bookly addresses the end-to-end operational requirements of an online specialty bookstore:

- **For customers:** Authenticated catalog search, multi-criteria filtering, dynamic offer pricing, wishlist and cart synchronization, coupon evaluation, flexible address management, online/COD checkout, downloadable PDF invoices, and self-service cancellation or return requests backed by an in-app wallet ledger.
- **For administrators:** Real-time revenue and unit sales analytics (powered by Chart.js endpoints), customer account moderation, product and category management with cropped image uploads to Cloudinary, stock and availability controls, promotional offer and coupon administration, order fulfillment/return review, and exportable PDF/Excel sales reports.

---

## Key Engineering Highlights

- **Layered Monolithic MVC Architecture:** Clean separation between route declarations (`routes/`), auth/upload/blocking middleware (`middlewares/`), business logic controllers (`controllers/user`, `controllers/admin`), Mongoose schemas (`models/`), shared configuration/message catalogs (`config/`), and EJS views (`views/`).
- **Multi-Strategy Session Authentication:** Supports email/password authentication (`bcrypt` hashing + session-backed 6-digit email OTP verification during signup and profile email changes), session-scoped password reset links, and **Google OAuth 2.0** via `passport-google-oauth20`.
- **Dynamic Best-Offer Pricing Engine:** Evaluates both product-level (`productOffer`) and category-level (`categoryOffer`) percentage discounts (`Math.max(productOffer, categoryOffer)`) to derive `appliedOffer` and `discountedPrice` alongside stackable coupon validation (`Flat` or `Percentage` with `minCartAmount`, `maxDiscount`, `usageLimit`, and expiry enforcement).
- **Atomic Inventory Guards at Checkout:** Decrements stock with conditional MongoDB updates (`quantity: { $gte: item.quantity }`) during order placement to prevent overselling on concurrent checkout submissions, redirecting to an order failure view if stock becomes insufficient.
- **Proportional Coupon-Adjusted Refund Ledger:** When online orders or individual order items are cancelled or approved for return, refunds are calculated proportionally after accounting for any applied coupon share (`itemTotal - couponShare`), credited directly to `User.wallet`, recorded in `User.walletTransactions`, and inventory quantities are restored.
- **Server-Side Document & Report Generation:** Generates structured customer order invoices using **PDFKit** (`GET /user/profile/orders/:id/invoice`) and administrative sales reports in both **PDF** (`pdfkit`) and **Excel `.xlsx`** (`exceljs`) formats filtered by daily, weekly, monthly, or custom date ranges.
- **Cloud-Backed Media Workflow:** Integrates client-side image cropping (**Cropper.js**) with **Multer** and `multer-storage-cloudinary` to upload profile photos (`bookly/profileImages`) and 3-image product galleries (`bookly/product-images`) directly to Cloudinary.

---

## Feature Overview

### Customer Experience

| Capability | Implemented Behavior |
|---|---|
| **Registration & OTP Verification** | Two-step signup validates fields (`name`, `email`, 10-digit `phone`, 8+ char `password`), checks duplicate email/phone, hashes passwords with `bcrypt`, stores temporary registration state in `req.session.tempUser`, and sends a 6-digit OTP via Nodemailer. Supports OTP resend. |
| **Referral Program** | Generates a unique referral code (`generateReferralCode`) on verified signup. Entering a valid referrer code during signup credits ₹50 to the new customer's wallet and ₹100 to the referrer's wallet upon OTP verification. |
| **Login, Logout & Password Recovery** | Standard email/password login (explicitly excluding `isAdmin` and blocked accounts), Google OAuth 2.0 login/auto-registration, session destruction on logout, and token-based password reset emails via `/user/forgot-password` and `/user/reset-password`. |
| **Storefront & Product Discovery** | Public landing page (`/user/home`) showcases the 4 newest unblocked books with computed offer pricing. Authenticated `/user/shop` supports regex search across `name`, `description`, and `publisher`; multi-select category and price-range filters (`under300`, `300-400`, `400-500`, `over500`); sorting (`price-low`, `price-high`, `name-asc`, `name-desc`, newest); and 12-item pagination. |
| **Product Detail View** | Displays a 3-image gallery with interactive hover zoom lens, stock availability, offer savings breakdown, book metadata (`publisher`, `category`, `color`), and up to 4 related available books from the same category (`/user/product-details/:id`). |
| **Wishlist & Cart Management** | AJAX wishlist toggle (`POST /user/wishlist/:productId`), one-click move-to-cart, cart add (automatically removing the item from the wishlist if present), stock-capped quantity increment/decrement (`+` / `-`), item removal, and live header badge counts. |
| **Checkout, Coupons & Payments** | Supports address selection (marking selected address `isDefault`), inline add-address flow, eligible coupon discovery (`isActive`, non-expired, `minCartAmount <= cartTotal`), AJAX coupon apply/remove with per-user `couponUsage` limit checks, **Cash on Delivery** (restricted to orders `<= ₹1,000`), and **Razorpay** online payment initiation and failure recording. |
| **Orders, Invoices & Wallet** | Order history search by `orderId`, per-item status tracking (`Placed`, `Shipped`, `Out for Delivery`, `Delivered`, `Cancelled`, `Return Requested`, `Returned`, `Failed`), order/item cancellation, item return requests with reason capture, PDF invoice download, and paginated wallet transaction history (`credit`/`debit`). |
| **Profile & Address Book** | View/edit profile details and Cloudinary profile avatar, OTP verification when changing account email, password updates, and full CRUD management of saved delivery addresses. |

### Administration

| Capability | Implemented Behavior |
|---|---|
| **Admin Authentication** | Dedicated `/admin/login` and `/admin/logout` workflow authenticating `User` records where `isAdmin: true` and storing admin metadata in `req.session.admin`. |
| **Analytics Dashboard** | Interactive dashboard (`/admin/dashboard`) fetching time-windowed revenue, order count, and units-sold KPIs with period-over-period percentage deltas (`today`, `week`, `month`, `year`), multi-series Chart.js sales/order trends (7, 30, 90, 365 days), and Top 10 Products, Categories, and Publishers rankings. |
| **Customer Moderation** | Paginated customer listing, name/email search, and instant block/unblock toggling (`PATCH /admin/customer/:id`). Blocked users are automatically logged out on their next `/user` request via `checkBlocked` middleware. |
| **Category Management** | View, search, paginate, create, edit, and list/unlist book categories (`isListed` toggle via `PATCH /admin/categories/:id`). |
| **Product Catalog Management** | Create and edit books with validation, category association, pricing, offers, and a mandatory 3-image gallery uploaded to Cloudinary after client-side Cropper.js cropping, plus search, pagination, and block/unblock toggling (`PATCH /admin/product/:id`). |
| **Inventory & Status Control** | Dedicated stock management view (`/admin/inventory`) supporting search, pagination, non-negative quantity updates, and status transitions (`Available`, `Out of Stock`, `Discontinued`). |
| **Coupon & Offer Administration** | Create, edit, and delete `Flat` or `Percentage` coupons with minimum cart amount, max discount cap, usage limits (`1–5` on creation), and future expiry dates. Apply or remove percentage offers on individual products or entire categories from `/admin/offers`. |
| **Order Fulfillment & Return Review** | Searchable, paginated order management table, detailed order view, bulk item status progression (`Placed` -> `Shipped` -> `Out for Delivery` -> `Delivered`, etc., guarding terminal states), and approve/reject workflows for customer `Return Requested` items (approvals credit the user's wallet and restore product stock). |
| **Sales Reporting & Exports** | Item-level delivered sales report (`/admin/sales-report`) supporting `daily`, `weekly`, `monthly`, and `custom` date-range filters, net revenue calculation after proportional coupon share, pagination, and downloadable PDF (`pdfkit`) and Excel `.xlsx` (`exceljs`) exports. |

---

## Screenshots and Application Preview

The repository includes the storefront hero banner displayed at the top of this README ([`public/images/bookly_banner.webp`](public/images/bookly_banner.webp)), which is rendered on the customer home page. No additional rendered UI screenshots are currently committed to the repository.

Recommended screenshots to add under `docs/screenshots/` (or `public/images/`) in a future update:

| Preview Area | Recommended View to Capture |
|---|---|
| Storefront & Discovery | Home page (`/user/home`), Shop catalog with active filters (`/user/shop`), and Product detail zoom view (`/user/product-details/:id`) |
| Cart & Checkout | Shopping cart summary (`/user/cart`) and Checkout with coupon & Razorpay selection (`/user/checkout`) |
| Customer Account | Profile overview (`/user/profile`), Order detail tracking (`/user/profile/orders/:id`), and Wallet history (`/user/wallet`) |
| Admin Console | Analytics dashboard (`/admin/dashboard`), Product Cropper upload (`/admin/product-add`), Order return review (`/admin/orders/:id`), and Sales Report (`/admin/sales-report`) |

---

## Technology Stack

Only technologies actively imported or loaded by the application runtime and templates are listed below.

| Layer | Technology | Version (`package.json`) | Responsibility |
|---|---|---|---|
| **Runtime** | Node.js (ESM) | Verified on `v22.23.4` (`>= 20.11` required) | Server execution with native ES modules (`"type": "module"`) and `import.meta.dirname` |
| **Web Framework** | Express.js | `^4.21.2` | HTTP routing, middleware composition, JSON & form handling |
| **Templating Engine** | EJS | `^3.1.10` | Server-side HTML rendering across `views/user`, `views/admin`, and `views/partials` |
| **Database & ODM** | MongoDB + Mongoose | `^8.12.1` | Document persistence, schema validation, population, and indexes |
| **Session & Auth** | `express-session`, `passport`, `passport-google-oauth20`, `bcrypt` | `^1.18.1`, `^0.7.0`, `^2.0.0`, `^5.1.1` | Server-side sessions, Google OAuth 2.0 login, password hashing |
| **Payments** | Razorpay Node SDK + Checkout JS | `^2.9.6` | Online payment order creation (`INR`) and client checkout modal |
| **Media Upload & Storage** | `multer`, `multer-storage-cloudinary`, Cloudinary | `^1.4.5-lts.1`, `^4.0.0` (transitive `cloudinary ^1.21.0`) | Multipart parsing and direct image upload to Cloudinary folders |
| **Email Delivery** | `nodemailer` | `^6.10.0` | Gmail SMTP transport for signup OTP, email-change OTP, and password reset links |
| **Reporting & Invoices** | `pdfkit`, `exceljs` | `^0.17.0`, `^4.4.0` | Dynamic PDF invoice/report streaming and `.xlsx` spreadsheet generation |
| **HTTP Logging & Env** | `morgan`, `dotenv`, `connect-flash` | `^1.10.0`, `^16.4.7`, `^0.1.1` | Request logging (`dev` format), `.env` loading, flash middleware |
| **Frontend Libraries (CDN)** | Tailwind CSS, Chart.js, Cropper.js, SweetAlert2, jQuery, Font Awesome, RemixIcon | Loaded via CDN in EJS templates | Responsive styling, dashboard charts, 1:1 image cropping, toast/modal alerts, AJAX forms |
| **Dev Tooling** | `nodemon`, `eslint`, `@eslint/js`, `globals` | `^3.1.9`, `^9.35.0`, `^16.4.0` | Local auto-reload (`npm start`) and flat-config JS linting (`eslint.config.mjs`) |

> **Dependency Note:** `package.json` also contains several packages (`bcryptjs`, `cookie-parser`, `cookie-session`, `csurf`, `express-ejs-layouts`, `express-validator`, `google-auth-library`, `jsonwebtoken`, `method-override`, `sharp`) that are installed in the manifest but are not currently imported in application source files. `express-rate-limit` (`^7.5.0`) is imported in `controllers/admin/adminControllers.js` (`loginLimiter`) but is not yet attached to routes.

---

## Application Architecture

Bookly is implemented as a **server-rendered Monolithic MVC application** running in a single Node.js process (`app.js`).

### Request & Middleware Flow

1. **Initialization (`app.js`):** Loads `.env`, enables `trust proxy` for reverse-proxy environments, connects to MongoDB via `config/db.js`, and configures Passport Google OAuth via `config/passport.js`.
2. **Global Middleware Pipeline:**
   - `express.json()` and `express.urlencoded({ extended: true })`
   - `express-session` (72-hour `httpOnly`, `sameSite: 'lax'` cookie; `secure` enabled when `NODE_ENV === 'production'`)
   - `passport.initialize()` and `passport.session()`
   - `connect-flash` (`flash()`) and `morgan('dev')`
   - `Cache-Control: no-store, no-cache, must-revalidate, private` header injection
   - EJS multi-directory view configuration (`views/user` and `views/admin`) and static asset serving from `public/`
3. **Domain Routing & Guards:**
   - `GET /` redirects to `/user`.
   - `/user/*` passes through `checkBlocked` (checks `req.session.user._id` against MongoDB `User.isBlocked` and destroys session if blocked) before entering `routes/userRoutes.js`, where protected endpoints apply `userAuth`.
   - `/admin/*` enters `routes/adminRoutes.js`, where protected endpoints apply `adminAuth`.
4. **Error Propagation:** Controllers forward unexpected errors via `next(err)` to `middlewares/ErrorHandler.js`, which responds with JSON (`{ success: false, message }`) for XHR / `Accept: application/json` requests or renders `views/user/error.ejs`.

```mermaid
flowchart LR
    Browser["Browser (EJS Views, Fetch and jQuery AJAX, Razorpay JS, Cropper.js)"]

    subgraph Express["Express Monolith (app.js)"]
        direction TB
        MW["Global Middleware: json/urlencoded -> express-session -> passport -> morgan -> Cache-Control"]
        Static["Static Assets (/css, /js, /images)"]
        UserRouter["/user Router (checkBlocked -> userRoutes -> userAuth / Multer)"]
        AdminRouter["/admin Router (adminRoutes -> adminAuth / Multer)"]
        UserCtrl["User Controllers (Auth, Shop, Profile, Cart, Wishlist, Coupon, Checkout, Wallet)"]
        AdminCtrl["Admin Controllers (Dashboard, Customers, Categories, Products, Inventory, Coupons, Offers, Orders, Sales Report)"]
        Models["Mongoose ODM & Utils (models/*, razorpay.js, salesFilter.js, generateReferralCode.js)"]
        ErrHandler["ErrorHandler Middleware (JSON or error.ejs)"]
    end

    MongoDB[("MongoDB")]
    Google["Google OAuth 2.0"]
    Razorpay["Razorpay API"]
    Cloudinary["Cloudinary Storage"]
    SMTP["Gmail SMTP (Nodemailer)"]
    Docs["PDFKit / ExcelJS Streams"]

    Browser --> MW
    MW --> Static
    MW --> UserRouter
    MW --> AdminRouter
    UserRouter --> UserCtrl
    AdminRouter --> AdminCtrl
    UserCtrl --> Models
    AdminCtrl --> Models
    UserCtrl --> ErrHandler
    AdminCtrl --> ErrHandler
    Models --> MongoDB
    UserRouter --> Google
    UserCtrl --> Razorpay
    UserRouter --> Cloudinary
    AdminRouter --> Cloudinary
    UserCtrl --> SMTP
    UserCtrl --> Docs
    AdminCtrl --> Docs
```

---

## Core Application Workflows

### Authentication and Onboarding

Bookly supports local email/password registration with session-buffered OTP verification as well as Google OAuth 2.0 social login.

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant R as "userRoutes / passport"
    participant U as "userControllers"
    participant S as "Express Session"
    participant Mail as "Nodemailer (Gmail)"
    participant DB as "MongoDB (User)"

    rect rgb(240, 249, 255)
        Note over C,DB: Email / Password Registration with OTP & Referral
        C->>R: POST /user/signup (name, email, phone, password, referralCode?)
        R->>U: signupStep1()
        U->>DB: Check existing email or phone
        U->>U: Hash password (bcrypt) & generate 6-digit OTP
        U->>S: Store req.session.tempUser + referredBy
        U-->>Mail: Send OTP email
        U-->>C: 200 JSON { success: true }

        C->>R: POST /user/verify-otp (otp)
        R->>U: verifyOtp()
        U->>S: Validate otp & otpExpires in tempUser
        U->>DB: User.create(..., referralCode, wallet: 50 or 0)
        alt Valid referralCode used
            U->>DB: Credit ₹100 to referrer wallet
        end
        U-->>C: 200 JSON { success: true }
    end

    rect rgb(245, 245, 250)
        Note over C,DB: Google OAuth 2.0 Flow
        C->>R: GET /user/google
        R->>C: Redirect to Google Consent Screen
        C->>R: GET /user/google/callback
        R->>DB: Lookup by googleId or email (create user if new)
        alt User is blocked
            R-->>C: Redirect /user/login (auth rejected)
        else User active
            R->>S: req.session.user = req.user
            R-->>C: Redirect /user/home
        end
    end
```

### Shopping, Checkout, and Razorpay Payment

```mermaid
flowchart TD
    A["Browse /user/shop (Search, Category, Price Range, Sort)"] --> B["Product Details (Best of Product or Category Offer)"]
    B --> C["Add to Cart (POST /user/cart/add/:productId)"]
    C --> D["Cart Review (Adjust Qty or Remove)"]
    D --> E["GET /user/checkout (Load Addresses, Cart Items, Valid Coupons)"]
    E --> F{"Apply Coupon?"}
    F -- "Yes" --> G["POST /user/apply-coupon (Validate active, expiry, minCartAmount, usageLimit)"]
    G --> H{"Payment Method"}
    F -- "No" --> H

    H -- "COD" --> I{"Total > ₹1000?"}
    I -- "Yes" --> J["Redirect /user/checkout with codLimitError"]
    I -- "No" --> K["POST /user/place-order"]

    H -- "Online (Razorpay)" --> L["POST /user/create-order (Verify Stock & Create Razorpay Order)"]
    L --> M["Open Razorpay Checkout Modal"]
    M -- "Payment Success" --> N["Submit payment_id & order_id to POST /user/place-order"]
    M -- "Modal Dismissed" --> O["POST /user/place-order (status: Failed) -> /user/order-failure"]

    K --> P["Save Order (Placed) & Increment User.couponUsage"]
    N --> P
    P --> Q["Atomic Stock Decrement (quantity >= item.qty)"]
    Q -- "Insufficient Stock" --> R["Redirect /user/order-failure"]
    Q -- "Success" --> S["Clear Cart & Remove Purchased Items from Wishlist -> /user/order-success"]
```

> **Payment Verification Note:** In the current implementation, `POST /user/place-order` checks for the presence of `razorpay_payment_id`, `razorpay_order_id`, and `status !== 'Failed'`. Server-side HMAC-SHA256 `razorpay_signature` verification and Razorpay webhooks are not implemented yet.

### Order Lifecycle, Returns, and Wallet Refunds

```mermaid
stateDiagram-v2
    [*] --> Placed: Checkout Confirmed (COD or Online)
    [*] --> Failed: Payment Dismissed or Stock Failure

    Placed --> Shipped: Admin updates order status
    Shipped --> OutForDelivery: Admin updates order status
    OutForDelivery --> Delivered: Admin updates order status

    Placed --> Cancelled: Customer cancels item or Online order (Restores stock and refunds Online payments to Wallet)

    Delivered --> ReturnRequested: Customer submits return reason
    ReturnRequested --> Returned: Admin approves return (Restores stock and credits proportional refund to Wallet)
    ReturnRequested --> Delivered: Admin rejects return
```

---

## Database Design

Bookly uses **MongoDB** with **Mongoose** schemas defined in `models/`.

### Collections Summary

| Model / Collection | File | Key Fields | Constraints, Indexes & Embedded Docs |
|---|---|---|---|
| `User` | [`models/userSchema.js`](models/userSchema.js) | `name`, `email`, `phone`, `password`, `wallet`, `walletTransactions`, `googleId`, `userImage`, `isBlocked`, `isAdmin`, `wishlist`, `cart`, `couponUsage`, `referralCode`, `referredBy` | `email` (`unique`, `sparse`), `referralCode` (`unique`, `sparse`), `otpExpires` (`index: { expires: '1m' }`), `couponUsage` (`Map` of `Number`), embedded `cart[]` (`product` ref `Product`, `quantity`) and `walletTransactions[]` (`type: credit/debit`, `amount`, `description`, `orderId`, `date`) |
| `Address` | [`models/addressSchema.js`](models/addressSchema.js) | `userId`, `address[]` | `userId` (`ref: 'User'`, required); embedded `address[]` (`addressType`, `name`, `city`, `landmark`, `state`, `pincode`, `phone`, `altPhone`, `isDefault`) |
| `category` | [`models/categorySchema.js`](models/categorySchema.js) | `name`, `description`, `isListed`, `categoryOffer` | `name` (`unique`, required); `timestamps: true` |
| `Product` | [`models/productSchema.js`](models/productSchema.js) | `name`, `description`, `publisher`, `category`, `price`, `productOffer`, `quantity`, `color`, `productImage`, `isBlocked`, `status`, `appliedOffer`, `discountedPrice` | `category` (`ref: 'category'`), `status` (`enum: ['Available', 'Out of Stock', 'Discontinued']`), `productImage` (`[String]`); `timestamps: true` |
| `Order` | [`models/orderSchema.js`](models/orderSchema.js) | `orderId`, `user`, `items[]`, `address`, `paymentMethod`, `totalAmount`, `status`, `couponApplied`, `couponDiscount`, `productDiscount`, `discountAmount` | `orderId` (`unique`, required), `user` (`ref: 'User'`), `paymentMethod` (`enum: ['COD', 'Online']`), `status` & `items[].status` (`enum: ['Placed', 'Shipped', 'Out for Delivery', 'Delivered', 'Return Requested', 'Returned', 'Cancelled', 'Failed']`), embedded `address` snapshot, `timestamps: true` |
| `Coupon` | [`models/couponSchema.js`](models/couponSchema.js) | `code`, `discountType`, `discountAmount`, `minCartAmount`, `maxDiscount`, `expiresAt`, `usageLimit`, `isActive` | `code` (`unique`, `uppercase`, `trim`), `discountType` (`enum: ['Flat', 'Percentage']`), `timestamps: true` |

> **Schema Note:** [`models/adminSchema.js`](models/adminSchema.js) and [`models/brandSchema.js`](models/brandSchema.js) also exist in `models/` but are not imported by active routes or controllers. Admin authentication queries `User` with `isAdmin: true`, and products store `publisher` as a string field.

### Entity-Relationship Diagram

```mermaid
erDiagram
    User ||--o| Address : "has saved addresses"
    User ||--o{ Order : "places"
    User |o--o{ User : "refers via referredBy"
    category ||--o{ Product : "categorizes"
    Order }o--|{ Product : "contains via items"
    User }o--o{ Product : "wishlists"
    User }o--o{ Product : "carts via cart[]"

    User {
        objectId _id PK
        string name
        string email UK
        string phone
        string password
        number wallet
        string googleId
        boolean isBlocked
        boolean isAdmin
        string referralCode UK
        objectId referredBy FK
    }

    Address {
        objectId _id PK
        objectId userId FK
        array address
    }

    category {
        objectId _id PK
        string name UK
        string description
        boolean isListed
        number categoryOffer
    }

    Product {
        objectId _id PK
        string name
        string publisher
        objectId category FK
        number price
        number productOffer
        number appliedOffer
        number discountedPrice
        number quantity
        string status
        boolean isBlocked
    }

    Order {
        objectId _id PK
        string orderId UK
        objectId user FK
        array items
        object address
        string paymentMethod
        number totalAmount
        string status
        string couponApplied
        number couponDiscount
    }

    Coupon {
        objectId _id PK
        string code UK
        string discountType
        number discountAmount
        number minCartAmount
        number maxDiscount
        date expiresAt
        number usageLimit
        boolean isActive
    }
```

---

## Project Structure

```text
Bookly/
├── app.js                         # Express bootstrap, middleware pipeline, view paths, route mounting
├── package.json                   # Project metadata, ESM configuration, dependencies, npm scripts
├── eslint.config.mjs              # ESLint v9 flat configuration for browser + Node ESM globals
├── config/
│   ├── cloudinary.js              # Cloudinary v2 SDK configuration
│   ├── db.js                      # Mongoose MongoDB connection initializer
│   ├── messages.js                # Centralized validation, error, and status response messages
│   ├── passport.js                # Passport Google OAuth 2.0 strategy & session serialization
│   └── statusCodes.js             # HTTP status code constants
├── controllers/
│   ├── admin/                     # Admin panel business logic (dashboard, users, catalog, orders, reports)
│   └── user/                      # Storefront, auth, cart, wishlist, checkout, wallet, profile controllers
├── middlewares/
│   ├── auth.js                    # userAuth & adminAuth session route guards
│   ├── checkBlocked.js            # Middleware invalidating sessions of blocked users under /user
│   ├── ErrorHandler.js            # Global Express error handler (JSON for AJAX, error.ejs for HTML)
│   └── multer.js                  # Multer + CloudinaryStorage upload factory (uploadTo)
├── models/                        # Mongoose schemas (User, Address, Product, category, Order, Coupon, Admin, Brand)
├── routes/
│   ├── userRoutes.js              # Storefront and authenticated customer routes (/user/*)
│   └── adminRoutes.js             # Admin panel and reporting routes (/admin/*)
├── utils/
│   ├── emailService.js            # Standalone Nodemailer OTP helper module
│   ├── generateReferralCode.js    # Referral code generator (4-char uppercase name prefix + 4 digits)
│   ├── razorpay.js                # Razorpay SDK client initialization
│   └── salesFilter.js             # Date-range query builder for delivered sales report exports
├── public/
│   ├── css/styles.css             # Custom storefront CSS styles
│   ├── images/bookly_banner.webp  # Hero banner displayed on the storefront and README
│   └── js/main.js                 # Frontend DOM helpers and UI behavior script
└── views/
    ├── admin/                     # Admin console EJS pages and layout.ejs
    ├── partials/                  # Shared headers, sidebars, footers for user, profile, and admin views
    └── user/                      # Customer storefront, auth, checkout, and profile EJS templates
```

---

## External Services and Integrations

| Integration | Purpose | Configuration & Usage | Failure Behavior |
|---|---|---|---|
| **MongoDB (Mongoose)** | Primary persistence for users, addresses, catalog, orders, and coupons | Configured in [`config/db.js`](config/db.js) with `MONGO_URI`. | Logs connection error and terminates the process (`process.exit(1)`). |
| **Google OAuth 2.0 (Passport)** | Social sign-in and automatic user creation | Configured in [`config/passport.js`](config/passport.js) with `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `NODE_ENV`-selected callback URL; mounted in [`routes/userRoutes.js`](routes/userRoutes.js). | Redirects to `/user/login` on `failureRedirect` or passes errors to Passport `done(err, null)`. |
| **Razorpay** | Online INR order creation and browser Checkout SDK | Initialized in [`utils/razorpay.js`](utils/razorpay.js); used in [`controllers/user/checkOutControllers.js`](controllers/user/checkOutControllers.js) and [`views/user/checkout.ejs`](views/user/checkout.ejs). | Modal dismissal posts `status: 'Failed'`, creates a `Failed` order record, and redirects to `/user/order-failure`. |
| **Cloudinary + Multer** | Cloud image hosting for product galleries and user profile avatars | Configured in [`config/cloudinary.js`](config/cloudinary.js) and [`middlewares/multer.js`](middlewares/multer.js), saving under `bookly/profileImages` and `bookly/product-images`. | Propagates upload errors to the global `ErrorHandler`; product edit catch block attempts local cleanup if files exist. |
| **Nodemailer (Gmail)** | Sends signup OTP, profile email-change OTP, and password reset emails | Configured inline in [`controllers/user/userControllers.js`](controllers/user/userControllers.js), [`controllers/user/profileControllers.js`](controllers/user/profileControllers.js), and [`utils/emailService.js`](utils/emailService.js). | Signup OTP fires asynchronously (`transporter.sendMail`); resend, profile OTP, and forgot-password await delivery and pass errors to `next(err)`. |
| **PDFKit & ExcelJS** | Generates customer PDF invoices and admin PDF/Excel sales reports | Used in [`controllers/user/profileControllers.js`](controllers/user/profileControllers.js) and [`controllers/admin/salesReportControllers.js`](controllers/admin/salesReportControllers.js). | Streams binary PDF/XLSX directly to HTTP response; forwards exceptions to `next(err)`. |

---

## Installation and Local Development

### Prerequisites

- **Node.js:** `>= 20.11.0` (verified locally on `v22.23.4`; `import.meta.dirname` used in `app.js` and `controllers/admin/productControllers.js` requires Node 20.11+)
- **npm:** `>= 10` (verified locally on `10.9.9`)
- **MongoDB:** Local `mongod` instance or a MongoDB Atlas cluster URI
- **Git**
- **External Service Accounts** (for full integration functionality):
  - Google Cloud OAuth 2.0 Client credentials
  - Gmail account with an App Password for Nodemailer SMTP
  - Cloudinary account (`cloud_name`, `api_key`, `api_secret`)
  - Razorpay account (`key_id`, `key_secret` in Test or Live mode)

### Setup Steps

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Melvin-James/Bookly.git
   cd Bookly
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Create a `.env` file** at the repository root using the template below (see [Environment Variables](#environment-variables) for details).

4. **Ensure MongoDB is running** locally (or verify network access to your Atlas cluster).

5. **Start the application:**

   ```bash
   npm start
   ```

   Open `http://localhost:3000` in your browser (root `/` redirects to `/user`).

### Environment Variables

All `process.env` references verified across the codebase:

| Variable | Required | Integration / Module | Default | Description & Example Format |
|---|---|---|---|---|
| `PORT` | Optional | `app.js` | `3000` | Port the HTTP server listens on (`3000`). |
| `NODE_ENV` | Recommended | `app.js`, `config/passport.js` | None (`undefined`) | Set to `development` locally so Google OAuth uses `GOOGLE_CALLBACK_DEV` and session cookies work over `http://localhost`. Set to `production` behind HTTPS for `cookie.secure: true` and `GOOGLE_CALLBACK_PROD`. |
| `MONGO_URI` | Required | `config/db.js` | None | MongoDB connection string (e.g., `mongodb://localhost:27017/bookly`). |
| `SESSION_SECRET` | Required | `app.js` | None | Secret key used by `express-session` to sign session cookies. |
| `GOOGLE_CLIENT_ID` | Required for Google OAuth | `config/passport.js`, `userControllers.js` | None | Google OAuth 2.0 Client ID. |
| `GOOGLE_CLIENT_SECRET` | Required for Google OAuth | `config/passport.js` | None | Google OAuth 2.0 Client Secret. |
| `GOOGLE_CALLBACK_DEV` | Required when `NODE_ENV=development` | `config/passport.js` | None | Authorized redirect URI for local dev (e.g., `http://localhost:3000/user/google/callback`). |
| `GOOGLE_CALLBACK_PROD` | Required when `NODE_ENV!=development` | `config/passport.js` | None | Authorized redirect URI for production (e.g., `https://your-domain.com/user/google/callback`). |
| `NODEMAILER_EMAIL` | Required for Email OTP & Reset | `userControllers.js`, `profileControllers.js`, `emailService.js` | None | Gmail address used to send verification OTPs and password reset emails. |
| `NODEMAILER_PASSWORD` | Required for Email OTP & Reset | `userControllers.js`, `profileControllers.js`, `emailService.js` | None | Gmail App Password (2FA must be enabled on the Google account). |
| `RESET_LINK` | Required for Password Reset | `userControllers.js` | None | Base password reset URL (controller appends `?token=<token>`, e.g., `http://localhost:3000/user/reset-password`). |
| `CLOUDINARY_CLOUD_NAME` | Required for Image Uploads | `config/cloudinary.js` | None | Cloudinary cloud identifier. |
| `CLOUDINARY_API_KEY` | Required for Image Uploads | `config/cloudinary.js` | None | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Required for Image Uploads | `config/cloudinary.js` | None | Cloudinary API secret. |
| `RAZORPAY_KEY_ID` | Required for Online Payments | `utils/razorpay.js`, `views/user/checkout.ejs` | None | Razorpay API Key ID (use `rzp_test_...` for test mode, `rzp_live_...` for live mode). |
| `RAZORPAY_KEY_SECRET` | Required for Online Payments | `utils/razorpay.js` | None | Razorpay API Key Secret matching your test or live `RAZORPAY_KEY_ID`. |

#### Example `.env` Template

```env
PORT=3000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/bookly
SESSION_SECRET=replace_with_a_long_random_secret

# Google OAuth 2.0
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_DEV=http://localhost:3000/user/google/callback
GOOGLE_CALLBACK_PROD=https://your-domain.com/user/google/callback

# Email (Nodemailer Gmail SMTP)
NODEMAILER_EMAIL=your_email@gmail.com
NODEMAILER_PASSWORD=your_16_char_gmail_app_password
RESET_LINK=http://localhost:3000/user/reset-password

# Cloudinary Media Storage
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Razorpay Payment Gateway (Test Mode)
RAZORPAY_KEY_ID=rzp_test_your_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

### Running the Application

Available scripts in `package.json`:

- `npm start` — Runs `nodemon app`, starting the server with automatic file-change restarts.
- `npm test` — Placeholder script only (`echo "Error: no test specified" && exit 1`). No automated test suite exists yet.

#### Admin Access Note

The repository does not contain a database seed script. Administrator login (`POST /admin/login`) authenticates against the `users` collection for documents with `isAdmin: true` and a `bcrypt`-hashed `password`. To access `/admin/login` in a fresh local database, insert or promote a user record in MongoDB with `isAdmin: true` and a bcrypt password hash (minimum 6 characters before hashing).

### Troubleshooting

- **`TypeError` on `import.meta.dirname`:** Upgrade Node.js to `20.11.0+` (or `22.x`). Older Node 18/20.0–20.10 releases do not define `import.meta.dirname`.
- **Server exits immediately with `MongoDB Connection Error`:** Verify `MONGO_URI` is set in `.env` and that your local MongoDB daemon or Atlas cluster is reachable.
- **Session lost or login loop on `http://localhost`:** Ensure `NODE_ENV` is set to `development`, not `production`. When `NODE_ENV=production`, `express-session` sets `cookie.secure: true`, preventing cookies from being sent over plain HTTP.
- **Google OAuth `redirect_uri_mismatch`:** Set `NODE_ENV=development` locally so Passport selects `GOOGLE_CALLBACK_DEV`, and ensure the exact callback URL is registered under **Authorized redirect URIs** in Google Cloud Console.
- **Nodemailer authentication failure (`Invalid login`):** Gmail accounts require 2-Step Verification and a dedicated 16-character App Password for `NODEMAILER_PASSWORD`.
- **Razorpay modal fails to open or `/user/create-order` errors:** Verify both `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` are populated in `.env` for the same mode (Test vs Live).
- **Image upload failure on product or profile edit:** Verify `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`. Product creation and updates also require exactly 3 images (`jpg`, `jpeg`, `png`, or `webp`).
- **Port conflict (`EADDRINUSE`):** Change `PORT` in `.env` (for example `PORT=3001`) and update `GOOGLE_CALLBACK_DEV` and `RESET_LINK` accordingly.

---

## Route and Endpoint Reference

Bookly is a server-rendered Express application: page routes render EJS HTML templates or issue redirects, while interactive actions (`fetch` and jQuery AJAX calls) return JSON payloads or trigger binary file downloads.

### Customer and Storefront Routes

Mounted under `/user` (global `checkBlocked` middleware applied to all `/user` routes; root `GET /` redirects to `/user`).

#### Authentication & Storefront

| Method | Endpoint | Access / Middleware | Description |
|---|---|---|---|
| `GET` | `/` | Public | Redirects to `/user` |
| `GET` | `/user`, `/user/home` | Public | Renders home page with 4 latest unblocked products and computed offers |
| `GET` | `/user/signup` | Public | Renders two-step signup page |
| `POST` | `/user/signup` | Public | Validates signup fields, stores `tempUser` in session, emails 6-digit OTP (JSON) |
| `POST` | `/user/verify-otp` | Public (requires `tempUser` in session) | Verifies OTP, creates `User`, processes referral bonus, returns JSON |
| `POST` | `/user/resendOtp` | Public (requires `tempUser` in session) | Generates and emails a new signup OTP (JSON) |
| `GET` | `/user/google` | Public (Passport) | Initiates Google OAuth 2.0 authentication |
| `GET` | `/user/google/callback` | Public (Passport) | Handles Google OAuth callback, sets `req.session.user`, redirects `/user/home` |
| `GET` | `/user/login` | Public | Renders login page (redirects to `/user/home` if logged in) |
| `POST` | `/user/login` | Public | Authenticates non-admin, non-blocked customer and sets `req.session.user` (JSON) |
| `GET` | `/user/forgot-password` | Public | Renders forgot-password form |
| `POST` | `/user/forgot-password` | Public | Stores reset token in session and emails `RESET_LINK` (JSON) |
| `GET` | `/user/reset-password` | Public | Validates query `token` against session and renders reset form |
| `POST` | `/user/reset-password` | Public | Hashes and saves new password, redirects to `/user/login` |
| `GET` | `/user/logout` | `userAuth` | Destroys session and redirects to `/user/login` |
| `GET` | `/user/shop` | `userAuth` | Renders paginated, searchable, filterable, sortable book catalog |
| `GET` | `/user/product-details/:id` | Public | Renders book detail page with offer pricing and related products |

#### Profile, Addresses, Orders & Wallet

| Method | Endpoint | Access / Middleware | Description |
|---|---|---|---|
| `GET` | `/user/profile` | `userAuth` | Renders user profile, referral code, wallet summary, and addresses |
| `GET` | `/user/profile/edit` | `userAuth` | Renders edit-profile form |
| `POST` | `/user/profile/edit` | `userAuth`, `uploadTo('profileImages').single('userImage')` | Updates profile details/avatar; triggers OTP email flow if email changed |
| `GET` | `/user/profile/verify-otp` | Session user expected (no `userAuth` guard on route) | Renders profile email-change OTP verification page |
| `POST` | `/user/profile/verify-otp` | Session user expected (no `userAuth` guard on route) | Verifies email-change OTP and updates `User.email` |
| `GET` | `/user/profile/change-password` | `userAuth` | Renders password change form |
| `POST` | `/user/profile/change-password` | `userAuth` | Validates current password and updates `bcrypt` hash |
| `GET` | `/user/profile/addresses` | `userAuth` | Renders saved addresses list |
| `GET` | `/user/profile/addresses/add` | `userAuth` | Renders add-address form |
| `POST` | `/user/profile/addresses/add` | `userAuth` | Appends a new address to the user's `Address` document |
| `GET` | `/user/profile/addresses/edit/:addressId` | `userAuth` | Renders edit-address form |
| `POST` | `/user/profile/addresses/edit/:addressId` | `userAuth` | Updates an existing embedded address |
| `POST` | `/user/profile/addresses/delete/:addressId` | `userAuth` | Removes an address by ID |
| `GET` | `/user/profile/orders` | `userAuth` | Renders customer order history (supports `?search=` by `orderId`) |
| `GET` | `/user/profile/orders/:id` | `userAuth` | Renders detailed order status, item list, and actions |
| `POST` | `/user/profile/orders/:id/cancel` | `userAuth` | Cancels a `Placed` order, restores stock, credits wallet for Online orders (JSON) |
| `POST` | `/user/profile/orders/cancel-item/:orderId/:productId` | `userAuth` | Cancels a single order item, restores stock, refunds proportional amount for Online orders (JSON) |
| `POST` | `/user/profile/orders/return-item/:orderId/:productId` | `userAuth` | Submits an item-level return request with `reason` (JSON) |
| `GET` | `/user/profile/orders/:id/invoice` | `userAuth` | Generates and streams a PDFKit invoice download |
| `GET` | `/user/wallet` | `userAuth` | Renders wallet balance and initial 5 transactions |
| `GET` | `/user/wallet/transactions` | `userAuth` | Returns paginated wallet transaction history (JSON) |

#### Cart, Wishlist, Coupons & Checkout

| Method | Endpoint | Access / Middleware | Description |
|---|---|---|---|
| `GET` | `/user/cart` | `userAuth` | Renders shopping cart with savings and discounted subtotal |
| `POST` | `/user/cart/add/:productId` | `userAuth` | Adds an available product to cart and removes it from wishlist if present (JSON) |
| `POST` | `/user/cart/update/:productId` | `userAuth` | Increments or decrements cart item quantity within stock limits (JSON) |
| `POST` | `/user/cart/remove/:productId` | `userAuth` | Removes an item from `User.cart` (JSON) |
| `GET` | `/user/itemsInCartcount` | Public (session-aware) | Returns `{ success: true, value }` cart item count (JSON) |
| `GET` | `/user/wishlist` | `userAuth` | Renders customer wishlist |
| `POST` | `/user/wishlist/:productId` | `userAuth` | Toggles a product in/out of `User.wishlist` (JSON) |
| `POST` | `/user/wishlist/move-to-cart/:productId` | Session user expected (no `userAuth` guard on route) | Moves item from wishlist to cart (JSON) |
| `GET` | `/user/itemsInWishlistCount` | Public (session-aware) | Returns `{ success: true, value }` wishlist item count (JSON) |
| `GET` | `/user/checkout` | `userAuth` | Renders checkout with addresses, cart items, and eligible coupons |
| `GET` | `/user/checkout/addAddress` | `userAuth` | Renders add-address form returning to `/user/checkout` |
| `POST` | `/user/checkout/addAddress` | `userAuth` | Saves address and redirects back to `/user/checkout` |
| `POST` | `/user/apply-coupon` | `userAuth` | Validates coupon and stores discount calculation in `req.session.coupon` (JSON) |
| `POST` | `/user/remove-coupon` | `userAuth` | Clears `req.session.coupon` (JSON) |
| `POST` | `/user/create-order` | `userAuth` | Verifies cart stock and creates a Razorpay order in paise (JSON) |
| `POST` | `/user/place-order` | `userAuth` | Places COD or Online order, records failures, decrements stock, clears cart |
| `GET` | `/user/order-success` | `userAuth` | Renders order confirmation page |
| `GET` | `/user/order-failure` | `userAuth` | Renders payment/order failure page |

### Administrator Routes

Mounted under `/admin`.

#### Auth, Dashboard & Customers

| Method | Endpoint | Access / Middleware | Description |
|---|---|---|---|
| `GET` | `/admin/pageerror` | Public | Renders admin error page |
| `GET` | `/admin/login` | Public | Renders admin login page (redirects to `/admin/dashboard` if logged in) |
| `POST` | `/admin/login` | Public | Authenticates `User` (`isAdmin: true`) with `bcrypt`, sets `req.session.admin` (JSON) |
| `GET` | `/admin/logout` | Public | Destroys session and redirects to `/admin/login` |
| `GET` | `/admin/dashboard` | `adminAuth` | Renders admin analytics dashboard shell |
| `GET` | `/admin/dashboard/stats` | `adminAuth` | Returns KPI totals & period change percentages for `today`/`week`/`month`/`year` (JSON) |
| `GET` | `/admin/top-products` | `adminAuth` | Returns top 10 products by units sold and net revenue (JSON) |
| `GET` | `/admin/top-categories` | `adminAuth` | Returns top 10 categories by units sold and net revenue (JSON) |
| `GET` | `/admin/top-publishers` | `adminAuth` | Returns top 10 publishers by units sold and net revenue (JSON) |
| `GET` | `/admin/sales-chart` | `adminAuth` | Returns daily revenue & order count series for 7/30/90/365 days (JSON) |
| `GET` | `/admin/users` | `adminAuth` | Renders customer management page |
| `PATCH` | `/admin/customer/:id` | `adminAuth` | Toggles `User.isBlocked` (JSON) |
| `GET` | `/admin/search-customer` | `adminAuth` | Searches customers by name or email (JSON) |
| `GET` | `/admin/customer-pagination` | `adminAuth` | Returns paginated customers, 5 per page (JSON) |

#### Categories, Products & Inventory

| Method | Endpoint | Access / Middleware | Description |
|---|---|---|---|
| `GET` | `/admin/category` | `adminAuth` | Renders categories list |
| `PATCH` | `/admin/categories/:id` | `adminAuth` | Toggles `Category.isListed` (JSON) |
| `GET` | `/admin/search-category` | `adminAuth` | Searches categories by name (JSON) |
| `GET` | `/admin/category-pagination` | `adminAuth` | Returns paginated categories, 3 per page (JSON) |
| `GET` | `/admin/category-add` | `adminAuth` | Renders add-category form |
| `POST` | `/admin/category-add` | `adminAuth` | Validates and creates category |
| `GET` | `/admin/category-edit/:id` | `adminAuth` | Renders edit-category form |
| `POST` | `/admin/category-edit/:id` | `adminAuth` | Validates and updates category |
| `GET` | `/admin/products` | `adminAuth` | Renders product management page |
| `PATCH` | `/admin/product/:id` | `adminAuth` | Toggles `Product.isBlocked` (JSON) |
| `GET` | `/admin/product/search` | `adminAuth` | Searches products by name (JSON) |
| `GET` | `/admin/product-pagination` | `adminAuth` | Returns paginated products, 4 per page (JSON) |
| `GET` | `/admin/product-add` | `adminAuth` | Renders add-product form with Cropper.js |
| `POST` | `/admin/product-add` | `adminAuth`, `uploadTo('product-images').array('productImage', 3)` | Validates fields and 3 uploaded images, creates product (JSON) |
| `GET` | `/admin/product-edit/:id` | `adminAuth` | Renders edit-product form |
| `PATCH` | `/admin/product-edit/:id` | `adminAuth`, `uploadTo('product-images').array('productImage', 3)` | Updates product fields and preserves/replaces 3 images (JSON) |
| `GET` | `/admin/inventory` | `adminAuth` | Renders inventory management page |
| `GET` | `/admin/search-stock` | `adminAuth` | Searches inventory items by product name (JSON) |
| `GET` | `/admin/stock-pagination` | `adminAuth` | Returns paginated stock rows, 5 per page (JSON) |
| `POST` | `/admin/inventory/update-stock/:productId` | `adminAuth` | Updates product quantity and status (JSON) |
| `POST` | `/admin/inventory/update-status/:productId` | `adminAuth` | Updates product status enum (`Available`, `Out of Stock`, `Discontinued`) (JSON) |

#### Coupons, Offers, Orders & Sales Reports

| Method | Endpoint | Access / Middleware | Description |
|---|---|---|---|
| `GET` | `/admin/coupons` | `adminAuth` | Renders coupon list & creation modal |
| `POST` | `/admin/coupons/create` | `adminAuth` | Validates and creates coupon (JSON) |
| `GET` | `/admin/coupons/edit/:id` | `adminAuth` | Renders edit-coupon view |
| `POST` | `/admin/coupons/update/:id` | `adminAuth` | Validates and updates coupon (JSON) |
| `POST` | `/admin/coupons/delete/:id` | `adminAuth` | Deletes coupon by ID (JSON) |
| `GET` | `/admin/offers` | `adminAuth` | Renders product & category offers management view |
| `POST` | `/admin/offers/product`, `/admin/offers/product/:productId` | `adminAuth` | Applies percentage offer (`0–100`) to a product (JSON) |
| `POST` | `/admin/offers/product/delete/:productId` | `adminAuth` | Resets product offer to `0` (JSON) |
| `POST` | `/admin/offers/category` | `adminAuth` | Applies percentage offer (`0–100`) to a category (JSON) |
| `POST` | `/admin/offers/category/delete/:categoryId` | `adminAuth` | Resets category offer to `0` (JSON) |
| `GET` | `/admin/orders` | `adminAuth` | Renders admin orders list |
| `GET` | `/admin/search-order` | `adminAuth` | Searches orders by `orderId` (JSON) |
| `GET` | `/admin/order-pagination` | `adminAuth` | Returns paginated orders, 5 per page (JSON) |
| `GET` | `/admin/orders/:id` | `adminAuth` | Renders admin order detail view with return actions |
| `POST` | `/admin/orders/:orderId/status` | `adminAuth` | Updates non-cancelled item statuses and derives parent order status (JSON) |
| `POST` | `/admin/orders/approve-return/:orderId/:productId` | `adminAuth` | Approves item return, credits customer wallet, restores stock, redirects |
| `POST` | `/admin/orders/reject-return/:orderId/:productId` | `adminAuth` | Rejects item return and reverts item status to `Delivered`, redirects |
| `GET` | `/admin/sales-report` | `adminAuth` | Renders delivered-item sales report with date filters and summary stats |
| `GET` | `/admin/sale-pagination` | `adminAuth` | Returns paginated delivered sales items, 5 per page (JSON) |
| `GET` | `/admin/sales-report/download/pdf` | No `adminAuth` guard on route | Generates and downloads filtered PDF sales report |
| `GET` | `/admin/sales-report/download/excel` | No `adminAuth` guard on route | Generates and downloads filtered `.xlsx` sales report |

---

## Security and Engineering Practices

Verified mechanisms implemented in the codebase:

- **Password Hashing:** User and admin passwords are hashed using `bcrypt` (10 salt rounds) during registration, password resets, and password updates, and verified with `bcrypt.compare`.
- **Session & Cookie Hardening:** `express-session` configures `httpOnly: true`, `sameSite: 'lax'`, a 72-hour `maxAge`, `resave: false`, `saveUninitialized: false`, and `secure: true` when `NODE_ENV === 'production'` (backed by `app.set('trust proxy', true)`).
- **Cache Prevention:** Global middleware sets `Cache-Control: no-store, no-cache, must-revalidate, private` to prevent browsers from caching authenticated pages across back-button navigation.
- **Role & Account-Status Enforcement:** Separate `userAuth` and `adminAuth` session guards protect customer and administrative endpoints; customer login explicitly rejects `isAdmin` accounts, and `checkBlocked` verifies `User.isBlocked` on every `/user` request and destroys blocked user sessions.
- **Server-Side Input & Business Rule Validation:** Controllers enforce schema and payload checks across registration, admin login, product creation/editing (including MIME type and 5 MB image checks), coupon thresholds, inventory non-negative quantities, and COD order caps (`<= ₹1,000`).
- **Concurrency-Safe Stock Decrements:** Checkout uses conditional atomic updates (`Product.findOneAndUpdate({ _id, quantity: { $gte: item.quantity } }, { $inc: { quantity: -item.quantity } })`).

> **Important Security Context:** Several production hardening controls—including Razorpay HMAC signature verification, CSRF middleware (`csurf` is installed but unused), active rate limiting (`loginLimiter` is defined but unattached), persistent session storage, and consistent `adminAuth` guards on report download routes—are not yet wired in the current codebase. See [Known Limitations and Future Roadmap](#known-limitations-and-future-roadmap).

---

## Testing and Code Quality

- **Automated Testing:** There is currently **no automated test suite** (unit, integration, or end-to-end) in this repository. Running `npm test` executes the default placeholder script and exits with code `1`.
- **Linting:** **ESLint v9** (`^9.35.0`) is configured via [`eslint.config.mjs`](eslint.config.mjs) using `@eslint/js` recommended rules for Node and browser globals:

  ```bash
  npx eslint .
  ```

  Running ESLint against the current codebase reports unused variables, undefined `catch` error identifier typos, and an unnecessary regex escape across several controllers and `public/js/main.js`.
- **CI/CD:** No GitHub Actions workflows or automated deployment pipelines are currently configured.

---

## Known Limitations and Future Roadmap

The following items represent concrete gaps observed in the current repository and prioritized next steps:

- **Payment Signature & Webhook Verification:** Add server-side Razorpay HMAC-SHA256 verification (`razorpay_signature`) and webhook handling in `checkOutControllers.js` before marking online orders as `Paid` / `Placed`.
- **Security Hardening:**
  - Attach `adminAuth` middleware to `/admin/sales-report/download/pdf` and `/admin/sales-report/download/excel`, and `userAuth` to `/user/profile/verify-otp` and `/user/wishlist/move-to-cart/:productId`.
  - Export and mount `loginLimiter` (`express-rate-limit`) on `/admin/login`, `/user/login`, and OTP/reset routes.
  - Wire CSRF protection (`csurf` or modern alternative) on state-changing forms and AJAX endpoints.
- **Persistent Session Store:** Replace Express's default in-memory `MemoryStore` with a persistent store (e.g., `connect-mongo`) for multi-restart reliability and horizontal scaling.
- **Schema & Controller Bug Fixes:**
  - Remove the `{ index: { expires: '1m' } }` TTL index on `User.otpExpires` in `models/userSchema.js` (so MongoDB's TTL monitor cannot delete an entire `User` document during profile email changes) and store OTP records in a dedicated collection or session.
  - Persist `order.status = 'Cancelled'` for COD orders in `profileControllers.cancelOrder` (currently saved only inside the `paymentMethod === 'Online'` branch), and add `paymentStatus`, `razorpayPaymentId`, and `razorpayOrderId` fields to `models/orderSchema.js`.
  - Fix mismatched `catch (error) { next(err) }` variable references in `customerControllers.js`, `inventoryControllers.js`, `productControllers.js`, and `profileControllers.js`, and invoke `COUPON.MIN_CART_AMOUNT(coupon.minCartAmount)` as a function in `couponControllers.js`.
- **Wallet Checkout Spending:** Although wallet credits work for referrals and refunds, checkout currently only supports `COD` and `Online` payment methods; adding wallet balance payment or split-pay at checkout will complete the wallet lifecycle.
- **Automated Testing & CI:** Add unit and HTTP integration tests (e.g., Vitest/Jest + Supertest + MongoDB Memory Server) and a GitHub Actions workflow running `eslint` and tests on pull requests.
- **Cleanup & Observability:** Remove unused npm dependencies and unused `Admin` / `Brand` schema files (or implement brand management), standardize on `utils/emailService.js`, replace `console.log` OTP/debug output with structured logging, and add a `.env.example` template.

---

## Contributing

Contributions are welcome via feature or documentation branches:

1. Fork the repository and create a branch from `main` (`git checkout -b feat/your-change`).
2. Follow existing ES module conventions (`"type": "module"`) and validate changes with `npx eslint .`.
3. Verify flows manually via `npm start` against a local MongoDB test database (never commit `.env` or credentials).
4. Open a pull request describing the motivation, changes, and verification steps.

---

## License

This project is licensed under the **ISC License**, as specified in [`package.json`](package.json).
