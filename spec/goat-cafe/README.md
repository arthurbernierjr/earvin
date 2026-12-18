# Goat Cafe

Goat Cafe is an Earvin example with a public sign-in page, a customer menu, a cart and paid order history. Checkout marks an order paid for demonstration purposes. It never charges a card.

## Try a local cafe

Use Node 24 in this directory. For a temporary cafe, leave `POSTGRES_URI`, `MONGO_URI` and `SQLITE_FILE` unset. The development app then seeds its own menu and can create a temporary signing key. Restarting discards those accounts and orders.

```sh
npm ci
npm test
npm run build
NODE_ENV=development WARDELL_KOFU=yes npm start
```

Open the address Wardell reports and register a customer. Add two hamburgers and a taco. With the supplied menu you should see two lines, three items and a total of $13.85. Check out, open the receipt in Previous Orders, then start a new order. The next cart should be empty.

For persistent storage, the [Earvin manifest](earvin.mamba) selects a PostgreSQL deployment and names `POSTGRES_URI`, `SECRET` and `KOFU_SESSION_KEY` as external bindings. Use a dedicated database and run `npm run seed` with the same store settings as the app. A configured store skips automatic menu setup. See [database](database/) before changing dish names or reseeding.

## Trace a customer request

1. [app.mamba](app.mamba) binds the [models](models/), authentication and [API routes](routes/). With `WARDELL_KOFU=yes`, [main.mamba](main.mamba) renders the public page and placeholders for private URLs.
2. [client.mamba](client.mamba) restores the customer's token and starts the [browser routes](app/kofu/). The [request helpers](app/utilities/) attach the token to API calls.
3. [Controllers](controllers/) validate the input. The [cart service](services/) edits the customer's open order. The [views](views/) turn saved records into menu and receipt JSON.
4. The [tests](tests/) check behavior through HTTP. The smaller [smoke check](deploy/) verifies the candidate without signing in.

## Release inputs

[package.json](package.json) defines the commands Earvin invokes and pins Wardell, Kofu, MambaScript and the PostgreSQL driver. [package-lock.json](package-lock.json) records the resolved dependency tree and integrity values for `npm ci`. Keep both files together when updating dependencies.

The manifest requests manual approval and a blue-green rollout with three consecutive passes, a 45-second deadline, 30 seconds to drain and five retained releases. The host is an example. Keep actual secret values outside the manifest and Git.
