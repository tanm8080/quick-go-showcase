# Quick-Go — Online Dining Platform

Live demo: https://quickgofood.com (demo accounts for customer / merchant / admin roles are available on the login page)

Quick-Go is a full-stack online food-ordering platform with three role-based workspaces: customers browse restaurants, order, and track delivery; merchants manage their store, menu, and incoming orders in real time; admins oversee restaurants, users, and platform statistics.

This repository is a public showcase. The source code lives in a private repository; the live demo above is the real deployed system.

## Screenshots

![Customer home](screenshots/home.png)

![AI dish recommendations](screenshots/ai-recommendations.png)

![Merchant dashboard](screenshots/merchant-dashboard.png)

![Admin dashboard](screenshots/admin-dashboard.png)

## Try the demo

Open https://quickgofood.com and use the demo entry on the login page to switch between the customer, merchant, and admin workspaces. No registration needed.

## Architecture

```mermaid
flowchart LR
    Browser -->|HTTPS| Cloudflare
    Cloudflare -->|Full-Strict TLS| Nginx
    Nginx -->|static files| React[React 19 + TypeScript]
    Nginx -->|/api reverse proxy| Spring[Spring Boot 3.3.7]
    Nginx -->|WebSocket upgrade| Spring
    Spring --> MySQL[(MySQL 8)]
    Spring -->|LLM API| DeepSeek[DeepSeek]
```

Deployed on a single AWS EC2 instance (t4g.small, us-west-2) behind Cloudflare, with Nginx serving the frontend and reverse-proxying the API and WebSocket traffic, and the backend running as a systemd service.

## Why I built it

As a USC student living in Los Angeles, I kept running into the same small problem between classes: limited time, a limited budget, and no idea what to eat today. Quick-Go explores that problem from all three sides of a campus-area food platform — the student deciding what to order, the nearby merchant handling orders and reading their own sales data, and the platform admin overseeing both. The AI recommendation feature is the core of that idea: instead of scrolling a long list, a busy student gets a short, ranked set of dishes based on their paid order history, with a sales-based fallback when the model is unavailable.

The current deployment runs on seeded demo data (see below). Student-specific discovery — budget and walking-time filters, avoiding dishes eaten in the past week, one-tap "decide for me" — is the next roadmap step, not yet shipped.

## What it does

- Customer: restaurant browsing and search, cart, checkout with simulated payment and wallet balance, order status tracking, dine-in seat selection, favorites and reviews, AI dish recommendations based on paid order history (LLM-ranked top 5 with a sales-based fallback)
- Merchant: store and menu management, real-time new-order notifications over WebSocket, sales statistics, AI analysis of the store's own paid/completed orders, and a customer-view preview mode for checking how the storefront looks to customers
- Admin: restaurant and user management, platform statistics, and a customer-view preview mode

## Tech stack

- Frontend: React 19, TypeScript
- Backend: Java 17, Spring Boot 3.3.7, MyBatis-Plus, JWT authentication
- Database: MySQL 8
- Deployment: AWS EC2 (us-west-2) behind Cloudflare (custom domain, Full-Strict HTTPS), Nginx reverse proxy (API + WebSocket upgrade + static uploads), systemd service

## Engineering notes

- Order lifecycle is modeled as an explicit state machine from payment through preparation to completion.
- Merchant order notifications use a WebSocket channel; the handshake token is validated by the WebSocket server itself, and the HTTP auth interceptor explicitly passes the socket path through.
- Role workspaces are kept separate: a merchant or admin entering the customer side sees a clearly labeled preview mode, and customer-only routes (cart, checkout, wallet, etc.) show an explanation page instead of silently redirecting.
- Seeded demo data: 6 restaurants and 87 dishes, with demo accounts for the customer, merchant, and admin roles.

## Performance

Measured 2026-12-13 on the live AWS deployment (EC2 t4g.small, us-west-2) with ApacheBench run on the instance against the backend directly (127.0.0.1:8080), after a 200-request warmup. Read-only endpoints only; no orders placed.

| Endpoint | Concurrency | Requests | Throughput | p50 | p95 | Failed |
|---|---|---|---|---|---|---|
| GET /api/user/restaurants | 10 | 1,000 | 167 req/s | 58 ms | 83 ms | 0 |
| GET /api/user/restaurants | 50 | 2,000 | 131 req/s | 365 ms | 496 ms | 0 |
| GET /api/user/categories | 50 | 2,000 | 689 req/s | 64 ms | 159 ms | 0 |

The load generator shared the same 2-vCPU instance as the backend, so these are conservative numbers. At 50 concurrent clients the restaurant-list endpoint saturates the CPU and latency queues up; at 10 concurrent clients it serves 167 req/s with p95 under 100 ms.

## Tests

22 backend tests cover AI dish search and recommendations, restaurant review statistics, order concurrency, seat/wallet timeout handling, and merchant analytics. The full suite passed (0 failures, 0 errors, 0 skipped) on the 2026-12-11 build.
