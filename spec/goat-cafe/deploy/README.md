# Checking a running candidate

Earvin supplies the loopback origin of the candidate to [smoke.mamba](smoke.mamba). To check an already running cafe on port 4100, run `EARVIN_CANDIDATE=http://127.0.0.1:4100 npm run smoke` from the cafe root. Use the actual port and omit the trailing slash.

The probe allows three seconds per request. It checks the readiness endpoint for HTTP 200 and a true `ready` field, looks for the Kofu mount in the home page, and verifies that both browser assets are nonempty and have the expected content types. It also requires an anonymous menu request to return 401. Redirects cannot satisfy these checks.

A 200 with an HTML content type on an asset path can indicate a frontend fallback. Check the build and `WARDELL_KOFU` setting in [app.mamba](../app.mamba). For a failure on the last request, review the [authenticated route group](../routes/api.mamba). Customer operations are covered in the [HTTP suite](../tests/).
