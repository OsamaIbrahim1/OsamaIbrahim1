<h1 align="center">Osama Ibrahim</h1>
<p align="center"><b>Backend / Full-Stack Developer · Node.js · NestJS · TypeScript</b><br>Giza, Egypt · open to remote and relocation (Gulf, Europe, US, Canada)</p>

<p align="center">
  <a href="https://www.linkedin.com/in/osama-ibrahim-3766b0226"><img src="https://img.shields.io/badge/LinkedIn-osama--ibrahim-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:osamaibrah1010@gmail.com"><img src="https://img.shields.io/badge/Email-osamaibrah1010%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
</p>

## About me

I build backend systems that handle the hard parts of real products: payments, stock, bookings that must never overlap, authentication and background jobs. I graduated from the Faculty of Computers and Information, Menofia University (2024), and I am looking for a backend or full-stack role.

One of my apps is live on Google Play with **50K+ downloads**: [Moqataa](https://play.google.com/store/apps/details?id=com.akram.scanner.free). I wrote its REST API and its admin dashboard.

## What I build with

| Area | Tools |
|---|---|
| Languages | TypeScript, JavaScript, Python, SQL |
| Backend | Node.js, NestJS, Express, REST APIs, JWT, Swagger / OpenAPI, BullMQ, Socket.io |
| Frontend | React, Next.js, Tailwind CSS |
| Databases | PostgreSQL, MySQL, MongoDB, Redis, Prisma, Sequelize, Mongoose |
| Quality and DevOps | Jest, Vitest, Supertest, Playwright, Docker, GitHub Actions |
| Payments | Stripe, Paymob |

## Projects

Each repository has a README with screenshots, run instructions and the design decisions behind it. Every one has automated tests and a CI pipeline.

### [Moqataa](https://github.com/OsamaIbrahim1/moqataa-app): API and admin dashboard
`NestJS` `MySQL` `Sequelize` `Next.js` `Docker`

Backend of an Arabic Android app (50K+ downloads) that tells users whether a product belongs to a boycotted company.
- Secure API: JWT with role guards, invite-only admin sign-up, login lockout (429 + `Retry-After`), rate limiting, validation, environment checks at start-up.
- Next.js admin dashboard for products, reports, company and country codes and donations, with charts, dark mode and pagination.
- 15 unit tests, 18 end-to-end API tests against MySQL, Playwright tests for the dashboard, Swagger docs, Docker setup and CI.

### [BookIt](https://github.com/OsamaIbrahim1/Book-It): booking marketplace
`NestJS 11` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Stripe` `Next.js`

Customers book time slots with service providers and pay online.
- **No double bookings**, on three layers: slots must match the generated schedule, a row lock per provider inside a transaction, and a PostgreSQL exclusion constraint as the last line of defense. An end-to-end test fires 10 simultaneous requests for one slot and expects exactly one booking.
- **Idempotent Stripe webhook**: signature checked on the raw body, event ids stored and handled in one transaction, late payments refunded automatically.
- Time zones handled per provider (daylight saving covered by tests), unpaid holds expire through BullMQ jobs, refresh tokens rotate with reuse detection.

### [Noon-style store](https://github.com/OsamaIbrahim1/noon-ecommerce): marketplace
`Node.js` `Express` `MongoDB` `Redis` `React` `Stripe` `Paymob`

Catalogue, cart, coupons, orders, reviews and an admin dashboard.
- Atomic stock reservation, so two customers cannot buy the last item; stock is released if the order fails.
- Stripe webhook with signature verification and idempotent orders; Paymob callback verified with HMAC and an amount check.
- Admin dashboard with revenue and order stats, coupons, users and catalog management; OpenAPI docs, integration tests and CI.

### [Forever](https://github.com/OsamaIbrahim1/store-ecommerce): clothing store with admin panel
`MERN` `Stripe` `Tailwind CSS` `Vite`

Storefront, admin panel and API.
- Server-side search, filters and pagination kept in the URL; reviews only from customers whose order was delivered.
- Atomic stock reservation, Stripe checkout, password reset, wishlist, dark mode.
- Swagger docs at `/docs`, unit tests, a Playwright browser test suite and CI.

## Next

Two projects I am planning next, not built yet:
- **DocMind**: an AI assistant that answers questions over uploaded documents.
- **SyncBoard**: a real-time collaborative board.

## How I work

- I write tests for the risky parts first (money, concurrency, permissions) and run them in CI.
- I document every API with Swagger and every repository with a README that lets a stranger run it in minutes.
- I treat security as part of the feature: validated input, hashed secrets, rate limits, audited dependencies.
