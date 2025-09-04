# 4Keeps — Full Implementation Documentation & Foundation Flow

**Tech Stack:** TypeScript, Angular, Tailwind CSS, MongoDB

---

## 1. Project Overview

**Project name:** 4Keeps

**Type:** E‑commerce / Online store

**Short description:** 4Keeps is an online retail platform where users can browse, search, and purchase a catalog of varied items. The platform supports user accounts, product management, secure checkout, order tracking, inventory control, and an admin dashboard for store operations.

---

## 2. Problem Statement

Many small-to-medium sellers lack a streamlined, modern front-end storefront that is fast, mobile-friendly, and easy to maintain. They need a platform to present products, handle orders, keep inventory in sync, and provide analytics — all with an intuitive UI and strong performance.

**Key pain points to solve:**

* Slow or unintuitive shopping experiences on mobile.
* Poor inventory and order visibility for sellers.
* Fragmented checkout (no trust signals, no saved addresses/payments).
* Hard-to-update product catalogs.

---

## 3. Solution Overview

4Keeps is a single application (frontend + backend) made to be lightweight and maintainable.

**Capabilities:**

* Fast, responsive Angular frontend styled with Tailwind CSS.
* TypeScript across stack for type safety.
* MongoDB for flexible product models and order documents.
* RESTful API (TypeScript/Node.js) serving auth, catalog, cart, orders, admin operations.
* Integrations: payment gateway (Stripe/PayPal), image hosting (Cloudinary), optional analytics.

**Goals:**

* Launch an MVP within 4–8 weeks.
* Prioritize essential e‑commerce flows: browse, search, cart, checkout, order confirmation.
* Provide admin interfaces for product CRUD, order management, and basic reports.

---

## 4. Scope & Feature Set

**MVP features (Core):**

1. Product catalog (categories, tags, product detail pages)
2. Search + filtering (category, price, rating, availability)
3. User authentication & profile (email/password, optional OAuth)
4. Shopping cart persistency (guest + logged-in user)
5. Checkout & payments (Stripe integration for card payments)
6. Orders management (order status: pending, paid, shipped, delivered)
7. Admin dashboard (product CRUD, view orders, update statuses)
8. Responsive UI with accessible components

**Post-MVP / Nice-to-have:**

* Wishlist, saved carts
* Multi-warehouse / advanced inventory
* Discount codes & promotions
* Reviews & ratings
* Recommendation engine
* Email notifications and SMS alerts
* Multi-currency / localization

---

## 5. High-Level Architecture

**Component diagram (textual):**

* **Angular Frontend (client)**

  * UI Components, Services (API), State management (NgRx or RxJS services)
  * Hosts: Static site (Netlify, Vercel) or served by Node server
* **Backend API** (TypeScript + Node.js)

  * Auth (JWT / session), Product endpoints, Cart, Orders, Admin endpoints
  * Payment webhooks (Stripe)
* **Database**: MongoDB Atlas (or self-hosted MongoDB)
* **Storage**: Cloudinary / S3 for images
* **Third-party**: Stripe for payments, SendGrid for email notifications

**Notes:** Use HTTPS everywhere; store secrets in env variables; use connection pooling for DB.

---

## 6. Data Models (MongoDB)

Below are the main documents and example fields.

### 6.1 Product

```json
{
  "_id": "ObjectId",
  "title": "string",
  "slug": "string",
  "description": "string",
  "price": 1999,            // price in cents
  "currency": "PHP",
  "images": ["url1", "url2"],
  "category": "string",
  "tags": ["tag1","tag2"],
  "inventory": 42,
  "sku": "string",
  "attributes": { "color":"red","size":"M" },
  "isActive": true,
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

### 6.2 User

```json
{
  "_id": "ObjectId",
  "email": "string",
  "passwordHash": "string",
  "name": {"first":"string","last":"string"},
  "addresses": [{"label":"Home","line1":"","city":"","postal":"","phone":""}],
  "role": "customer|admin",
  "createdAt": "Date"
}
```

### 6.3 Cart (optional, can be embedded in user or separate collection)

```json
{
  "_id": "ObjectId",
  "userId": "ObjectId|null",
  "items": [{"productId":"ObjectId","qty":2,"priceAt":"1999"}],
  "updatedAt":"Date"
}
```

### 6.4 Order

```json
{
  "_id":"ObjectId",
  "userId":"ObjectId|null",
  "items":[{"productId":"ObjectId","qty":2,"price":1999}],
  "total": 3998,
  "currency":"PHP",
  "shippingAddress":{...},
  "billingAddress":{...},
  "status":"pending|paid|shipped|delivered|cancelled",
  "paymentInfo":{ "provider":"stripe","chargeId":"ch_..." },
  "createdAt":"Date"
}
```

---

## 7. REST API Design (examples)

**Auth**

* `POST /api/auth/register` — body: {email, password, name}
* `POST /api/auth/login` — returns JWT
* `POST /api/auth/forgot-password`

**Products**

* `GET /api/products` — query params: ?q=\&category=\&min=\&max=\&page=\&limit=
* `GET /api/products/:slug`
* `POST /api/products` — Admin (create)
* `PUT /api/products/:id` — Admin (update)
* `DELETE /api/products/:id` — Admin

**Cart**

* `GET /api/cart` — get current user's cart
* `POST /api/cart` — add item
* `PUT /api/cart` — update qty
* `DELETE /api/cart/:itemId` — remove

**Checkout & Orders**

* `POST /api/checkout` — create PaymentIntent (Stripe) & create provisional order
* `POST /api/webhooks/stripe` — webhook handler for payment events
* `GET /api/orders` — user orders or admin orders
* `GET /api/orders/:id`
* `PUT /api/orders/:id/status` — admin update

**Admin**

* `GET /api/admin/metrics` — orders today, sales, stock alerts

**Notes:**

* Use pagination for product list.
* Use input validation on all endpoints (e.g. `class-validator` or Joi).

---

## 8. Frontend (Angular) Structure

**Project layout (suggested):**

```
src/
  app/
    core/            // auth service, interceptors, app-wide models
    shared/          // shared components, pipes, directives
    features/
      products/      // product-list, product-card, product-detail
      cart/          // cart component, cart service
      checkout/      // checkout form, payment component
      user/          // profile, orders
      admin/         // admin dashboard
    pages/           // home, about, contact
    app.module.ts
    app-routing.module.ts
```

**Key frontend pieces:**

* **Services:** ProductService, AuthService, CartService, OrderService
* **Interceptors:** Attach JWT to API calls, handle 401s
* **State:** Lightweight — store cart in localStorage + server sync. Optionally use NgRx for complex state.
* **Forms & Validation:** Reactive forms for checkout and product forms.
* **Styling:** Tailwind utility classes; design tokens in `tailwind.config.js` for colors, spacing, and dark mode.

---

## 9. UI / UX Flow (Foundation Flow)

### User journeys

**Guest browse to purchase**

1. Landing page → category page → product list
2. Product detail → Add to cart
3. Cart → proceed to checkout
4. Checkout (enter shipping & payment) → payment success → order confirmation page

**Registered user**

1. Login / Signup
2. Use saved address and payment (if stored) → faster checkout
3. Order history in profile

**Admin**

1. Login to admin dashboard
2. Add / edit products, view orders, search customers

### Page wireframes (text)

* **Home:** hero banner, featured categories, top-selling products, promotional strip.
* **Category:** filters (left on desktop, collapsible on mobile), product grid with product cards.
* **Product card:** thumbnail, title, price, quick-add button.
* **Product detail:** gallery, price, attributes (size, color), inventory, add-to-cart, recommended products.
* **Cart drawer/page:** list of items, subtotal, shipping estimator, checkout CTA.
* **Checkout page:** address form, shipping method (if any), payment method, review & place order.
* **Order confirmation:** order number, summary, tracking (if available), email confirmation note.

---

## 10. Authentication & Security

* Use JWT tokens signed with a strong secret (rotate periodically). Set expiration and refresh tokens if needed.
* Hash passwords with bcrypt (minimum 12 rounds recommended) or Argon2.
* Rate-limit auth endpoints and enable brute-force protections.
* Validate & sanitize all input to avoid injection attacks even with MongoDB.
* Use HTTPS, secure cookies, CORS whitelist for front-end origin.
* For file uploads (images), upload directly from client to Cloudinary/S3 to avoid sending images through your app server.

---

## 11. Payments & Checkout

**Suggested approach:**

* Use Stripe Checkout or Payment Intents. Payment flow:

  1. Frontend calls `POST /api/checkout` with cart & shipping.
  2. Backend creates a Stripe PaymentIntent and an Order document with status `pending`.
  3. Return client secret to frontend; confirm payment on client.
  4. Use Stripe webhooks to listen to `payment_intent.succeeded` and set order status to `paid`.

**Security:** do not trust client price—recompute totals server-side before creating PaymentIntent.

---

## 12. Image & Media Handling

* Use Cloudinary or S3 for hosting.
* Keep only references (URLs) in MongoDB.
* Generate multiple sizes, lazy-load images, and use `loading="lazy"` in `<img>`.

---

## 13. Inventory & Order Consistency

* Use optimistic decrement or transactional patterns when possible.
* On order creation, check inventory and reserve items (reduce inventory or mark reserved). If payment fails, release reservation.
* For high concurrency, consider MongoDB transactions with replica set.

---

## 14. Admin Dashboard

**Core features:**

* Product CRUD with image uploads
* Order list with searchable filters and status update controls
* Inventory alerts (low stock)
* Basic sales metrics (today, last 7 days, top sellers)

**Implementation tips:**

* Protect admin routes with role-based access control.
* Use server-side pagination for orders.

---

## 15. Testing Strategy

**Unit tests**: Services, utility functions, components (Jest/Karma + Jasmine for Angular)

**Integration tests**: API endpoints (Supertest)

**E2E tests**: Cypress for critical flows (login, add-to-cart, checkout)

**CI**: Run tests on each PR and block merges on failing tests.

---

## 16. Observability & Monitoring

* Use logging (winston/pino) on backend with structured logs.
* Integrate Sentry for error monitoring.
* Basic analytics with Google Analytics / Plausible.
* Health endpoint for monitoring uptime.

---

## 17. Deployment

**Backend**: Host on Node-friendly platform (Render, DigitalOcean App Platform, Heroku-like) or containerize and deploy to AWS ECS/EKS.

**Database**: MongoDB Atlas (managed), with nightly backups enabled.

**Frontend**: Deploy static Angular build to Vercel / Netlify / Cloudflare Pages or served from the backend.

**CI/CD**: GitHub Actions pipeline to run tests and deploy on push to `main`.

---

## 18. Roadmap & Milestones (suggested)

**Week 1–2 (Setup & MVP design)**

* Project scaffolding (frontend + backend)
* Tailwind config, design tokens
* Data models & DB setup

**Week 3–4 (Core features)**

* Product listing & product detail
* User auth and profile
* Cart functionality

**Week 5 (Checkout & payments)**

* Payment integration (Stripe)
* Order creation & webhooks

**Week 6–7 (Admin & polish)**

* Admin dashboard
* Testing & bug fixes
* Deployment and monitoring

**Post-launch**: Feedback-driven features: reviews, discounts, recommendations.

---

## 19. Epics / Example Issue Breakdown

**Epic: Product Catalog**

* Create product schema
* Product listing API
* Product list component
* Product detail page
* Image upload flow

**Epic: Checkout**

* Cart API & frontend
* Checkout form
* Stripe integration & webhooks
* Order confirmation emails

**Epic: Admin**

* Admin authentication
* Product CRUD pages
* Order management

---

## 20. Non-functional Requirements

* Performance: P95 page load under 1s on cached pages; product list paginated.
* Reliability: 99.5% uptime SLO for core flows.
* Accessibility: WCAG AA guidelines for key pages.
* Localization: Pluggable i18n (Angular i18n or ngx-translate)

---

## 21. Developer Notes & Conventions

* Use TypeScript strict mode.
* Keep API versioned: `/api/v1/...`.
* Environment variables: `NODE_ENV`, `DB_URI`, `JWT_SECRET`, `STRIPE_SECRET`, `CLOUDINARY_*`.
* Use linting (ESLint + Prettier) and commit hooks (husky) to keep code quality.

---

## 22. Example Code Snippets

**Express-like Product GET (TypeScript)**

```ts
// GET /api/products
app.get('/api/products', async (req, res) => {
  const { q, category, page = 1, limit = 20 } = req.query;
  const filter: any = { isActive: true };
  if (category) filter.category = category;
  if (q) filter.$text = { $search: q };
  const products = await db.collection('products')
    .find(filter)
    .skip((+page - 1) * +limit)
    .limit(+limit)
    .toArray();
  res.json(products);
});
```

**Angular ProductService (TypeScript)**

```ts
@Injectable({ providedIn: 'root'})
export class ProductService {
  constructor(private http: HttpClient) {}
  list(params: any) { return this.http.get('/api/products', { params }); }
  get(slug: string) { return this.http.get(`/api/products/${slug}`); }
}
```

---

## 23. Accessibility & UX details

* Provide keyboard-accessible components.
* Use semantic HTML (nav, main, header, footer).
* Use ARIA attributes for dynamic elements like modals and drawers.
* Ensure color contrast in `tailwind.config` color palette.

---

## 24. Final Notes & Recommendations

* Start with a small, testable MVP; shipping small features frequently helps gather real user feedback.
* Use managed services (MongoDB Atlas, Cloudinary, Stripe) to reduce operational overhead.
* Consider implementing feature flags for risky launches.

---

If you want, I can now:

* Generate a prioritized backlog (user stories + estimates).
* Produce detailed API contract (OpenAPI/Swagger) for the endpoints above.
* Create Angular component templates (HTML + TS) for the main pages.

Tell me which follow-up you'd like and I’ll add it directly to this doc.
