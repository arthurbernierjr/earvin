# Task board

Start with [routes.mamba](routes.mamba). Both server rendering and browser hydration use this route tree. The root page shows All. The two filter URLs map `active` and `done` to the labels used by [the shared filter](../shared/todos.mamba).

The [page](pages/) keeps a [TodoList](models/) in the router store. Changing filters reuses that collection. A hard refresh goes back through the server loader. If a task appears missing, check the URL and the collection separately. A completed task should disappear from Active while still contributing to the completion count.

[TodoRow](komponents/) handles individual tasks. [style.css](style.css) is imported by [the client entry](../client.mamba). When editing the row markup, check the completed title, keyboard focus, and a rename conflict with a long title.
