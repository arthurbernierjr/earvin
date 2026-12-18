# Cart operations

[Cart.mamba](Cart.mamba) works on the unpaid [Order](../models/Order.mamba) for the customer supplied by the [orders controller](../controllers/orders.mamba). Reading the cart can create that order. Reading paid history leaves it alone.

Follow a burger through three operations.

1. **Add** looks up the current dish. The first unit captures its name and price. Another addition checks that the dish still exists and increments the original line at the quoted price.
2. **Change** sets an absolute quantity on an existing line. Zero removes it. Adding it later captures a fresh quote. Edits can retry up to three times against the same unpaid order if another write wins.
3. **Checkout** requires a nonempty cart and makes one guarded attempt to mark it paid. A competing checkout can receive a 409. Check history before submitting again if the response was lost.

The [HTTP suite](../tests/cafe.spec.mamba) races two additions and two checkouts. Both additions must survive, and only one checkout may succeed.
