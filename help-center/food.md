[abailia](../README.md) / [Help Center](README.md) / Nutrition and portions

# Find a food and correct its nutrition information

Choose the record you want to change. To correct one meal, start from its date in **My Day**. To change the nutrition source used for future portions of a packaged food, open **Food Details**. To change the foods available in search, use **Food Catalog** in Settings.

[Find a food](#find-a-food) · [Correct a portion](#correct-a-portion) · [Use a package label](#use-a-package-label) · [Missing values](#record-an-item-with-missing-values) · [Estimates](#control-estimates) · [Full catalog](#manage-the-full-food-catalog)

## Find a food

1. Open **Nutrition → Open Food Management**. When ingredients are already saved, look for **Manage ingredients** with a saved count.
2. Select **Catalog** to search beyond **Saved**. Enter a short food name or the catalog ID. Clear category or preparation filters if the results are too narrow.
3. Compare the brand and preparation. Check cooked versus raw, drained versus undrained, and whether the listed food already includes oil or sauce.
4. Open **Food Details**. Read the amount above the nutrient values, the selected **Portion** and **Data Source**. Tap **All nutrients** for additional information. **Copy ID** copies the record identifier for a data question.

If you want to put one food on the schedule immediately, use [Find food in catalog](../guide/quick-add.md#choose-a-meal-and-time) under **Adding Food Quickly**. If there is no match, you can [enter the food manually](../guide/quick-add.md#enter-a-food-manually).

## Correct a portion

In **My Day**, select the original date. Tap the pencil next to the food in **My Schedule**. For a day that has started, you can also expand **Review day**, find the meal under **Food and drinks** and tap **Edit food entry**. An upcoming repeat can offer **Edit this occurrence**.

| Type of entry | What to change | How to finish |
| --- | --- | --- |
| Plate with ingredients | In **Meal Summary**, tap the pencil beside the ingredient. Enter the corrected weight, volume or number of servings. | Tap **Edit Portion**, review the revised totals and use **Save changes** under **Edit in My Day**. |
| Single catalog food | Tap **Change catalog portion**, check the unit and enter the amount consumed. | Confirm the portion and tap **Save changes** in the food editor. |
| Manually entered food | Check the values you entered for the whole portion. If you entered nutrition for a full sandwich but ate half, use the values for half. | Save the corrected entry. The app cannot infer a new portion from a change to the name alone. |

<p><img src="../guide/images/screens/ingredients.png" width="354" alt="Meal Summary lists salmon, brown rice and broccoli, each with a pencil on its right."></p>

*For a change to rice alone, use the pencil on the Brown rice row. Verify the other two ingredients remain unchanged.*

Reopen the same date and verify that the entry appears once with the corrected amount. If the editor shows only the recipe options **Save Plate** and **Save as New Plate**, reopen the meal from its date in My Day. The recipe editor saves a reusable version.

### Why the top row still shows the old amount

<p><img src="../guide/images/screens/double.png" width="354" alt="Potato, boiled has a fixed per 100 g line at 87 kcal. With Portion set to 200 g the summary is 174.0 kcal."></p>

*The catalog still gives values per 100 g. The recalculated line below the input describes 200 g.*

Doubling this portion changes 87 kcal to 174 kcal. The general 2,000-calorie reference stays the same. See [how to distinguish the reference amount from the serving](../science/food.md#interpret-a-label-in-context).

## Use a package label

For a product with a different formulation, check the brand, flavor and serving size on the current package first. Suppose the label lists one 40 g bar with 180 kcal, 24 g total carbohydrate, 8 g fat and 3 g protein.

1. Open the matching catalog item and tap **Enter nutrition from label**. If a label already exists, choose **Edit nutrition from your label**.
2. Choose **Weight**, **Volume** or **Servings** to match the label. Use the units shown in the editor. For this metric example, select **Weight** and enter **40** for **Label reference amount (g)**.
3. Enter a **Serving label** such as *bar* if useful. Copy the energy, total carbohydrate, fat and protein values from the same column. Leave an unlisted field blank.

<p><img src="../guide/images/screens/label.png" width="354" alt="Nutrition from your label with Weight selected, reference amount 40 g, serving label bar, 180 kcal, 24 g carbohydrate, 8 g fat and 3 g protein."></p>

*Enter values for one reference serving. If you ate two bars, change the portion after saving this reference.*

4. Tap **Preview your label**. Verify the amount and each nutrient. Mixing the per-package and per-serving columns will cause incorrect totals.
5. Tap **Save and use your label**. On a future visit, use **Use catalog nutrition** or **Use your label** to switch sources.

<p><img src="../guide/images/screens/label-review.png" width="354" alt="Your label preview for one 40 g bar with Save and use your label and Cancel label entry."></p>

*The personal label is saved separately. Previously saved meals keep their recorded values.*

If a bottle contains two servings and you drank half, the amount consumed is **one serving**. Entering the full bottle and multiplying it by two would overstate the amount.

## Record an item with missing values

If you know only the name and time, use **Enter food manually**. Check the confirmation line, then choose **Log without nutrition** for an eaten item or **Add without nutrition** for a planned item. A meal with partial information can contribute some values while others remain unknown.

If an entry explicitly asks for missing values before confirmation, review the source and portion. Enter zero only when the source supports zero. [Understand a subtotal marked Known calories](estimates.md#energy-balance-is-unavailable).

## Control estimates

Open **Settings** and scroll to **Nutrition**. Turn on **Use estimates for missing nutrition data** to allow eligible gaps to be filled from comparable foods. Turn it off to leave unsupported values unknown. Existing entries retain their saved values.

<p><img src="../guide/images/screens/preferences.png" width="354" alt="Settings with the Nutrition switch Use estimates for missing nutrition data enabled beneath Appearance."></p>

*An enabled switch permits estimates when a suitable comparison food exists. It cannot guarantee a value for every nutrient.*

In **Food Details**, **Don’t use estimates for this entry** leaves that item’s unsupported values unknown. **Use estimates for this entry** restores eligible estimates if the preference allows it. Review source details for **Estimated** or **Verified for this product** before relying on an individual value.

## Manage the Full Food Catalog

1. Open **Settings → Food Catalog**. Check which catalog is active.
2. Choose **Download Full Catalog** or **Update Full Catalog**. If **Wi-Fi Only** is on, connect to Wi-Fi.
3. Keep abailia open while it prepares the catalog. If the transfer pauses, tap **Resume**.
4. Return to **Food Management → Catalog** and repeat the search without filters.

**Remove Full Catalog** frees the space used by the optional catalog and returns search to Standard. Saved ingredients and meals remain. A new search may no longer find a product that was available only in Full.

## References and support

[Report a food data issue](contact.md#report-a-food-data-issue) · [Portion calculations and conversions](../science/food.md) · [FDA guide to the Nutrition Facts label](https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label) · [USDA FoodData Central](https://fdc.nal.usda.gov/)

---

[All help topics](README.md) · [Product Guide](../guide/README.md) · [Contact support](../help-center/contact.md)
