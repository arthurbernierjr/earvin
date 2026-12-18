# Earvin example applications

Each directory is a complete application with its own npm scripts, lockfile, Earvin manifest and candidate smoke check. The [planning fixtures](../tests/fixture.mamba) copy an application into a temporary Git repository so the CLI can inspect a real project with a clean history.

| To investigate | Start here | Follow it into |
| --- | --- | --- |
| How Kofu verifies an anonymous task owner | [Todos](todos/) | [The server entry](todos/main.mamba) and [task actions](todos/api/) |
| How two tabs handle a stale rename | [The task editor](todos/app/komponents/) | [Guarded revisions](todos/models/) |
| How an authenticated menu turns into a receipt | [Goat Cafe](goat-cafe/) | [API routes](goat-cafe/routes/), [cart operations](goat-cafe/services/) and [receipt data](goat-cafe/views/) |
| What a new candidate must serve | [Todos smoke check](todos/deploy/) | [Cafe smoke check](goat-cafe/deploy/) |

Use Node 24 and run `npm ci` and `npm test` inside the chosen app. The default tests run without an external database. For a browser session, follow that app's build and startup instructions. The example hostnames in the manifests are for planning.

When editing a fixture, review the parent [planning](../tests/planning.mamba) and [portable release](../tests/portable.mamba) tests too. They make targeted edits to source text, including the cafe manifest's fourth line and page headings in both apps. Keep generated builds, installed packages, local database files and secrets outside the committed example.
