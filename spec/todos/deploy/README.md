# Candidate smoke check

Run `npm run smoke` from the Todos directory with `EARVIN_CANDIDATE` set to the running candidate's loopback URL. For a process listening on port 4100, use `EARVIN_CANDIDATE=http://127.0.0.1:4100 npm run smoke`. Omit the trailing slash.

[smoke.mamba](smoke.mamba) looks for “My tasks” in the response to `/tasks/active`, then posts to the add action without a session and expects 403. It rejects redirects. A missing heading points to the server-rendered page or its loader. An unexpected status on the second request calls for checking the Kofu session and action wiring in [app.mamba](../app.mamba).

The probe runs without a browser. It leaves hydration, authorized edits and persistence to other checks.
