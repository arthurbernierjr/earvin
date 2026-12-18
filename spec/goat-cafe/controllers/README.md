# Handling API requests

The [router](../routes/api.mamba) decides when a verified account is required. The controller then reads the request, selects a model or service operation and returns data for the browser.

- [accounts.mamba](accounts.mamba) validates signup and login, normalizes email and selects the public user fields for a signed token. A duplicate email gets a specific signup error. Login uses one failure response for an unknown email or incorrect password.
- [menu.mamba](menu.mamba) reads dishes and categories together for a list request. It joins by category ID and preserves alphabetical dish order within equal category ranks. A missing category fails the list. A valid but unknown dish ID on the detail route returns JSON null.
- [orders.mamba](orders.mamba) takes ownership from the verified account, validates each action's allowed input and passes it to [Cart](../services/). Both active and paid orders go through [receipt](../views/receipt.mamba).

When adding a menu field, update the selected fields, [public view](../views/menu.mamba) and `unchanged` comparison together. A fresh batch queries the database again but can reuse the previous JSON bytes if all compared fields match. A missed field could therefore hide an update in the response.
