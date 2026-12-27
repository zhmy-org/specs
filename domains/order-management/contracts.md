# Domain Contracts — Order Management (`order-management`)

> **Status:** **Live (v1.0)** — Order persistence & Admin Portal API served by `be`
> **Last Updated:** 2026-12-27

## Public Order Endpoints (`be`)

| Method | Path | Description | Auth | Status |
|---|---|---|---|---|
| `POST` | `/api/v1/orders` | Create new order (`ZMI-YYYY-NNNN`) from checkout payload + line-item `mapConfig` (`priceRsd` up to `2,000,000` for custom `8×8` plates) | Public (attaches `userId` when signed in) | Live |
| `GET` | `/api/v1/orders/{orderNumber}/status?token=...` | Buyer read-only status lookup | Tracking Token | Planned |

## Admin Order Management Endpoints (`be`)

| Method | Path | Description | Auth | Status |
|---|---|---|---|---|
| `GET` | `/api/v1/admin/orders` | List/filter orders (`?status=&q=`) + counts | `ADMIN` / `OPERATOR` | Live |
| `GET` | `/api/v1/admin/orders/:id` | Full order detail, line items, status audit events & `allowedNextStatuses` | `ADMIN` / `OPERATOR` | Live |
| `PATCH` | `/api/v1/admin/orders/:id/status` | Audited status transition `{ toStatus, note?, trackingCode? }` enforced against state machine | `ADMIN` / `OPERATOR` | Live |
| `GET` | `/api/v1/admin/status` | Workshop backend health, store mode, uptime & order status counts | `ADMIN` / `OPERATOR` | Live |
| `POST` | `/api/v1/admin/orders/{id}/dispatch-prep` | Enqueue remote fabrication preparation job for eligible order items | `ADMIN` / `OPERATOR` | Planned |

## Error Codes
- `400 INVALID_TRANSITION` — Requested status transition violates the order state machine.
- `404 ORDER_NOT_FOUND` — Order ID/number does not exist.
