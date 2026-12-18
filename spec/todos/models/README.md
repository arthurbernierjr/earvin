# Stored tasks and revisions

[Task.mamba](Task.mamba) declares the Wardell fields. [Todos.mamba](Todos.mamba) translates between those records and public rows. For example, a record with `__v` equal to 0 reaches the browser as revision 1. A change must match both the owner and the public task ID before Wardell can accept its revision.

Three maps serve different purposes within one application.

| Map | What it holds | When it stops helping |
| --- | --- | --- |
| `pending` | One list promise per viewer | The next turn closes the batch before querying. Each caller receives fresh public objects. |
| `plans` | Up to 64 owner-specific query definitions | Eviction requires rebuilding the query. Every batch still reads the database. |
| `recent` | Up to 64 records returned by writes | Concurrent edits can each use the same snapshot. A successful edit replaces it. A conflict removes only the failed snapshot. One 30-second timer clears the map. |

Even a matching hint must pass a guarded database revision. A conflict returns no saved row and triggers a 409 in [the actions](../api/). Removal first revises the target inside a transaction, then deletes by the internal ID. See [the repository tests](../tests/actions.mamba) for competing reads and rejected writes.
