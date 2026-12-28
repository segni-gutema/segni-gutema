# Hi, I'm Segni Gutema 👋

**Full-stack developer** building fast, reliable web applications end to end — from interfaces and typed API contracts to database schemas, automated tests, and deployment.

📍 Addis Ababa, Ethiopia (UTC+3) · 🟢 Open to full-stack roles

[![Portfolio](https://img.shields.io/badge/Portfolio-segnigutemahika.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://segnigutemahika.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Segni_Gutema-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/segni-gutema-7800a544b/)
[![Email](https://img.shields.io/badge/Email-segnigutema7%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:segnigutema7@gmail.com)
[![Resume](https://img.shields.io/badge/Resume-PDF-374151?style=flat-square)](https://segnigutemahika.vercel.app/segni-gutema-resume.pdf)

---

## About me

I'm a self-taught full-stack developer who ships production software solo, end to end. I care about apps that stay fast on slow connections, keep data secure, and run well on modest infrastructure — so I think in systems, constraints, and failure modes from the first sketch to production.

I've designed, built, and shipped two products: **Gibiverse**, an academic study library and course Q&A platform, and **Maed**, an Ethiopia-first QR menu platform for independent restaurants.

---

## Featured projects

### [Gibiverse](https://segnigutemahika.vercel.app/work/gibiverse) · Academic study library & course Q&A

A shared study library and course-scoped Q&A board for university students, organized by university, department, and course.

- Built solo as a Turborepo monorepo (3 apps, 6 packages), backed by **16 ADRs**, 86 test files, and 9 Playwright specs.
- Direct-to-object-storage uploads via short-lived presigned URLs, validating file size and magic bytes before saving metadata.
- PostgreSQL full-text search with trigram fallback, prefix indexes for course codes, and keyset pagination — no separate search service.
- Typed Hono RPC client and shared Zod schemas keep API and frontend contracts in sync.

`Next.js` `Hono` `Node.js` `Drizzle` `PostgreSQL` `Docker`

[Live](https://gibiverse-self.vercel.app) · [Source](https://github.com/segni-gutema/gibiverse) · [Case study](https://segnigutemahika.vercel.app/work/gibiverse)

### [Maed](https://segnigutemahika.vercel.app/work/maed) · QR menus for Ethiopian restaurants

An Ethiopia-first QR menu platform: guests scan once to open a live menu, and owners update dishes and ETB prices instantly without reprinting.

- Permanent public menu link, print-ready QR exports (SVG, PNG, A6), and a dashboard for categories, dishes, prices, and availability.
- Server-rendered guest menus with minimal client JavaScript, cached by venue revision so updates never serve stale prices.
- Prices stored as integer Santim (ETB × 100) to avoid floating-point rounding bugs; guest menus localized in Amharic, Tigrinya, and English.
- Covered by 22 unit tests and 20 Playwright specs.

`Next.js` `React` `Drizzle` `PostgreSQL` `shadcn/ui` `Sharp` `Sentry`

[Live](https://maedmenu.vercel.app) · [Demo](https://maedmenu.vercel.app/m/demo) · [Source](https://github.com/segni-gutema/maed) · [Case study](https://segnigutemahika.vercel.app/work/maed)

---

## Tech stack

- **Frontend:** `React` `Next.js` `TypeScript` `Tailwind CSS` `shadcn/ui` `HTML` `CSS`
- **Backend & APIs:** `Node.js` `Hono` `Express`
- **Database & ORM:** `PostgreSQL` `SQL` `Drizzle ORM` `Prisma` `MongoDB` `Mongoose`
- **Auth & validation:** `Better Auth` `Zod` `Sharp`
- **Testing & reliability:** `Vitest` `Playwright` `Sentry`
- **Tooling & delivery:** `Git` `GitHub` `Docker` `Turborepo` `Vercel` `Railway` `Cloudflare`

---

## Education & languages

- **The Odin Project** — Full-Stack JavaScript Path (2024)
- **freeCodeCamp** — Responsive Web Design Certification (2023)
- **Languages:** English (professional), Amharic (native), Afan Oromo (native)

---

## Get in touch

- 🌐 Portfolio: [segnigutemahika.vercel.app](https://segnigutemahika.vercel.app)
- 💼 LinkedIn: [in/segni-gutema-7800a544b](https://www.linkedin.com/in/segni-gutema-7800a544b/)
- ✉️ Email: [segnigutema7@gmail.com](mailto:segnigutema7@gmail.com)
- 📄 Résumé: [PDF](https://segnigutemahika.vercel.app/segni-gutema-resume.pdf)
