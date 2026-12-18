# Cafe records

[User](User.mamba) is a Wardell account with a unique normalized email. Each [Order](Order.mamba) belongs to one account. The unique constraint applies only to unpaid orders so checkout can preserve the original order and leave room for a new cart. History uses the customer, payment state, update time and ID to find paid orders in a stable order.

[Category](Category.mamba) gives each menu section a unique name and display rank. An [Item](Item.mamba) has a unique name within that section and stores its current price in cents. The [seed](../database/seed.mamba) relies on those keys.

[LineItem](LineItem.mamba) is embedded in an order. It records a quantity from 1 through 99 and a snapshot of the dish. The [cart service](../services/) removes the line when the customer chooses zero. To preserve a new field on future receipts, review the embedded snapshot fields, the [menu snapshot function](../views/menu.mamba) and the [receipt formatter](../views/receipt.mamba) together.
