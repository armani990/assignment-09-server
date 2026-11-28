# PizzaHub — Server

This repository contains the Express API for PizzaHub. It handles menu items, customer orders, user profile data, role-protected dashboard requests, and vendor Premium subscriptions.

The API uses MongoDB for application data and Better Auth JWTs to verify authenticated requests from the client.

## Project Links

- **Client repository:** https://github.com/armani990/assignment-09
- **Server repository:** https://github.com/armani990/assignment-09-server
- **Live API:** https://assignment-09-server-iota.vercel.app

## Main Responsibilities

- Serve approved menu items to the public client.
- Handle vendor menu creation and management.
- Handle customer order requests and order status changes.
- Enforce customer, vendor, and admin permissions on protected routes.
- Provide dashboard data for each role.
- Create Stripe Checkout sessions for vendor Premium subscriptions.
- Process Stripe webhook events before activating or changing Premium access.
- Store subscription transactions and processed webhook event IDs.

## Tech Stack

- Node.js
- Express 5
- JavaScript (ES modules)
- MongoDB Node.js driver
- Better Auth JWT verification with `jose`
- Stripe
- CORS
- dotenv

## API Overview

All protected endpoints require a valid Better Auth JWT. Role-specific endpoints also check the user's role on the server.

### General and Public

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Check whether the API is running |
| `GET` | `/menu-items` | Get approved menu items; supports search, category, location, and price sorting |
| `GET` | `/menu-items/featured` | Get featured approved menu items |
| `GET` | `/menu-items/:id` | Get one approved menu item |

### Profile

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/profile` | Get the authenticated user's profile |
| `PATCH` | `/profile/business-name` | Update a vendor's business name |

### Vendor

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/menu-items` | Create a menu item |
| `GET` | `/vendor/menu-items` | Get the vendor's own menu items |
| `PUT` | `/vendor/menu-items/:id` | Update an owned menu item |
| `DELETE` | `/vendor/menu-items/:id` | Delete an owned menu item |
| `PATCH` | `/vendor/menu-items/:id/availability` | Activate or deactivate an eligible menu item |
| `GET` | `/vendor/orders` | Get orders for the vendor |
| `PATCH` | `/vendor/orders/:id/status` | Accept or reject a pending order |
| `POST` | `/vendor/subscription/checkout` | Create a Premium subscription Checkout session |
| `POST` | `/vendor/subscription/verify` | Check the result of a subscription checkout |
| `POST` | `/vendor/subscription/cancel` | Schedule cancellation of a Premium subscription |

### Customer

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/orders` | Place an order |
| `GET` | `/customer/orders` | Get the customer's orders |
| `PATCH` | `/customer/orders/:id/cancel` | Cancel a pending order |

### Admin

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/admin/dashboard/stats` | Get dashboard statistics and recent orders |
| `GET` | `/admin/users` | Get users; supports role filtering and name/email search |
| `GET` | `/admin/menu-items` | Get submitted menu items |
| `PATCH` | `/admin/menu-items/:id/status` | Approve or reject a menu item |
| `DELETE` | `/admin/menu-items/:id` | Delete a menu item |
| `GET` | `/admin/transactions` | View vendor subscription transactions |

### Stripe Webhook

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/webhook/stripe` | Receive and verify Stripe webhook events |

The webhook route uses the raw request body for Stripe signature verification. Keep it registered before the JSON body parser.

## Challenge Implementation Notes

### 1. Advanced Search and Sorting

Menu filtering and sorting are handled on the Express backend through query parameters.

Supported query parameters:

- `search`: Search menu items by name.
- `category`: Filter menu items by category.
- `location`: Filter menu items by location.
- `sort=price_asc`: Sort menu items by price in ascending order.
- `sort=price_desc`: Sort menu items by price in descending order.

These filters are applied in the `/menu-items` endpoint using MongoDB queries.

The search and location values are escaped before being used in regular expressions. Invalid sorting options are rejected by the API.

### 2. JWT / Token Verification

The backend uses Better Auth JWT tokens for authentication.

- The client sends the JWT through the Authorization header as a Bearer token.
- The Express `verifyToken` middleware verifies the token using Better Auth's JWKS endpoint.
- The token issuer and audience are checked against the configured Better Auth URL.
- Missing, invalid, or expired tokens are rejected.
- The authenticated user is retrieved from MongoDB.
- The `requireRole` middleware checks whether the user has permission to access a protected endpoint.

This ensures that authentication and role-based authorization are enforced on the server rather than relying only on frontend restrictions.

### 3. Vendor Subscription Verification

Vendor Premium subscriptions are handled through Stripe Checkout.

- The backend creates subscription Checkout sessions.
- Stripe webhook signatures are verified before processing events.
- Subscription ownership, plan metadata, billing status, and monthly price are checked.
- Successful subscription events update the vendor's Premium status.
- Processed webhook event IDs are stored to prevent duplicate event processing.
- Subscription updates and cancellations are handled through webhook events.

The client success redirect alone does not activate Premium access.

## Run Locally

### Requirements

- Node.js and npm
- MongoDB Atlas database and database user
- The PizzaHub client running locally for the full application
- Stripe account and Stripe CLI for local subscription webhook testing

### 1. Clone the repository

```bash
git clone https://github.com/armani990/assignment-09-server.git
cd assignment-09-server
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create the environment file

Create a `.env` file in the server project root:

```env
PORT=5000

DB_USER=your_mongodb_database_username
DB_PASSWORD=your_mongodb_database_password

BETTER_AUTH_URL=http://localhost:3000
CLIENT_URL=http://localhost:3000

STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_signing_secret
```

Use the MongoDB database credentials configured for the cluster in the server's connection settings.

`BETTER_AUTH_URL` must point to the Next.js application that serves the Better Auth JWKS endpoint.

`CLIENT_URL` is used for Stripe Checkout success and cancellation redirects.

Never commit `.env` or real credentials to GitHub.

### 4. Start the API

```bash
node index.js
```

The API runs on `http://localhost:5000` unless another port is set through `PORT`.

## Testing Stripe Webhooks Locally

Start the server, then run Stripe CLI in a separate terminal:

```bash
stripe listen --all-snapshot --forward-to localhost:5000/webhook/stripe
```

Copy the webhook signing secret printed by Stripe CLI into `STRIPE_WEBHOOK_SECRET` in the server `.env` file, then restart the server.

Use Stripe test mode credentials when testing payments. Premium status is not granted by the client success redirect; the server waits for a verified webhook event.

## Subscription Plan

- **Free:** Up to three active menu items.
- **Premium:** $9.99 USD per month, with unlimited active menu items, a Premium badge, and featured menu placement.

Stripe is used for vendor subscriptions. Customer pizza orders are submitted as order requests and do not use Stripe Checkout.

## Database Collections

The server uses these MongoDB collections:

- `user` — Better Auth user and vendor profile data.
- `menuItems` — Vendor menu items and approval/availability status.
- `orders` — Customer order requests and their statuses.
- `transactions` — Vendor subscription payment records.
- `webhookEvents` — Processed Stripe webhook event IDs.

## Important Notes

- Protected routes verify the JWT and check the required role on the server.
- Vendors can only manage their own menu items and orders.
- Customers can only access and cancel their own eligible orders.
- Only approved menu items are returned by the public menu endpoints.
- Premium subscription state is updated through verified Stripe webhook processing.
- Admin accounts should be assigned securely and must not be created through public registration.
- The API is deployed on Vercel and is used by the live PizzaHub client.