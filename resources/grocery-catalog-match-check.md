# Grocery Catalog Match Check: A Store Team Worksheet

A recipe might say "two cups of berries" while your catalog sells berries by the package. Before giving shoppers a store-specific list, test whether each ingredient maps to a product they can actually find. Copy the table below for one recipe at one store. A catalog manager should resolve uncertain matches; a shopper should make the final substitution choice.

## Copyable match and aisle check

Use one row per ingredient and keep the source timestamp. If an ingredient needs more than one product, use separate rows and explain the quantity. Do not treat a missing feed value as proof that an item is in stock.

| Ingredient and recipe quantity | Store and test date | Matched product ID and pack size | Packages suggested | Aisle or department source | Price and availability source time | Uncertainty or proposed substitute | Owner and next check | Shopper display decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ____ | ____ | ____ | ____ | ____ | ____ | ____ | ____ | show / hold / ask staff |
| ____ | ____ | ____ | ____ | ____ | ____ | ____ | ____ | show / hold / ask staff |
| ____ | ____ | ____ | ____ | ____ | ____ | ____ | ____ | show / hold / ask staff |

The final column is a human decision. **Show** means the product match is clear enough for the test. **Hold** means staff must correct a missing or misleading match first. **Ask staff** means the list can explain the uncertainty and offer a help path. None of these labels guarantees shelf stock or checkout price.

## Fictional two-item example

This is a made-up store, recipe and catalog. The package counts illustrate how the check works; they are not a claim about a live grocer.

| Ingredient and recipe quantity | Store and test date | Matched product ID and pack size | Packages suggested | Aisle or department source | Price and availability source time | Uncertainty or proposed substitute | Owner and next check | Shopper display decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Strawberries, 2 cups | Riverside, Dec 10 | STR-16, 16 oz pack | 1, subject to recipe yield check | Produce map checked Dec 9 | Feed checked Dec 10 at 8 a.m. | Cup-to-pack yield varies; show pack size and let shopper adjust | Produce lead verifies pack and aisle today | ask staff |
| Pasta, 12 oz dry | Riverside, Dec 10 | PAS-16, 16 oz box | 1 | Aisle 4 map checked Dec 10 | Feed checked Dec 10 at 8 a.m. | List needs 12 oz; one box contains extra | Catalog lead confirms ID today | show |

The berries row remains uncertain because volume and weight do not give one reliable package count for every product. The pasta row can show one box, while making clear that the recipe will not use the whole package. If either product is unavailable, do not silently swap it for a different size or ingredient.

## Run the test with the store team

1. **Pick one location and one meal.** Record the current catalog export and store map used for the test.
2. **Match every ingredient.** Check product IDs, units and pack sizes. Flag any match that depends on an assumption about yield, dietary suitability or availability.
3. **Walk the aisle.** Have someone find the listed items using only the shopper view. Note wrong departments, changed shelves and confusing product names.
4. **Test an unavailable item.** Show the shopper what is uncertain and let them choose a suitable alternative or ask staff. Have a person review dietary and ingredient differences.
5. **Assign corrections.** Give each wrong match or stale aisle an owner and a next check time. Repeat the same test after the catalog or map changes.

Count corrected matches and help requests during the test. A higher basket size or more sales would be an outcome to measure later, not a promise this worksheet makes.

## Where a grocery app fits

The [GatherCart sample app](https://launchautomation.ai/experience/gathercart) shows a recipe or party plan becoming a store list, with shopper, help desk and manager views. It uses a fictional store and sample data. Its public demo does not prove a live catalog connection, shelf stock, checkout pricing or a completed integration at your store. Those inputs, update times and staff responsibilities need to be agreed and tested for a production build.

For the shopper-side journey, use the [recipe-to-shopping-list guide](https://launchautomation.ai/guides/recipe-to-shopping-list-grocery-store). This worksheet focuses on the store team's product-match and aisle checks before that journey is used with real customers.

Use the [short GatherCart demo exercise](demo-walkthroughs-by-business-task.md#when-a-recipe-has-to-match-the-shelf) to try the same review with a fictional shopper and a moved product before testing a live store.
