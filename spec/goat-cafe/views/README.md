# Menu and receipt JSON

These functions shape records for the API. The browser markup lives in [app/kofu](../app/kofu/).

| Function | Caller | What the dish contains |
| --- | --- | --- |
| `listed` | Menu list | A category object, dollar price and menu revision |
| `detail` | Single item endpoint | A category ID, dollar price and menu revision |
| `snapshot` | First addition to a cart | A category ID and the integer price in cents retained on the order |
| `menuItem` | Receipt line | The saved dish with a dollar price and no menu revision |

[menu.mamba](menu.mamba) defines those four shapes. [receipt.mamba](receipt.mamba) converts each line subtotal and the order's summed cents into dollar amounts. The browser can render yesterday's bill even if today's menu changed.

For a new public list field, also update the [menu controller](../controllers/menu.mamba) so the comparison used to reuse encoded responses sees the change. For a new receipt field, decide whether it must be captured when the dish first enters the cart.
