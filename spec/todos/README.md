# Kofu Todos

This Earvin example gives each browser session a private task list. There is no sign-up form. A verified Kofu session identifies the viewer, and Wardell stores that viewer's tasks. A second browser profile gets its own list.

## Run the example

Use Node 24 in this directory. Run `npm ci`, then `npm test` to exercise the actions and repository with test doubles. Run `npm run build` before either `npm run seed` or `npm start`. The seed hook has no sample tasks to insert, but creating the app still loads the compiled router.

For the PostgreSQL configuration in [earvin.mamba](earvin.mamba), supply `POSTGRES_URI`, `SECRET` and `KOFU_SESSION_KEY` through the environment. Use a dedicated development database. Keep the keys stable across restarts to preserve sessions. The manifest lists the production settings and example origin. [deploy](deploy/) explains the separate smoke check against a running process.

[package.json](package.json) defines the scripts and pins Kofu, Wardell, MambaScript and the PostgreSQL driver. npm uses [package-lock.json](package-lock.json) to resolve the full dependency tree and verify package integrity. Keep the two files together. The local build, installed dependencies, environment files, logs and SQLite files are ignored by Git.

## Follow a rename

1. [app.mamba](app.mamba) reads the build selected by [build.mamba](build.mamba), creates one [repository](models/), and passes it to [main.mamba](main.mamba). Each request gets its own verified viewer ID.
2. The [route loader](app/routes.mamba) fetches public task rows for the initial page. [client.mamba](client.mamba) attaches browser behavior to that markup. The [board](app/) keeps its collection when switching filters.
3. Click Edit. The row keeps the starting revision alongside the draft. Save sends the ID, revision and new title to the [rename action](api/). The [shared rules](shared/) trim and validate the title.
4. If another tab saved first, the database rejects the stale edit. The action returns a conflict. Choose **Reload list** to see the saved version. Cancel the old draft before editing that version.

To reproduce the conflict, open the same task in two tabs of the same browser profile. Start editing in both, save one change, then try saving the other. The [action tests](tests/) simulate the server side of this race.
