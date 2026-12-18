# Cafe HTTP tests

Run `npm ci` and `npm test` from the cafe root. [cafe.spec.mamba](cafe.spec.mamba) creates a new application for each `openCafe` call. By default each gets a temporary store and a seeded menu. The client closes through the test runner's cleanup hook.

The seven cases check the protected menu, customer-specific receipts, quantity limits and empty checkout, competing writes, login and token expiry, rejection of unexpected fields, and separation between two cafe instances. The guest client remains available after a signed-in client is created, which makes cross-customer checks possible.

For a failure involving the first dish or the $13.85 receipt, check [the menu fixture](../database/menu.mamba). For a lost addition or duplicate checkout, inspect the guarded revisions in [Cart](../services/Cart.mamba). The optional MongoDB and SQL launcher arguments are for isolated disposable stores. Ordinary runs need neither argument.
