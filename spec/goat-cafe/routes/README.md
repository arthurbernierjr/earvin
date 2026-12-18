# Cafe API routes

[api.mamba](api.mamba) mounts the following paths under `/api`. Registration and login accept guests. Wardell authenticates every other request in this table before calling a [controller](../controllers/).

| Method and path | Expected input or behavior |
| --- | --- |
| `POST /users` | Register with name, email and password. Return a token. |
| `POST /users/login` | Exchange email and password for a token. |
| `GET /users/check-token` | Return the verified expiry timestamp. |
| `GET /items` | List dishes with category objects. |
| `GET /items/:id` | Read a single dish with its category ID. |
| `GET /orders/cart` | Find or create this customer's unpaid order. |
| `POST /orders/cart/items/:id` | Add one unit by menu ID with an empty body. |
| `PUT /orders/cart/qty` | Send `itemId` and integer `newQty`. Zero removes the line. |
| `POST /orders/cart/checkout` | Submit an empty body to mark a nonempty order paid. |
| `GET /orders/history` | Read the customer's paid receipts, newest first. |

When a method or path changes, compare the [browser requests](../app/utilities/), [HTTP suite](../tests/), [candidate probe](../deploy/) and [Earvin route inventory](../earvin.mamba). The manifest's guarded probes cover a subset of the authenticated routes.
