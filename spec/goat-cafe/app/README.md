# Cafe interface

[The server entry](../main.mamba) renders the sign-in form at the root URL. For a direct visit to an order or receipt it returns “Checking your session…” because the customer token lives in browser storage. [The browser entry](../client.mamba) then runs the customer-specific routes using that token.

Look in [kofu](kofu/) for markup, navigation and query state. Look in [utilities](utilities/) for token storage and the exact requests those pages send. [style.css](style.css) supplies the global classes used by all three views and embeds the display and body fonts.

If a deep link stays on the pending message, check that `/client.js` loaded and the route guard ran. If the menu loads but the cart panel appears in the wrong column, check the order of the page's direct children against the 1100px and 650px media queries.
