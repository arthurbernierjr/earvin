# Guest, cart and history pages

[Auth.mamba](Auth.mamba) supplies both the sign-in form and the logo reused on private pages. A successful submission stores the token through [users-service](../utilities/users-service.mamba) and opens `/orders/new`. A mode change clears the password fields.

[routes.mamba](routes.mamba) keeps the chosen category in the store and server data in queries. The menu stays fresh for 60 seconds, the cart for 5 seconds and history for 10 seconds. Successful checkout invalidates all affected order queries and navigates to history. If checkout fails after the request leaves the browser, inspect Previous Orders before trying again. The first request may already have succeeded.

[Order.mamba](Order.mamba) renders the same receipt data for an editable cart and read-only history. On `/orders`, the first receipt is selected. On `/orders/:id`, the page searches the customer's history by full ID. The short printed label cannot identify a receipt reliably.

To check session isolation, open two tabs and sign out in one. The other tab's Shell listens for storage changes, clears customer queries and returns to the root.
