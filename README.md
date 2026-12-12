# Reconcile

[Português](README.pt-BR.md)

Reconcile matches marketplace orders, payments, settlements, payouts, and fiscal documents for Mercado Livre, Shopee, Amazon, and Mercado Pago.

**Author:** Filipe de Brito Thomé

This repository holds the whole project:

| Directory | Stack | Role |
| --- | --- | --- |
| `frontend` | React and Vite | Operational interface |
| `backend` | Kotlin and Spring Boot | API, ledger, and marketplace ingestion |

## Languages

The interface is available in Brazilian Portuguese (`pt-BR`, the default) and US English (`en-US`). Use the **PT-BR / US-ENG** switch in the header. The choice is stored in the browser under `reconcile.locale`. Dates and amounts in BRL follow the active locale.

API error messages follow the `Accept-Language` header: `pt-BR` by default, and `en-US` when the interface is in English.

## Backend

```bat
cd backend
copy .env.example .env
docker compose up --build
```

The API listens on `http://127.0.0.1:8080`. Set `JWT_SECRET` to at least 64 random characters and set your own `DATABASE_PASSWORD`. Compose will not start without both.

Local pilot: `SEED_DEMO=true` and `SEED_LEDGER=true` loads accounts and May 2026 orders. `SEED_LEDGER=false` leaves the ledger empty for a real OAuth connection; restoring the seed requires `docker compose down -v`. On a public deploy, set `SEED_DEMO=false` and set `TRUSTED_PROXIES` to the reverse-proxy IP. Without that, the login limiter uses only the TCP address and ignores `X-Real-IP` / `X-Forwarded-For`.

Pilot login: `ana.dantas@lojaexemplo.com.br` / `senha123` (admin).

```bat
cd backend
gradlew.bat test
```

## Marketplace integrations

Fill in the secrets in `backend/.env` (template in `.env.example`), start the backend, and connect each account under **Integrations**. The official URLs are already set.

| Marketplace | Secrets | Redirect URI (OAuth) | Sale notification (webhook) |
| --- | --- | --- | --- |
| Mercado Livre | `MERCADO_LIVRE_CLIENT_ID`, `MERCADO_LIVRE_CLIENT_SECRET`, `MERCADO_LIVRE_WEBHOOK_SECRET` | `/api/v1/integrations/oauth/ml/callback` | `/api/v1/integrations/webhooks/ml/<MERCADO_LIVRE_WEBHOOK_SECRET>`, topic `orders_v2` |
| Shopee | `SHOPEE_PARTNER_ID`, `SHOPEE_PARTNER_KEY`, `SHOPEE_PUSH_URL` | `/api/v1/integrations/oauth/shopee/callback` | `/api/v1/integrations/webhooks/shopee`, push `order_status_push` (code 3) |
| OLX | `OLX_CLIENT_ID`, `OLX_CLIENT_SECRET`, `OLX_WEBHOOK_URL` | `/api/v1/integrations/oauth/olx/callback` | `/api/v1/integrations/webhooks/olx`, registered automatically on connect |

The paths above are relative to the public HTTPS address of the backend. Register the redirect URI and the webhook URL in each marketplace console. `SHOPEE_PUSH_URL` must be identical to the URL registered at Shopee, because it is part of every push signature. OLX credentials are issued by its integrator support and require a professional plan.

### A sale on one marketplace, stock on all of them

When a sale notification arrives, the backend records the sale and lowers the same quantity of the same product on the other connected marketplaces. A cancelled order gives the quantity back. Sales and the result on each marketplace are listed under **Integrations → Sales and stock**, where a manual sale (counter, WhatsApp) can also be registered.

- **Same product = same SKU.** Use the same SKU on Mercado Livre (`SELLER_SKU`), Shopee (item or variation SKU), and OLX (the ad id).
- The change is relative (current stock minus the quantity sold) and never goes below zero.
- Orders created before the account was connected, and the backfill, do not change stock.
- OLX has no quantity and no order API. An ad sold on OLX lowers one unit elsewhere. In the other direction the ad only matters once the SKU reaches zero on every marketplace that tracks stock: it is then removed if `OLX_DELETE_SOLD_ADS=true`, otherwise the screen asks for manual removal.
- Mercado Livre does not sign notifications. Generate a random `MERCADO_LIVRE_WEBHOOK_SECRET`; without it Mercado Livre sale notifications are refused.
- Mercado Livre Full stock and products in several warehouses are not changed; the failure is shown on the sale.
- The stock queue runs inside a single backend process. Do not run two replicas.

## Frontend

```bat
cd frontend
npm install
npm run dev
```

The UI runs at `http://localhost:5173` and proxies `/api` to `http://localhost:8080`. With the pilot seed, the default range is **May 2026**.

With the backend already running:

```bat
cd frontend
docker compose up --build
```

Open `http://127.0.0.1:8081`. Public build variables live in `.env.example`. Do not put secrets in `VITE_*`; they are compiled into the bundle.

```bat
cd frontend
npm test
```

## Copyright

Copyright (c) 2026 Filipe de Brito Thomé. All rights reserved.
