# Next.js Multi-Language Documentation Portal (ISR + i18n)

This repository contains a production-ready documentation platform built with **Next.js App Router**, featuring:

*  Incremental Static Regeneration (ISR – `revalidate: 60`)
*  Internationalization (English, Spanish, French, German)
*  Versioned documentation (v1, v2, v3)
*  Client-side full-text search (FlexSearch)
*  Swagger UI API reference (`public/openapi.json`)
*  Table of Contents with scroll spy
*  Code block copy-to-clipboard
*  Feedback widget
*  Dark / Light theme toggle
*  Fully Dockerized setup

---

## 🚀 Quick Start

### 1️⃣ Install Dependencies

```bash
npm install
```

### 2️⃣ Run Locally

```bash
npm run dev
```

Application will be available at:

```
http://localhost:3000
```

---

## 🐳 Run with Docker

Build and start the container:

```bash
docker-compose up --build
```

The app will be accessible at:

```
http://localhost:3000
```

The container includes a healthcheck to ensure the application is running correctly.

---

## 📂 Project Structure

```
_docs/
  └── {locale}/
        └── {version}/
              └── {slug}.md

public/
  ├── openapi.json
  └── locales/

src/
  ├── app/
  ├── components/
  └── lib/
```

---

## 🌍 Documentation Routes

Documentation pages are available under:

```
/{locale}/docs/{version}/{slug}
```

Examples:

* `/en/docs/v1/introduction`
* `/es/docs/v1/introduction`
* `/fr/docs/v2/getting-started`
* `/de/docs/v3/introduction`

All documentation pages use **ISR with `revalidate: 60`**, meaning pages are statically generated and revalidated at most once every 60 seconds.

---

## 🔎 Features Overview

### ✅ Internationalization

Supports:

* English (`en`)
* Spanish (`es`)
* French (`fr`)
* German (`de`)

Locale-based routing via sub-paths.

### ✅ Versioning

Users can switch between documentation versions (v1, v2, v3).

### ✅ Search

Client-side full-text search powered by FlexSearch.

### ✅ API Reference

Interactive Swagger UI rendered from:

```
/public/openapi.json
```

Accessible at:

```
/api-reference
```

### ✅ UI Enhancements

* Collapsible Sidebar Navigation
* Table of Contents with scroll tracking
* Copy-to-clipboard for code blocks
* Feedback submission widget
* Dark / Light theme toggle with persistence

---

## ⚙️ Environment Variables

Create a `.env` file based on `.env.example` before running in production.

Example:

```
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_DEFAULT_LOCALE=en
```

---

## 📦 Deployment Notes

* The application is fully containerized.
* Uses multi-stage Docker build.
* Includes healthcheck configuration.
* Ready for cloud deployment (AWS, GCP, Azure, DigitalOcean, etc.).

---

## 📜 License

This project is for educational and evaluation purposes.
