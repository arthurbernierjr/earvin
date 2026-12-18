# Loading the menu

[menu.mamba](menu.mamba) contains seven sections and 22 dishes. Each section specifies its name, display rank and dishes. Each dish supplies its name, emoji and price in cents. For example, the burger's 595 becomes $5.95 in the public menu.

[seed.mamba](seed.mamba) finds or creates a category by name, then a dish by category ID and name. Changing a price and running `npm run seed` from the cafe root updates the matching dish. Renaming a dish or moving it into another category can leave both versions on the menu. The seed never deletes unlisted rows or rewrites existing order quotes.

[createCafe](../app.mamba) seeds a temporary store on boot. For a configured database, explicitly seed the intended store. PostgreSQL runs the menu setup in a transaction. If changing the catalog, review the dish count, first item and sample receipt in [the HTTP tests](../tests/cafe.spec.mamba).
