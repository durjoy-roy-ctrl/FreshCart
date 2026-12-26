# FreshCart

> A Farm-to-Customer Marketplace that connects local farmers directly with customers, making fresh agricultural products easier to discover, purchase, and deliver.

**Project Type:** E-Commerce / Multi-Vendor Marketplace

## Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Proposed Solution](#proposed-solution)
- [Target Audience](#target-audience)
- [User Roles & Accessibility](#user-roles--accessibility)
- [Tech Stack](#tech-stack)
- [Core Features](#core-features)
- [Authentication & Authorization](#authentication--authorization)
- [Database Design](#database-design)
- [CRUD Operations](#crud-operations)
- [API Endpoints](#api-endpoints)
- [Inventory & Order Management](#inventory--order-management)
- [Security & Data Integrity](#security--data-integrity)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Development Milestones](#development-milestones)
- [Future Enhancements](#future-enhancements)
- [Team](#team)

---

## Overview

FreshCart is an online agricultural marketplace that connects local farmers directly with customers.

Farmers can register, list their agricultural products, manage inventory, and receive customer orders. Customers can explore fresh products, compare prices, add products to their cart, and place orders through the platform.

FreshCart aims to reduce the dependency on multiple intermediaries and create a convenient marketplace where customers can purchase fresh agricultural products directly from verified farmers.

The platform provides separate dashboards for customers, farmers, and administrators to manage their activities efficiently.

## Problem Statement

Traditional agricultural supply chains often involve multiple intermediaries between farmers and customers.

This creates several problems:

- Farmers may receive lower profits because of intermediary involvement.
- Customers may pay higher prices for agricultural products.
- Customers often have limited information about product freshness and origin.
- Small farmers may struggle to reach a wider customer base.
- Manual inventory and order management can lead to errors.
- Customers may find it difficult to identify reliable agricultural product sellers.

## Proposed Solution

FreshCart provides a centralized online marketplace where farmers can sell agricultural products directly to customers.

The system addresses these problems through:

- Direct farmer-to-customer product listings.
- Verified farmer profiles.
- Product freshness information, including harvest dates.
- Real-time product availability and stock management.
- Online product browsing, cart, and order placement.
- Order status tracking.
- Administrative monitoring and farmer verification.

## Target Audience

- **Local Farmers:** Individuals and agricultural producers who want to sell their products directly.
- **Customers:** Individuals and families who want to purchase fresh agricultural products.
- **Administrators:** Platform managers responsible for verifying farmers, monitoring products, and maintaining platform security.

## User Roles & Accessibility

FreshCart provides three primary user roles.

### 1. Customer

Customers can:

- Register and log in.
- Browse agricultural products.
- Search products by name.
- Filter products by category and price.
- View product details and farmer information.
- Add products to their shopping cart.
- Update product quantities or remove cart items.
- Place orders using Cash on Delivery (COD).
- View order history.
- Track order status.
- Submit product reviews and ratings.
- Manage their profiles and delivery addresses.

### 2. Farmer (Seller)

Farmers can:

- Register as a farmer.
- Create and manage their farmer profiles.
- Submit farm information for verification.
- Add new agricultural products.
- Upload product images.
- Update product prices and available quantities.
- Add harvest dates and product descriptions.
- View incoming customer orders.
- Accept or reject eligible orders.
- Update order preparation status.
- Monitor product inventory.
- View sales history and earnings reports.

### 3. Admin

Administrators can:

- Manage customer and farmer accounts.
- Review farmer verification requests.
- Approve or reject farmer applications.
- Monitor product listings.
- Manage product categories.
- Remove inappropriate or invalid listings.
- Monitor customer orders.
- Handle complaints and reports.
- View platform statistics.
- Monitor overall marketplace activities.

**Future Role:** Delivery Partner functionality may be introduced in a later development phase.

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React.js + Vite | User interface and application rendering |
| Styling | Tailwind CSS | Responsive UI design |
| Routing | React Router | Client-side navigation |
| API Communication | Axios | Frontend-backend communication |
| Backend | Node.js + Express.js | REST API and business logic |
| Database | PostgreSQL | Persistent data storage |
| ORM | Prisma | Database queries and schema management |
| Authentication | JWT | User authentication |
| Password Security | bcrypt | Secure password hashing |
| API Testing | Postman | API testing |
| Frontend Testing | Vitest | Component and unit testing |
| E2E Testing | Playwright | End-to-end testing |
| Version Control | Git & GitHub | Collaboration and source management |

**Rendering:** Client-Side Rendering (CSR)

**Architecture:** React Frontend → Express REST API → PostgreSQL Database

## Core Features

### 1. Home Page

The home page provides an overview of the marketplace.

Features:

- Hero section introducing FreshCart.
- Product categories.
- Featured agricultural products.
- Seasonal products.
- Best-selling products.
- Featured farmers.
- Search functionality.

### 2. Shop Page

Customers can explore all available agricultural products.

Features:

- Product listing.
- Search by product name.
- Category-based filtering.
- Price-range filtering.
- Sorting by price and popularity.
- Availability filtering.
- Product cards with images, prices, and farmer information.

### 3. Product Details

Customers can view complete information about a selected product.

Product information includes:

- Product name.
- Product images.
- Description.
- Category.
- Selling price.
- Available quantity.
- Unit of measurement (kg, piece, liter, etc.).
- Harvest date.
- Farmer name.
- Farm location.
- Product availability.

### 4. Farmer Verification

FreshCart includes a farmer verification process to improve marketplace reliability.

Workflow:

1. A user registers as a farmer.
2. The farmer submits farm-related information.
3. The application is sent to the administrator.
4. The administrator reviews the submitted information.
5. The administrator approves or rejects the application.
6. Approved farmers receive permission to publish products.

### 5. Product & Inventory Management

Farmers can manage their agricultural product listings.

Features:

- Add new products.
- Edit product information.
- Delete eligible product listings.
- Upload product images.
- Update selling prices.
- Update available stock.
- Set harvest dates.
- Monitor product availability.

### 6. Shopping Cart

Customers can manage products before placing an order.

Features:

- Add products to cart.
- Increase or decrease quantities.
- Remove products.
- View subtotal.
- Calculate delivery charges.
- View the total payable amount.

### 7. Order Management

Customers can place orders through the marketplace.

Features:

- Checkout process.
- Delivery address selection.
- Order summary.
- Cash on Delivery (COD).
- Order confirmation.
- Order history.
- Order status tracking.

For the initial version, checkout can be restricted to products from one farmer at a time to keep order management manageable.

### 8. Order Tracking

FreshCart provides a structured order status system.

Order workflow:

**Order Placed → Accepted by Farmer → Packed → Out for Delivery → Delivered**

Eligible orders may also be cancelled according to the order status and platform rules.

### 9. Customer Dashboard

Customers can:

- View and update their profiles.
- Manage delivery addresses.
- View previous orders.
- Track current orders.
- Manage shopping carts.
- View wishlist items.
- Submit product reviews.

### 10. Farmer Dashboard

Farmers can:

- View total listed products.
- Monitor available inventory.
- View incoming orders.
- Update order statuses.
- Manage product listings.
- View sales history.
- Monitor earnings.

### 11. Admin Dashboard

Administrators can:

- View total registered users.
- View registered farmers.
- Review pending farmer applications.
- Manage product categories.
- Monitor product listings.
- Monitor customer orders.
- View sales analytics.
- Handle complaints.

### 12. Product Freshness & Traceability

FreshCart provides useful information about the origin and freshness of agricultural products.

Each product listing can include:

- Harvest date.
- Farm location.
- Farmer information.
- Product availability.
- Product description.

This helps customers make more informed purchasing decisions.

---

## Authentication & Authorization

| Feature | Implementation |
|---|---|
| User Registration | Email and password |
| User Login | JWT authentication |
| Password Security | bcrypt hashing |
| Role-Based Access | Customer, Farmer, Admin |
| Protected Routes | Authentication middleware |
| Authorization | Role-based middleware |
| Session Handling | Secure token handling |
| Profile Management | User profile API |

### Authentication Workflow

1. A user submits registration information.
2. The backend validates the submitted data.
3. The password is hashed using bcrypt.
4. User information is stored in PostgreSQL.
5. During login, the backend verifies the credentials.
6. A JWT token is generated after successful authentication.
7. Protected API endpoints verify the token before granting access.

**Important:** A customer cannot modify another farmer's products, and a farmer cannot access administrative functions.

## Database Design

FreshCart uses PostgreSQL as its relational database management system.

The database is designed to maintain relationships between users, farmers, products, shopping carts, orders, and payments.

### Main Database Tables

| Table | Purpose |
|---|---|
| users | Stores customer, farmer, and admin account information |
| farmer_profiles | Stores farmer and farm-related information |
| categories | Stores agricultural product categories |
| products | Stores product details and prices |
| product_images | Stores product image references |
| addresses | Stores customer delivery addresses |
| carts | Stores customer shopping carts |
| cart_items | Stores products added to carts |
| orders | Stores customer order information |
| order_items | Stores individual products within orders |
| reviews | Stores product reviews and ratings |
| payments | Stores payment records |

### Main Relationships

- One user can have one farmer profile if registered as a farmer.
- One farmer can list many products.
- One category can contain many products.
- One user can have multiple delivery addresses.
- One user can have a shopping cart.
- One cart can contain multiple cart items.
- One user can place multiple orders.
- One order can contain multiple order items.
- One product can appear in multiple order items.
- One product can receive multiple reviews.
- One order can have an associated payment record.

**Database Design Considerations:**

- Use Primary Keys (PK) and Foreign Keys (FK).
- Maintain referential integrity.
- Avoid unnecessary data duplication.
- Store product name and unit-price snapshots in order_items so that old order records remain accurate even if product information changes.
- Use database transactions for order creation and inventory updates.

## CRUD Operations

| Entity | Create | Read | Update | Delete |
|---|:---:|:---:|:---:|:---:|
| User Profiles | ✓ | ✓ | ✓ | ✓ |
| Farmer Profiles | ✓ | ✓ | ✓ | ✓ |
| Categories | ✓ | ✓ | ✓ | ✓ |
| Product Listings | ✓ | ✓ | ✓ | ✓ |
| Product Images | ✓ | ✓ | ✓ | ✓ |
| Delivery Addresses | ✓ | ✓ | ✓ | ✓ |
| Shopping Carts | ✓ | ✓ | ✓ | ✓ |
| Cart Items | ✓ | ✓ | ✓ | ✓ |
| Orders | ✓ | ✓ | ✓ | — |
| Order Items | ✓ | ✓ | — | — |
| Reviews & Ratings | ✓ | ✓ | ✓ | ✓ |
| Payment Records | ✓ | ✓ | — | — |

Deletion permissions will depend on ownership, order history, and business rules. For example, an order with a completed transaction should not simply be deleted.

## API Endpoints

The backend provides RESTful API endpoints for communication between the frontend and backend.

### 1. Authentication & User Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | User login |
| POST | `/api/auth/logout` | User logout |
| GET | `/api/auth/me` | Get authenticated user |
| PUT | `/api/users/profile` | Update user profile |
| POST | `/api/auth/forgot-password` | Request password reset |
| POST | `/api/auth/reset-password` | Reset password |

### 2. Farmer Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/farmers/profile` | Create farmer profile |
| GET | `/api/farmers` | View farmers |
| GET | `/api/farmers/:id` | View farmer details |
| PUT | `/api/farmers/profile` | Update farmer profile |
| POST | `/api/farmers/verification` | Submit verification request |
| GET | `/api/farmers/my-status` | View verification status |

### 3. Product & Category Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/products` | Add a new product |
| GET | `/api/products` | Get all available products |
| GET | `/api/products/:id` | Get product details |
| PUT | `/api/products/:id` | Update product |
| DELETE | `/api/products/:id` | Delete product |
| GET | `/api/farmers/:id/products` | Get farmer's products |
| GET | `/api/categories` | Get all categories |
| POST | `/api/categories` | Create a category (Admin) |
| PUT | `/api/categories/:id` | Update a category (Admin) |
| DELETE | `/api/categories/:id` | Delete a category (Admin) |

### 4. Shopping Cart

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/cart/items` | Add product to cart |
| GET | `/api/cart` | View shopping cart |
| PUT | `/api/cart/items/:id` | Update cart item quantity |
| DELETE | `/api/cart/items/:id` | Remove cart item |
| DELETE | `/api/cart` | Clear shopping cart |

### 5. Order Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/orders` | Place a new order |
| GET | `/api/orders/my` | View customer orders |
| GET | `/api/orders/:id` | View order details |
| GET | `/api/farmer/orders` | View farmer orders |
| PATCH | `/api/orders/:id/status` | Update order status |
| PATCH | `/api/orders/:id/cancel` | Cancel an eligible order |
| GET | `/api/admin/orders` | View all orders (Admin) |

### 6. Payment Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/payments` | Create payment record |
| GET | `/api/payments/my` | View customer payment history |
| GET | `/api/payments/:id` | View payment details |
| GET | `/api/admin/payments` | View payment records (Admin) |

The initial release will support Cash on Delivery (COD). Online payment gateway integration can be added later.

### 7. Reviews & Ratings

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/reviews` | Submit a product review |
| GET | `/api/products/:id/reviews` | View product reviews |
| PUT | `/api/reviews/:id` | Update a review |
| DELETE | `/api/reviews/:id` | Delete a review |

### 8. Admin Management

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/admin/dashboard` | View admin dashboard |
| GET | `/api/admin/users` | View users |
| GET | `/api/admin/farmers/pending` | View pending farmer applications |
| PATCH | `/api/admin/farmers/:id/verify` | Approve or reject a farmer |
| GET | `/api/admin/products` | Monitor product listings |
| GET | `/api/admin/reports` | View complaints and reports |

---

## Inventory & Order Management

Inventory management is an important part of FreshCart.

When a customer places an order:

1. The backend checks whether the requested product is available.
2. The system validates the requested quantity.
3. The order and order items are created.
4. The product stock is updated.
5. The transaction is committed if all operations succeed.
6. If an operation fails, the transaction is rolled back.

This approach helps prevent incorrect stock updates and overselling.

### Order Status

| Status | Description |
|---|---|
| Order Placed | Customer successfully places an order |
| Accepted | Farmer accepts the order |
| Packed | Products are prepared for delivery |
| Out for Delivery | Order is on its way |
| Delivered | Customer receives the order |
| Cancelled | An eligible order is cancelled |

## Security & Data Integrity

FreshCart will implement the following security and database practices:

- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based authorization.
- Input validation on the backend.
- Protected API routes.
- Ownership checks for product and order operations.
- Secure database queries through Prisma.
- Database transactions for order processing.
- Stock validation before confirming orders.
- Proper error handling.
- Environment variables for sensitive configuration.

## Project Structure

```text
FreshCart/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── hooks/
│       ├── context/
│       ├── routes/
│       ├── utils/
│       ├── App.jsx
│       └── main.jsx
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── validators/
│   │   └── utils/
│   │
│   ├── prisma/
│   │   └── schema.prisma
│   │
│   ├── uploads/
│   └── server.js
│
├── docs/
│   ├── ERD.png
│   ├── Database-Schema.png
│   └── screenshots/
│       ├── home.jpg
│       ├── shop.jpg
│       ├── product-details.jpg
│       ├── cart.jpg
│       ├── customer-dashboard.jpg
│       ├── farmer-dashboard.jpg
│       └── admin-dashboard.jpg
│
├── .gitignore
└── README.md
```

## Installation & Setup

### Prerequisites

Install the following tools before starting:

- Node.js
- npm
- PostgreSQL
- Git
- Visual Studio Code

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd FreshCart
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 3. Backend Setup

Open another terminal:

```bash
cd backend
npm install
```

### 4. Environment Configuration

Create a `.env` file inside the backend directory.

```env
PORT=5000
DATABASE_URL="postgresql://username:password@localhost:5432/freshcart"
JWT_SECRET="your_secret_key"
```

Use your own local PostgreSQL username, password, and database configuration. Never upload real secrets to GitHub.

### 5. Database Setup

Create a PostgreSQL database named `freshcart`.

Then run:

```bash
npx prisma generate
npx prisma migrate dev --name init
```

### 6. Start the Backend

```bash
npm run dev
```

### 7. Run the Application

Start the frontend and backend in separate terminals.

The frontend communicates with the backend through REST API endpoints.

---

## Development Milestones

The project will be developed in the following phases.

| Milestone | Focus | Main Deliverables |
|---|---|---|
| 1 | Foundation & Database | Project setup, PostgreSQL, Prisma, database schema |
| 2 | Authentication & Farmer Management | Registration, login, roles, farmer verification |
| 3 | Product Management | Product CRUD, categories, image upload, inventory |
| 4 | Shopping & Orders | Cart, checkout, order creation, order history |
| 5 | Dashboards & Administration | Customer, farmer, and admin dashboards |
| 6 | Testing & Deployment | API testing, E2E testing, bug fixes, deployment |

Each milestone will be tested before moving to the next development phase.

## Future Enhancements

The following features can be added after completing the initial version:

### 1. Multi-Farmer Checkout

Allow customers to purchase products from multiple farmers in a single checkout process.

The system can automatically split the main order into separate farmer-specific orders.

### 2. Online Payment Integration

Integrate payment gateways such as SSLCommerz or another supported payment provider.

### 3. Delivery Partner System

Introduce a separate delivery partner role to manage assigned deliveries and delivery status.

### 4. Freshness Traceability

Introduce QR codes that allow customers to view product origin, farmer details, and harvest information.

### 5. Seasonal Fresh Baskets

Allow customers to subscribe to weekly or monthly seasonal agricultural product baskets.

### 6. Advanced Analytics

Provide farmers with detailed reports about sales, popular products, inventory, and earnings.

### 7. Notifications

Introduce email or in-app notifications for order updates, verification results, and important activities.

---

## Team

| Team Role | Roll No. |
|---|---|
| Team Lead | 724105101069 |
| Frontend Developer | 724105101067 |
| Backend Developer | 724105101055 |

## Conclusion

FreshCart aims to create a convenient and reliable agricultural marketplace that connects farmers directly with customers.

By combining product management, farmer verification, inventory control, order processing, and role-based dashboards, the platform provides a structured solution for agricultural e-commerce.

The project will be developed incrementally, starting with the essential marketplace features and gradually introducing more advanced functionality.

---

**FreshCart — Bringing Freshness Directly from Farms to Customers.**
