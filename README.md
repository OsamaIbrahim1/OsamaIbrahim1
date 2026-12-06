<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,100:14b8a6&height=170&section=header&text=Osama%20Ibrahim&fontColor=ffffff&fontSize=46&fontAlignY=38&desc=Backend%20%2F%20Full-Stack%20Developer&descAlignY=60&descSize=18" alt="Osama Ibrahim">

<a href="https://github.com/OsamaIbrahim1">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=14B8A6&center=true&vCenter=true&width=640&lines=Node.js+%C2%B7+NestJS+%C2%B7+TypeScript;REST+APIs+that+handle+money+and+concurrency;Giza%2C+Egypt+%C2%B7+open+to+remote+and+relocation" alt="Typing animation">
</a>

<br>

`Open to opportunities` · `Backend / Full-Stack` · `Node.js · NestJS · React · Next.js`

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Osama_Ibrahim-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/osama-ibrahim-3766b0226)
[![Email](https://img.shields.io/badge/Email-Contact_me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:osamaibrah1010@gmail.com)
[![Google Play](https://img.shields.io/badge/Google_Play-Moqataa_50K%2B-34A853?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.akram.scanner.free)

</div>

## 👋 About

I build backend systems that deal with the hard parts of real products: **payments, stock, bookings that must never overlap, authentication and background jobs**.

I graduated from the Faculty of Computers and Information, Menofia University (2024). One of my apps is live on Google Play with **50K+ downloads**, and I wrote both its REST API and its admin dashboard.

> I write tests first for the risky parts (money, concurrency, permissions), run them in CI, and document every API and repository so a stranger can run it in minutes.

## ✨ At a glance

| 📱 **50K+** | 🧩 **4** | ✅ **4** | 🗄️ **3** |
|:---:|:---:|:---:|:---:|
| downloads on Google Play | full projects with API and UI | repositories with green CI | databases in use: MySQL, PostgreSQL, MongoDB |

## 🛠️ Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,nodejs,nestjs,express,react,nextjs,tailwind&perline=8" alt="Languages and frameworks"><br>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis,prisma,docker,githubactions,jest&perline=8" alt="Data and tooling"><br>
  <img src="https://skillicons.dev/icons?i=py,vite,vercel,git,postman,linux&perline=8" alt="More">
</p>

| | |
|---|---|
| **Backend** | NestJS, Express, REST, JWT, Swagger / OpenAPI, BullMQ, Socket.io |
| **Data** | PostgreSQL (Prisma), MySQL (Sequelize), MongoDB (Mongoose), Redis |
| **Frontend** | React, Next.js, Tailwind CSS, Vite |
| **Quality** | Jest, Vitest, Supertest, Playwright, GitHub Actions, Docker |
| **Payments** | Stripe, Paymob |

## 🚀 Featured projects

### Moqataa: API and admin dashboard
> *Backend of an Arabic Android app (50K+ downloads) that tells users whether a product belongs to a boycotted company.*

`NestJS` `MySQL` `Sequelize` `Next.js` `Docker`

- JWT with role guards, invite-only admin sign-up, login lockout (`429` + `Retry-After`), rate limiting, request validation.
- Next.js admin dashboard: products, reports, codes and donations, with charts, dark mode and pagination.
- 15 unit tests, 18 end-to-end API tests on MySQL, Playwright tests for the dashboard, Swagger docs and CI.

[![Repo](https://img.shields.io/badge/GitHub-moqataa--app-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/moqataa-app)
[![Google Play](https://img.shields.io/badge/Google_Play-Live-34A853?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.akram.scanner.free)

### BookIt: booking marketplace
> *Customers book time slots with service providers and pay online. Double bookings are impossible by design.*

`NestJS 11` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Stripe` `Next.js`

- **Three layers against double booking:** schedule match, a row lock per provider in a transaction, and a PostgreSQL exclusion constraint. An end-to-end test fires 10 simultaneous requests for one slot and expects exactly one booking.
- **Idempotent Stripe webhook:** signature checked on the raw body, event ids stored in the same transaction, late payments refunded automatically.
- Provider time zones (daylight saving covered by tests), BullMQ jobs that expire unpaid holds, rotating refresh tokens with reuse detection.

[![Repo](https://img.shields.io/badge/GitHub-Book--It-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/Book-It)

### Noon-style store: marketplace
> *Catalogue, cart, coupons, orders, reviews and an admin dashboard, paid with Stripe or Paymob.*

`Node.js` `Express` `MongoDB` `Redis` `React` `Stripe` `Paymob`

- Atomic stock reservation, so two customers cannot buy the last item; stock is released when an order fails.
- Stripe webhook with signature check and idempotent orders; Paymob callback verified with HMAC and an amount check.
- Admin dashboard (revenue, orders, coupons, users, catalog), OpenAPI docs, integration tests and CI.

[![Repo](https://img.shields.io/badge/GitHub-noon--ecommerce-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/noon-ecommerce)

### Forever: clothing store with admin panel
> *Storefront, admin panel and API for an online clothing shop.*

`MongoDB` `Express` `React` `Node.js` `Stripe` `Tailwind CSS` `Vite`

- Server-side search, filters and pagination kept in the URL; reviews only from customers whose order was delivered.
- Atomic stock reservation, Stripe checkout, password reset, wishlist and dark mode.
- Swagger docs, unit tests, a Playwright browser suite and CI.

[![Repo](https://img.shields.io/badge/GitHub-store--ecommerce-181717?style=flat-square&logo=github)](https://github.com/OsamaIbrahim1/store-ecommerce)

## 🔭 What's next

| Project | Idea | Status |
|---|---|---|
| **DocMind** | An AI assistant that answers questions over uploaded documents | Planned |
| **SyncBoard** | A real-time collaborative board | Planned |

## 📊 GitHub stats

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=OsamaIbrahim1&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub stats">
  <img height="160" src="https://github-readme-streak-stats.herokuapp.com/?user=OsamaIbrahim1&theme=tokyonight&hide_border=true&background=0d1117" alt="GitHub streak">
</p>

## 🎓 Education and courses

- B.Sc. in Computers and Information, Menofia University (2024)
- React course, ITI (2022) · Node.js, Route Academy (2023) · Node.js, Maximilian Schwarzmüller on Udemy (2023)

## 📫 Let's talk

I am looking for a **backend or full-stack role**, remote or on-site, in Egypt, the Gulf, Europe, the US or Canada.

**Email:** [osamaibrah1010@gmail.com](mailto:osamaibrah1010@gmail.com) · **LinkedIn:** [osama-ibrahim](https://www.linkedin.com/in/osama-ibrahim-3766b0226) · **Location:** Giza, Egypt

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14b8a6,100:0f766e&height=110&section=footer" alt="">
