# Action and repository tests

After `npm ci`, run `npm test` in the Todos directory. [actions.mamba](actions.mamba) uses Node's test runner and a trusted context. No database, browser or running candidate is required.

The first test records which owner and trimmed title reach the repository and checks 400 versus 409 responses. The other tests mock Task methods. One pauses a query to distinguish shared reads from later requests. Another forces a guarded write to fail despite a matching recent record. The last counts query builds and actual reads independently.

If only the deployed action URL fails, check [the smoke probe](../deploy/) and [the route registrations](../app.mamba). Direct function calls in this suite bypass HTTP session verification.
