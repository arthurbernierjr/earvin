# Task actions

[todos.server.mamba](todos.server.mamba) exposes five Kofu functions. A server loader can supply context directly. Browser calls go through the session and action routes mounted in [app.mamba](../app.mamba). In both cases the trusted context provides the repository and the viewer ID.

| Action | Client input | Successful result |
| --- | --- | --- |
| `listTodos` | No task data | All of the viewer's public rows |
| `addTodo` | `title` | New task |
| `renameTodo` | `id`, `revision`, `title` | Saved task |
| `setDone` | `id`, `revision`, boolean `done` | Saved task |
| `removeTodo` | `id`, `revision` | True |

Target validation checks for a 36-character string and a positive safe integer revision. The repository still has to match that ID, owner and revision. A 400 points to malformed input. A 409 means the caller needs a fresh list. When changing an export, check the action paths in [earvin.mamba](../earvin.mamba), the [client models](../app/models/) and the [tests](../tests/).
