<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,100:14b8a6&height=180&section=header&text=Osama%20Ibrahim&fontColor=ffffff&fontSize=48&fontAlignY=38&desc=Backend%20%2F%20Full-Stack%20Developer&descAlignY=60&descSize=18" alt="Osama Ibrahim">

<a href="https://github.com/OsamaIbrahim1">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=900&color=14B8A6&center=true&vCenter=true&width=700&lines=Node.js+%C2%B7+NestJS+%C2%B7+TypeScript;REST+APIs+that+handle+money%2C+stock+and+concurrency;Built+the+API+of+a+Google+Play+app+with+50K%2B+downloads;Cairo%2C+Egypt+%C2%B7+open+to+remote+and+relocation" alt="Typing animation">
</a>

<br>

*Secure, well-tested APIs · Payments · Background jobs · Clean documentation*

**[CV](./Osama_Ibrahim_CV.pdf)** · **[LinkedIn](https://www.linkedin.com/in/osama-ibrahim-3766b0226)** · **[Email](mailto:osamaibrah1010@gmail.com)** · **[Live demo](https://moqataa.barakasoft.tech)** · **[Google Play](https://play.google.com/store/apps/details?id=com.akram.scanner.free)**

`Open to opportunities` · `Backend / Full-Stack` · `Node.js · NestJS · React · Next.js`

</div>

## 👋 About

I build backend systems that deal with the hard parts of real products: **payments, stock, bookings that must never overlap, authentication and background jobs**.

I graduated from the Faculty of Computers and Information, Menofia University (2024). I wrote the REST API of **Moqataa**, an Android app with **50K+ downloads on Google Play**, and later rebuilt it with an admin dashboard, tests and CI.

> I write tests first for the risky parts (money, concurrency, permissions), run them in CI, and document every API and repository so a stranger can run it in minutes.

## ✨ At a glance

| 📱 **50K+** | 🧩 **4** | 🗄️ **3** | 💳 **2** |
|:---:|:---:|:---:|:---:|
| downloads on Google Play | full projects with API, UI, tests and CI | databases: MySQL, PostgreSQL, MongoDB | payment gateways: Stripe, Paymob |

## 🧠 Problems I solved

| Problem | How I solved it | Where |
|---|---|---|
| Two customers book the same slot at the same time | Row lock per provider inside a transaction, plus a PostgreSQL exclusion constraint. A test fires **10 simultaneous requests** for one slot and expects exactly one booking. | [Book-It](https://github.com/OsamaIbrahim1/Book-It) |
| Stripe sends the same webhook twice, or a payment arrives late | Signature checked on the raw body, event ids stored in the same transaction, late payments refunded automatically. | [Book-It](https://github.com/OsamaIbrahim1/Book-It) |
| Two customers buy the last item | Atomic stock reservation, released if the order fails. Paymob callbacks verified with HMAC and an amount check. | [noon-store](https://github.com/OsamaIbrahim1/noon-store) |
| An admin dashboard that is open to the internet | Invite-only sign-up, JWT role guards, login lockout (`429` + `Retry-After`), rate limiting, and a **read-only demo role** (`403` on every write). | [moqataa-app](https://github.com/OsamaIbrahim1/moqataa-app) |

## 🚀 Featured projects

### Moqataa: API and admin dashboard
> *Backend of an Arabic Android app (50K+ downloads) that tells users whether a product belongs to a boycotted company.*

`NestJS` `MySQL` `Sequelize` `Next.js` `Docker`

- Original REST API built in 2023 and used by the live app; rebuilt in 2026 with role guards, validation and Swagger docs.
- Next.js admin dashboard with charts, dark mode and pagination, plus a read-only demo account.
- 24 unit tests, 21 end-to-end API tests on MySQL, Playwright tests for the dashboard, GitHub Actions CI.

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/moqataa-app/main/docs/screenshots/overview-light.png" alt="Dashboard overview" width="420"></td>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/moqataa-app/main/docs/screenshots/swagger.png" alt="Swagger docs" width="420"></td>
  </tr>
</table>

[![Repo](https://img.shields.io/badge/GitHub-moqataa--app-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/moqataa-app)
[![Live demo](https://img.shields.io/badge/Live_demo-dashboard-14b8a6?style=flat-square)](https://moqataa.barakasoft.tech)
[![API docs](https://img.shields.io/badge/API-Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)](https://moqataa.barakasoft.tech/api/docs)
[![Google Play](https://img.shields.io/badge/Google_Play-Live-34A853?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.akram.scanner.free)

### Book-It: booking marketplace
> *Customers book time slots with service providers and pay online. Double bookings are impossible by design.*

`NestJS 11` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Stripe` `Next.js`

- **Three layers against double booking:** schedule match, row lock, PostgreSQL exclusion constraint.
- **Idempotent Stripe webhook** and BullMQ jobs that expire unpaid holds.
- Provider time zones (daylight saving covered by tests), rotating refresh tokens with reuse detection.

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/Book-It/main/docs/search.png" alt="Search" width="280"></td>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/Book-It/main/docs/slots.png" alt="Free slots" width="280"></td>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/Book-It/main/docs/checkout.png" alt="Checkout" width="280"></td>
  </tr>
</table>

[![Repo](https://img.shields.io/badge/GitHub-Book--It-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/Book-It)

### noon-store: marketplace
> *Catalogue, cart, coupons, orders, reviews and an admin dashboard, paid with Stripe or Paymob.*

`Node.js` `Express` `MongoDB` `Redis` `React` `Redux Toolkit` `Stripe` `Paymob`

- Atomic stock reservation; Stripe webhook with signature check and idempotent orders; Paymob callback verified with HMAC.
- React storefront and an admin dashboard (revenue, orders, coupons, users, catalog).
- OpenAPI docs, integration tests, Playwright browser tests and CI.

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/noon-store/main/docs/screenshots/home-light.png" alt="Storefront" width="280"></td>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/noon-store/main/docs/screenshots/checkout.png" alt="Checkout" width="280"></td>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/noon-store/main/docs/screenshots/admin-overview.png" alt="Admin overview" width="280"></td>
  </tr>
</table>

[![Repo](https://img.shields.io/badge/GitHub-noon--store-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/noon-store)

### store-ecommerce: clothing store with admin panel
> *Storefront, admin panel and API for an online clothing shop.*

`React` `Vite` `Tailwind CSS` `Node.js` `MongoDB` `Stripe`

- Server-side search, filters and pagination kept in the URL; reviews only from customers whose order was delivered.
- Atomic stock reservation, Stripe checkout, password reset, wishlist and dark mode.
- Swagger docs, unit tests, a Playwright browser suite and CI.

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/store-ecommerce/main/docs/screenshots/home.png" alt="Home" width="280"></td>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/store-ecommerce/main/docs/screenshots/collection.png" alt="Collection" width="280"></td>
    <td><img src="https://raw.githubusercontent.com/OsamaIbrahim1/store-ecommerce/main/docs/screenshots/admin-dashboard.png" alt="Admin dashboard" width="280"></td>
  </tr>
</table>

[![Repo](https://img.shields.io/badge/GitHub-store--ecommerce-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/store-ecommerce)

## 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,express,react,nextjs,tailwind&perline=8" alt="Languages and frameworks"><br>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,prisma,docker,githubactions,jest&perline=8" alt="Data and tooling"><br>
  <img src="https://skillicons.dev/icons?i=py,vite,git,postman,linux&perline=8" alt="More">
</p>

| | |
|---|---|
| **Backend** | NestJS, Express, REST, JWT, Passport, Swagger / OpenAPI, BullMQ |
| **Data** | PostgreSQL (Prisma), MySQL (Sequelize), MongoDB (Mongoose), Redis |
| **Frontend** | React, Redux Toolkit, Next.js, Tailwind CSS, Vite |
| **Quality** | Jest, Vitest, Supertest, Playwright, GitHub Actions, Docker, Sentry |
| **Payments** | Stripe, Paymob |

## 💼 Experience

**Backend Developer, Moqataa** (Android app, 50K+ downloads on Google Play) · Nov 2023
Built the REST API (NestJS, MySQL) for authentication, products, reports, company and country codes, donations and admin management.

## 🔭 What's next

| Project | Idea | Status |
|---|---|---|
| **Real-time chat in Book-It** | Customer and provider messaging with Socket.io | Planned |
| **DocMind** | An AI assistant that answers questions over uploaded documents | Planned |
| **SyncBoard** | A real-time collaborative board | Planned |
| **Deployment** | Putting every project online with CI/CD | In progress |

## 📊 GitHub stats

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=OsamaIbrahim1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub stats">
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=OsamaIbrahim1&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top languages">
</p>

## 🎓 Education and certificates

- Bachelor of Computers and Information, Menofia University (2020 - 2024), graduation project grade A+
- React, ITI (2022) · Node.js, Route Academy (2023) · Node.js, Maximilian Schwarzmüller on Udemy (2023)

## 📫 Let's build something real

I am looking for a **backend or full-stack role**, remote or on-site, in Egypt, the Gulf, Europe, the US or Canada.

**Email:** [osamaibrah1010@gmail.com](mailto:osamaibrah1010@gmail.com) · **LinkedIn:** [osama-ibrahim](https://www.linkedin.com/in/osama-ibrahim-3766b0226) · **Location:** Cairo, Egypt

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,100:0f766e&height=110&section=footer" alt="">
