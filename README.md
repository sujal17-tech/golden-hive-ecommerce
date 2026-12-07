# 🍯 Golden Hive

**A full-stack artisan honey e-commerce platform** for raw honey, botanical infusions, honeycomb and beeswax goods.

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <b>Storefront</b><br><br>
      <img src="https://github.com/user-attachments/assets/4285710e-e019-4eca-bfef-148c691be8dc" alt="Storefront" width="100%">
    </td>
    <td align="center" width="50%">
      <b>Product Page</b><br><br>
      <img src="https://github.com/user-attachments/assets/991d281c-76f5-47cd-897b-a72ef408256c" alt="Product Page" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" width="50%" valign="top">
      <b>Cart</b><br><br>
      <img src="https://github.com/user-attachments/assets/2d72dcfc-c222-4c7d-b3d1-c4f5993ceee9" alt="Cart" width="60%">
    </td>
    <td align="center" width="50%" valign="top">
      <b>Admin Dashboard</b><br><br>
      <img src="https://github.com/user-attachments/assets/83ff2baa-ed25-4609-9f63-83f30f72d8d5" alt="Admin Dashboard" width="100%">
    </td>
  </tr>
</table>

## Features

**Customer**
- **Catalog (`/`)**: hero banner, category filters, live search, price and featured sorting
- **Product details (`/products/[slug]`)**: origin, weight, live stock, quantity selector and database-backed reviews
- **Cart drawer**: synced with `localStorage`, free-shipping progress bar (₹999 threshold), stock limits
- **Checkout (`/checkout`)**: guest or signed-in, with server-side price calculation
- **Authentication (`/login`)**: registration and sign-in with hashed passwords and JWT sessions
- **Order history (`/orders`)**: itemized receipts and fulfillment status

**Admin (`/admin`)**
- Sales and order statistics
- Add, delete and restock products
- Update order status: `PENDING` → `PROCESSING` → `SHIPPED` → `DELIVERED` (or `CANCELLED`)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19 |
| Language | TypeScript |
| Styling | Tailwind CSS, Lucide React |
| Database | SQLite (local), PostgreSQL (production) |
| ORM | Prisma |
| Auth | bcryptjs, jose (JWT) |

---

## Security & Data Integrity

- **Server-side pricing**: the client sends only `{ productId, quantity }`. Prices, stock and shipping are read and calculated on the server, so they cannot be tampered with.
- **Atomic checkout**: order creation and stock decrement run inside a single `prisma.$transaction()`, which prevents overselling.
- **Price snapshots**: `unitPriceCents` is stored on each `OrderItem`, so later price edits never change past receipts.
- **Password hashing**: bcrypt with 10 salt rounds.
- **Sessions**: HS256 JWT (7-day expiry) in an `httpOnly` cookie (`gh_session`).
- **Role-based access**: admin routes and APIs verify `session.role === "ADMIN"`.

---

## Project Structure

```text
├── prisma/
│   ├── schema.prisma        # User, Category, Product, Order, OrderItem, Review
│   └── seed.ts              # Sample users, categories, 8 products, reviews, 1 order
├── public/images/           # Product photography
└── src/
    ├── lib/                 # prisma.ts, auth.ts, format.ts
    ├── components/          # StoreProvider, Navbar, CartDrawer, ShopCatalog,
    │                        # ProductCard, ProductDetailClient, AdminDashboardClient
    └── app/
        ├── page.tsx                  # Storefront
        ├── login/  checkout/  orders/  admin/
        ├── products/[slug]/page.tsx  # Product detail
        └── api/
            ├── auth/        # register, login, logout, me
            ├── categories/
            ├── products/    # CRUD + reviews
            └── orders/      # create, list, update status
```

---

## Database Design

- `Category` 1 → N `Product`
- `User` 1 → N `Order` (optional, so guests can check out)
- `Order` 1 → N `OrderItem` N ← 1 `Product`
- `Product` 1 → N `Review`

---

## Getting Started

**Prerequisites:** Node.js 18+ and npm

```bash
# 1. Clone and install
git clone https://github.com/YOUR-USERNAME/golden-hive.git
cd golden-hive
npm install

# 2. Configure environment
cp .env.example .env

# 3. Set up the database
npx prisma generate
npx prisma db push
npm run db:seed

# 4. Run
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).
(`npm run open` also starts the server and opens your browser.)

### Environment Variables

| Variable | Description | Example |
|---|---|---|
| `DATABASE_URL` | Database connection string | `file:./dev.db` |
| `JWT_SECRET` | Secret used to sign sessions (use a long random value) | `openssl rand -base64 32` |

### Demo Accounts

| Role | Email | Password |
|---|---|---|
| Customer | `maya@goldenhive.test` | `Customer123!` |
| Admin | `admin@goldenhive.test` | `Admin123!` |

> These credentials are for local demos only. Do not use them in production.

---

## API Overview

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register`, `/login`, `/logout` | Public |
| GET | `/api/auth/me` | Signed in |
| GET | `/api/categories`, `/api/products` | Public |
| POST | `/api/products` | Admin |
| GET / PATCH / DELETE | `/api/products/[slug]` | GET public, others Admin |
| POST | `/api/products/[slug]/reviews` | Signed in |
| POST | `/api/orders` | Guest or user |
| GET | `/api/orders` | Signed in |
| PATCH | `/api/orders/[id]` | Admin |

---

## Deployment (Vercel + Neon/Supabase)

SQLite is for local development. Serverless hosts need a managed database.

1. Create a free PostgreSQL database on **Neon** or **Supabase**.
2. In `prisma/schema.prisma`, change `provider = "sqlite"` to `provider = "postgresql"`.
3. Push the code to GitHub and import the repo into **Vercel**.
4. Add `DATABASE_URL` and `JWT_SECRET` in Vercel Environment Variables.
5. Set the build command to:
   ```bash
   npx prisma generate && npx prisma db push && npm run build
   ```
6. Seed the production database once: `npx prisma db seed`

---

## Roadmap

- [ ] Online payments (Razorpay / Stripe)
- [ ] Email order confirmations
- [ ] Product image uploads
- [ ] Wishlist and discount codes

---

## License

Released under the [MIT License](LICENSE).
