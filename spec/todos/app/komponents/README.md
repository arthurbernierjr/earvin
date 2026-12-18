# Editing a task

[TodoRow.mamba](TodoRow.mamba) receives a live Todo model and three values from [TodoPage](../pages/TodoPage.mamba). The page supplies the busy flag, a callback to run one operation at a time, and a removal callback. The row keeps its unsaved text and starting revision locally.

To check that the editor follows the right task, start a rename and add another task above it. The draft should stay on the original row because its key is the task ID. To check conflict handling, change that same task in another tab and save the older draft. After reloading the list, a changed revision disables Save and displays the current title.
