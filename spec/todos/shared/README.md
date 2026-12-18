# Rules shared by the browser and server

[todos.mamba](todos.mamba) keeps the public row shape, title rules and filter names together. A valid title has 1 to 120 characters after trimming. The forms also use the limit as the input's maximum length. A direct action call still runs server validation, including the type and whitespace checks.

Active includes unfinished tasks and Done includes completed tasks. Every other label shows the whole collection. To add a view, pair the label and predicate here with a URL mapping in [routes.mamba](../app/routes.mamba) and review the page probes in [earvin.mamba](../earvin.mamba).
