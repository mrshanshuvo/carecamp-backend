# CareCamp — Backend API

Express 5 + MongoDB REST API for the **CareCamp** Medical Camp Management System (MCMS), supporting camp management, participant registrations, Stripe payments, feedback, notifications, and organizer analytics.

## Table of Contents

- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Environment Variables](#environment-variables)
- [Running & Seeding](#running--seeding)
- [Available Scripts](#available-scripts)
- [API Endpoints](#api-endpoints)
- [Deployment](#deployment)

## Key Features

- **Dual Authentication (`src/middlewares/auth.middleware.js`)**: `verifyToken` verifies native JWTs (`JWT_SECRET`) and falls back to Firebase Admin ID token verification (`firebase-admin`). Native `POST /auth/register` and `POST /auth/login` are also supported.
- **Role-Based Access Control**: `verifyOrganizer` and `verifyParticipant` middleware guards protect camp management, registration review, and analytics endpoints.
- **Medical Camp & Registration Lifecycle**: Camp CRUD, participant registration, duplicate-registration checks, cancellation, and atomic participant count updates.
- **Stripe Payments & Webhooks**: PaymentIntent creation (`POST /create-payment-intent`), transactional payment recording (`processPaymentInDB` via Mongoose sessions), payment history, and raw-body Stripe webhook handling (`POST /stripe-webhook`).
- **Analytics & CSV Export**: Organizer dashboard metrics, chart aggregations, and CSV exports (`json2csv`) for registrations and payments.
- **Security & Observability**: `helmet`, `cors`, `express-rate-limit` (100 req / 15 min), `zod` request validation, `morgan`, and `winston`.

## Technology Stack

| Layer | Technology |
| --- | --- |
| **Runtime & Language** | Node.js 22 (CommonJS) |
| **Framework** | Express 5 (`express@5.1.0`) |
| **Database & ODM** | MongoDB, Mongoose 9 |
| **Auth & Security** | `jsonwebtoken`, `bcryptjs`, `firebase-admin`, `helmet`, `express-rate-limit` |
| **Validation & Payments** | Zod 4, Stripe (`stripe@18.3.0`) |
| **Utilities** | `json2csv`, `morgan`, `winston` |
| **Code Quality** | ESLint, Prettier, Husky, `lint-staged` |
| **Deployment** | Vercel Serverless (`vercel.json` -> `api/index.js`) |

## Architecture

```mermaid
flowchart LR
    Client["CareCamp Frontend / API Client"] --> Express["Express 5 (src/app.js)"]
    Express --> Webhook["POST /stripe-webhook (express.raw)"]
    Express --> MW["CORS + Helmet + Rate Limit + verifyToken + Zod"]
    MW --> Modules["9 Feature Modules (auth, users, camps, registrations, payments, feedback, notifications, analytics, public)"]
    Modules --> Mongo[("MongoDB (Mongoose)")]
    Modules --> Stripe["Stripe API"]
    MW --> FB["Firebase Admin SDK"]
```

## Repository Structure

```text
.
├── api/
│   └── index.js                 # Vercel serverless entrypoint (connectDB + app)
├── src/
│   ├── app.js                   # Express app, middleware, and / + /api route mounts
│   ├── server.js                # Standalone HTTP server with graceful shutdown
│   ├── config/                  # Environment validation and Firebase Admin init
│   ├── middlewares/             # Auth, role guards, Zod validation, error handling
│   ├── modules/                 # auth, users, camps, registrations, payments, feedback, notifications, analytics, public
│   └── scripts/                 # Database seed runner and per-collection seeders
├── vercel.json                  # Vercel deployment configuration
└── .env.example
```

## Prerequisites

- **Node.js** `22.x`
- **MongoDB** (local instance or MongoDB Atlas)
- **Firebase Admin** service account credentials (`FB_SERVICE_KEY`)
- **Stripe** account keys (for payment intents and webhooks)

## Installation & Setup

```bash
git clone https://github.com/mrshanshuvo/carecamp-backend.git
cd carecamp-backend
cp .env.example .env
npm install
```

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | Server port (defaults to `5000`) |
| `NODE_ENV` | No | `development` or `production` |
| `CLIENT_URL` | Yes | Allowed CORS origin for the frontend |
| `MONGODB_URI` | Yes | MongoDB connection URI |
| `DB_USER` | No | Database user (if interpolated into URI) |
| `DB_PASSWORD` | No | Database password (if interpolated into URI) |
| `JWT_SECRET` | Yes | Secret key for signing/verifying JWTs |
| `JWT_EXPIRES_IN` | No | JWT expiration duration |
| `STRIPE_SECRET_KEY` | Yes | Stripe secret API key |
| `STRIPE_WEBHOOK_SECRET` | Yes | Stripe webhook signing secret |
| `FB_SERVICE_KEY` | Yes | Firebase Admin service account JSON (stringified or base64) |

## Running & Seeding

```bash
# Seed sample data (users, camps, registrations, payments, feedback, notifications, public content)
npm run seed

# Start the API server
npm run dev
```

## Available Scripts

| Script | Command | Description |
| --- | --- | --- |
| `dev` | `node src/server.js` | Start the HTTP server |
| `seed` | `node src/scripts/seed.js` | Populate MongoDB with seed data |
| `lint` | `eslint .` | Run ESLint across the codebase |
| `lint:fix` | `eslint . --fix` | Auto-fix ESLint issues |
| `format` | `prettier --write .` | Format files with Prettier |
| `format:check` | `prettier --check .` | Check Prettier formatting |
| `test` | — | Placeholder (no automated test suite yet) |

## API Endpoints

All module routers in `src/app.js` are mounted at both `/` and `/api` (except `GET /` and `POST /stripe-webhook`):

| Module | Key Endpoints |
| --- | --- |
| **System & Webhooks** | `GET /`, `POST /stripe-webhook` |
| **Auth** (`/auth`) | `POST /register`, `POST /login` |
| **Users** (`/users`) | `GET /profile`, `PUT /profile`, `GET /`, `PATCH /:id/role`, `DELETE /:id` (plus email-based aliases) |
| **Camps** | `GET /camps`, `GET /camps/:id`, `POST /camps`, `PUT /camps/:campId`, `PATCH /camps/:campId`, `DELETE /camps/:campId`, `PATCH /camps/:id/increment`, `GET /organizer/camps`, `GET /camps-with-registrations/:email` |
| **Registrations** | `POST /registrations`, `GET /registrations/check`, `DELETE /registrations/:id`, `GET /registrations`, `DELETE /cancel-registration/:campId`, `GET /analytics/:participantId` |
| **Payments** | `POST /create-payment-intent`, `POST /payments`, `GET /payments`, `GET /paymentsByEmail` |
| **Feedback** | `POST /feedback`, `GET /feedback` |
| **Notifications** (`/notifications`) | `GET /`, `PATCH /read-all`, `PATCH /:id/read` |
| **Analytics** (`/analytics`) | `GET /organizer/overview`, `GET /overview`, `GET /charts`, `GET /export/registrations`, `GET /export/payments` |
| **Public** | `GET /successStories`, `GET /faqs`, `GET /blogs`, `POST /contact` |

## Deployment

Configured for Vercel serverless deployment via `vercel.json` and `api/index.js`. GitHub Actions (`.github/workflows/ci.yml`) runs ESLint on pushes and pull requests.
