# Browser requests and sessions

[users-api.mamba](users-api.mamba) posts signup and login details. [users-service.mamba](users-service.mamba) saves the resulting signed token under `token`, reads its nested user for the interface, and removes the token on expiry or logout. The API verifies the bearer token independently.

[items-api.mamba](items-api.mamba) requests the full menu or one dish. [orders-api.mamba](orders-api.mamba) reads the cart and history, adds a menu item, sets a quantity or checks out. The add call sends a menu ID in the URL. The quantity call sends `itemId` and `newQty` as JSON. Sending zero removes an existing line.

All of those calls use [send-request.mamba](send-request.mamba). It looks up the token at call time, parses successful JSON and throws a generic error for unsuccessful HTTP responses. Check the HTTP status and [controller](../../controllers/) when diagnosing a generic failure. Keep the deferred token lookup when changing imports because the user service calls back through this transport.
