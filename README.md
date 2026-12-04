<div align="center">

# VypaarAI

### AI-Powered Retail Management & Business Intelligence

**Digitize bills. Manage inventory. Understand sales. Make smarter business decisions.**

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Generative AI](https://img.shields.io/badge/Generative_AI-Multi--LLM-7950F2?style=flat-square)

[Overview](#overview) · [Features](#key-features) · [Architecture](#system-architecture) · [Installation](#getting-started) · [API](#api-reference)

</div>

---

## Overview

VypaarAI is a full-stack retail management platform designed for small businesses and Indian kirana stores. It combines everyday store operations with generative AI to simplify billing, inventory tracking, customer management and business decision-making.

Instead of relying on handwritten records and disconnected spreadsheets, retailers can manage their operations from a single interface, convert bill images into structured entries, analyze sales performance and receive data-informed replenishment suggestions.

The application uses multiple AI providers with sequential fallback and rule-based alternatives for selected analytics tasks, reducing dependence on any single AI service.

## Key Features

| Module | Capabilities |
| --- | --- |
| Business dashboard | Sales summaries, business metrics and visual analytics. |
| Billing | Create and manage bills, view transaction history and validate available stock. |
| AI bill scanning | Capture or upload bill images, extract item names, quantities, prices and dates, and review entries before saving. |
| Inventory and catalog | Manage products, categories, stock levels and minimum-stock thresholds. |
| AI business insights | Compare weekly sales, identify top-performing products and generate actionable recommendations. |
| Stock forecasting | Estimate near-term demand and stockout risk from historical sales and inventory data. |
| Customer management | Maintain customer records and track orders. |
| Supplier marketplace | Browse suppliers and discover sourcing options. |
| Digital storefront | Public-facing storefront interface and store management APIs. |
| Authentication | User registration, login, profile management and protected application routes. |

## AI Engineering

### 1. Multimodal Bill Extraction

The bill scanner accepts uploaded images or camera captures and prompts vision-capable models to interpret English and Hindi bill content. The extracted information is converted to structured JSON and matched against the product catalog. Users can review and edit the results before saving a bill through the backend.

```mermaid
flowchart LR
    A[Upload or capture bill] --> B[Multimodal AI extraction]
    B --> C[Parse structured JSON]
    C --> D[Review and edit items]
    D --> E[Product and stock checks]
    E --> F[Save bill through API]
    F --> G[(MongoDB)]
```

### 2. Multi-Provider LLM Fallback

The backend analytics pipeline attempts configured providers sequentially. Missing credentials, request failures and unsuccessful responses can trigger the next provider. For business insights, a deterministic fallback can produce useful recommendations when AI generation fails.

```mermaid
flowchart TD
    A[Business data and prompt] --> B[Groq]
    B -->|Failure| C[Google Gemini]
    C -->|Failure| D[OpenRouter]
    D -->|Failure| E[Mistral]
    E -->|Failure| F[DeepSeek]
    F -->|Failure| G[Rule-based fallback]
    B -->|Success| H[Parse AI response]
    C -->|Success| H
    D -->|Success| H
    E -->|Success| H
    F -->|Success| H
    H --> I[Business recommendations]
    G --> I
```

The bill scanner uses a separate provider order: Mistral, Google Gemini, Groq, OpenRouter and DeepSeek. Provider and model availability, including image-input support, must be checked before use. Invalid extraction responses may require a retry or manual correction.

### 3. AI-Powered Business Insights

- Aggregates sales and billing records for the recent seven-day period.
- Compares performance against the preceding seven days.
- Calculates sales trends, average bill value and daily revenue patterns.
- Identifies low-stock items and high-performing products.
- Generates actionable recommendations using business metrics as context.

### 4. Stock Forecasting and Replenishment

The backend prediction module analyzes up to 60 days of billing history, recent sales trends, current stock and minimum-stock thresholds to generate short-term stock forecasts. This supports restocking decisions and helps identify potential shortages.

The separate reorder interface currently uses sample product data and heuristic quantity suggestions, with manual quantity overrides. The forecast is a decision-support estimate, not a validated trained time-series model.

## System Architecture

```mermaid
flowchart TD
    U[Retailer] --> UI[React and TypeScript frontend]
    UI -->|REST API / JWT| API[Node.js and Express backend]
    API --> AUTH[Authentication and middleware]
    API --> OPS[Billing / Inventory / Customers / Store]
    API --> AI[Insights and forecasting controllers]
    OPS --> DB[(MongoDB)]
    AUTH --> DB
    AI --> DB
    AI --> LLM[Multi-provider LLM APIs]
    UI --> SCAN[Bill scanning module]
    SCAN --> VISION[External multimodal AI APIs]
    SCAN -->|Reviewed bill| API
```

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Radix UI |
| Backend | Node.js, Express.js, REST APIs |
| Database | MongoDB, Mongoose |
| Generative AI | Google Gemini, Groq, OpenRouter, Mistral, DeepSeek |
| Authentication | JWT, bcryptjs |
| Data and visualization | TanStack Query, Axios, Recharts, SheetJS (xlsx) |
| Image capture | react-webcam, browser FileReader |
| Testing and code quality | Vitest, React Testing Library, ESLint |
| API middleware | Helmet, CORS, express-rate-limit, express-validator, Morgan |

## Project Structure

```text
VypaarAI/
├── public/                    # Static assets
├── src/
│   ├── components/            # Reusable UI and application layout
│   ├── contexts/              # Authentication state
│   ├── lib/                   # API client and shared utilities
│   ├── pages/                 # Dashboard, billing, inventory, scan, etc.
│   └── App.tsx                # Application routes
├── server/
│   ├── config/                # Database configuration
│   ├── controllers/           # Business and AI logic
│   ├── middleware/            # Authentication and error handling
│   ├── models/                # MongoDB schemas
│   ├── routes/                # REST endpoints
│   ├── scripts/               # Database seed utilities
│   ├── package.json
│   └── server.js              # Backend entry point
├── retail_sales_bills.xlsx     # Sample retail sales data workbook
├── package.json               # Frontend dependencies and scripts
├── vite.config.ts
├── vitest.config.ts
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (22 LTS recommended) and npm
- MongoDB locally or a MongoDB Atlas database
- API credentials for the AI providers you intend to use
- Git

### 1. Clone the repository

```bash
git clone https://github.com/shivamp-26/VypaarAI.git
cd VypaarAI
```

### 2. Install dependencies

```bash
npm install
cd server
npm install
cd ..
```

### 3. Configure the backend

Create `server/.env` with the following example configuration:

```dotenv
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:8080
DATABASE=mongodb://127.0.0.1:27017/retail_store
DATABASE_PASSWORD=
JWT_SECRET_KEY=replace_with_a_long_random_secret
JWT_EXPIRE_IN=30d

# Configure the providers you intend to use
GROQ_API_KEY=
GOOGLE_API_KEY=
OPENROUTER_API_KEY=
MISTRAL_API_KEY=
DEEPSEEK_API_KEY=
```

For MongoDB Atlas, set `DATABASE` to the connection URI containing the `<PASSWORD>` placeholder and set `DATABASE_PASSWORD` to the appropriate password. Allow access from your development environment in Atlas.

### 4. Configure the frontend

Create `.env` in the project root:

```dotenv
VITE_API_URL=http://localhost:5000/api

# Current browser-side bill scanning implementation
VITE_GOOGLE_API_KEY=
VITE_GROQ_API_KEY=
VITE_OPENROUTER_API_KEY=
VITE_MISTRAL_API_KEY=
VITE_DEEPSEEK_API_KEY=
```

> **Security note:** Vite exposes `VITE_` variables to browser code. The current scanner calls providers directly from the frontend. Use only restricted development credentials for local experiments. Before public deployment, move these calls to an authenticated backend endpoint and keep provider credentials server-side. Never commit `.env` files or real API keys.

### 5. Start the backend

```bash
cd server
npm run dev
```

Backend: `http://localhost:5000`

Health check: `http://localhost:5000/api/health`

### 6. Start the frontend

Open a separate terminal in the repository root:

```bash
npm run dev
```

Open **http://localhost:8080** in your browser. Register a user and add products before creating bills or generating stock forecasts.

### Optional: Seed sample data

The backend provides seed scripts. Review their contents before running them, and use a disposable development database because seed operations may modify existing records.

```bash
cd server
npm run seed
# Additional seed commands:
npm run seed:products
npm run seed:suppliers
```

## API Reference

Base URL: `http://localhost:5000/api`

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/health` | Check server status |
| POST | `/auth/register` | Register a user |
| POST | `/auth/login` | Authenticate a user |
| GET | `/auth/me` | Retrieve current user |
| GET / POST | `/products` | List or create products |
| PUT / DELETE | `/products/:id` | Update or delete a product |
| PATCH | `/products/:id/stock` | Update stock |
| GET / POST | `/bills` | List or create bills |
| GET | `/bills/stats/sales` | Retrieve sales statistics |
| GET / POST | `/customers` | List or create customers |
| GET | `/suppliers` | Browse suppliers |
| GET | `/ai-insights/generate` | Generate AI business insights |
| GET | `/predictions/stock` | Generate stock forecast |
| GET | `/trending/generate` | Retrieve generated trend insights |
| GET / POST / PUT | `/store` | Retrieve, create or update store profile |

For protected endpoints, provide the access token:

```http
Authorization: Bearer <your_jwt_token>
```

## Security and Reliability

- JWT-based authentication and protected frontend routes.
- Password hashing with bcryptjs.
- Helmet security headers and configured CORS origins.
- API rate limiting and centralized error handling.
- Sequential AI provider fallback for supported workflows.
- Human review of extracted bill details before persistence.

## Testing and Build

Run from the repository root:

```bash
npm test           # Run Vitest tests
npm run test:watch # Watch mode
npm run lint       # ESLint checks
npm run build      # Production frontend build
npm run preview    # Preview the production build
```

Suggested validation scenarios include authentication, invalid bill extraction, provider failures, insufficient stock, inventory updates and forecasting with sparse sales history. These are recommended checks, not a claim of measured test coverage.

## Current Limitations and Roadmap

- Move browser-side AI requests to the backend to protect API credentials.
- Add provider timeouts, response schema validation and circuit breakers.
- Verify vision-model availability and compatibility across providers.
- Connect the heuristic reorder UI to live inventory and backend forecasts.
- Implement real accounting integrations; the existing integration screen is a UI prototype.
- Evaluate forecasting accuracy against historical holdout data using MAE or RMSE.
- Add integration tests for concurrent billing and inventory consistency.
- Introduce containerized deployment, CI/CD and operational monitoring.

## Contributing

Suggestions and improvements are welcome. Open an issue to discuss a bug or feature, or submit a pull request with a clear explanation of your changes.

## Author

**Shivam Patidar** — [GitHub](https://github.com/shivamp-26)

---

<div align="center">
  <b>VypaarAI — Bringing intelligent business tools to everyday retail.</b>
</div>
