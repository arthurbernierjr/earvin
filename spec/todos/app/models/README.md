# Browser task models

[Todo.mamba](Todo.mamba) holds the public fields `id`, `title`, `done` and `revision`. A toggle uses its latest revision. A rename accepts the revision from the open editor. Both wait for the saved row before updating the model.

[TodoList.mamba](TodoList.mamba) owns membership and ordering. Create inserts the returned row first, remove waits for confirmation, and refresh replaces the collection. Filtering returns existing models so the row can still act on the selected task.

For storage and concurrency, follow the [actions](../../api/) into the [server repository](../../models/). The owner and Wardell record ID stay there.
