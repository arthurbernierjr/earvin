# Board behavior

[TodoPage.mamba](TodoPage.mamba) serves all three views. Its setup takes the collection from the router store or constructs it from the loader's rows. Events from that collection redraw the count and visible rows.

The page owns the composer draft, pending operation and error message. Each [row](../komponents/) owns its rename draft. A rejected operation releases the busy state and offers **Reload list**. A successful addition from Done replaces the current route with All so the newly created active task appears immediately.

When debugging filtering, compare the route parameter with the page's local filter. The parameter wins when present. The buttons use local state when the page runs without a router.
