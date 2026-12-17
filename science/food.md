[abailia](../README.md) / [Calculations and sources](README.md) / Food composition

# Trace a food value from its source to the meal total

In **Food Details**, read the product description, reference quantity and selected portion together. The reference quantity describes the source data. The selected portion controls the amount that contributes to your meal.

<p><img src="../guide/images/screens/food.png" width="354" alt="Potato, boiled with FDC ID 170438 and 87 kcal per 100 g. The selected portion is 100 g, so the summary also shows 87.0 kcal."></p>

*The reference and selected values match here because both amounts are 100 g. Copy ID identifies the specific record for a food data question.*

[Check the source](#identify-the-food) · [Scale the portion](#scale-the-reference-amount) · [Missing weight](#why-weight-can-be-missing-when-calories-are-known) · [Interpret the label](#interpret-a-label-in-context)

## Identify the food

Scroll to **Data Source** in the food card and compare the description to the portion you actually used. In the example, the USDA record describes boiled potato flesh cooked in the skin without salt. A baked potato, a prepared mashed potato and a raw potato have different reference records.

| Origin of a value | What to verify |
| --- | --- |
| USDA Foundation Foods | Analytical data describe sampled foods. Check preparation and the edible portion. |
| USDA SR Legacy | Historical reference data can draw on several types of evidence. Check that the preparation matches. |
| USDA Branded Foods | Compare brand, market, formulation and serving size with the current package. |
| Personal label | Check the units and the column transcribed from the package. A saved personal label is separate from the catalog profile. |
| Comparable food | Inspect the estimate and the comparison food. Similar names alone do not establish that two preparations are equivalent. |

For a precise question, include the FoodData Central identifier (**FDC ID**), selected amount and units. The optional Full Food Catalog expands the available records. A larger catalog still requires a preparation and product match.

## Scale the reference amount

**Portion value = reference value × selected amount ÷ reference amount**

Use compatible units throughout the ratio. For the potato above, changing the amount to 200 g doubles each scalable value.

<p><img src="../guide/images/screens/double.png" width="354" alt="The same record after changing Portion to 200 g. The selected portion now has 174.0 kcal while the reference still shows 87 kcal per 100 g."></p>

*Read the summary immediately below Portion. The 2,000-calorie reference remains fixed as you change the quantity.*

| Source and portion | Calculation |
| --- | --- |
| 87 kcal per 100 g of boiled potato · 200 g | 87 × 200 ÷ 100 = **174 kcal** |
| 20.13 g carbohydrate per 100 g of the same potato · 200 g | 20.13 × 200 ÷ 100 = **40.26 g** |
| 8 g protein per 170 g serving · 85 g | 8 × 85 ÷ 170 = **4 g protein** |
| 46 kcal per 100 mL · 250 mL | 46 × 250 ÷ 100 = **115 kcal** |

### Why preparation matters

Suppose 75 g of dry grain yields 225 g after cooking in water. A 150 g portion of the cooked batch is two thirds of that batch, equivalent to 50 g of the original dry grain. That ratio applies only to this example. The simplest reliable match for a cooked weight is a corresponding cooked entry. Check whether oil or sauce is included before adding it separately.

### Why weight can be missing when calories are known

The drink in the table supplies 115 kcal by volume. To calculate its mass, the app also needs a supported relationship between weight and volume for that drink. **Converted** indicates a supported conversion. **Not recorded** means the weight was unavailable. A partial plate weight can therefore omit a drink whose calories are included.

In US units, **oz** measures mass and **fl oz** measures volume. Equal fluid volumes of two different foods can have different weights.

## Treat missing data explicitly

A listed zero, a missing field and an estimated amount carry different information.

- A reported zero remains zero.
- A missing value remains unknown unless an eligible source can supply it.
- With **Use estimates for missing nutrition data** enabled, a comparable food may supply an estimate for an eligible gap. [Review or turn off estimates](../help-center/food.md#control-estimates).

For example, a salad has 420 known kcal and an unquantified dressing. Report **420 known kcal, dressing amount unavailable**. A complete meal total cannot be derived from the known subtotal alone.

## Interpret a label in context

Check the serving size, servings per package and whether the figures refer to one serving or the entire container. For a package of two bars with 180 kcal per bar, one bar supplies 180 kcal and the package supplies 360 kcal.

<p><img src="../guide/images/screens/label-review.png" width="354" alt="A personal label preview shows 180 kcal per 40 g bar and a confirmation to save the label."></p>

*Verify the reference amount before saving a label. Enter the amount you actually ate when selecting the portion.*

The 2,000-calorie statement in **Food Details** supplies general labeling context. It does not set the person’s goal or change the portion calculation.

[Enter a personal label](../help-center/food.md#use-a-package-label) · [Compare the energy and macronutrient totals](macronutrients.md#why-the-calorie-figures-can-differ) · [Search USDA FoodData Central](https://fdc.nal.usda.gov/food-search) for FDC ID 170438

## Sources

- [USDA FoodData Central, Data Documentation](https://fdc.nal.usda.gov/data-documentation/) — data types and provenance.
- [FDA, How to Understand and Use the Nutrition Facts Label](https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label) — servings, calories, and the general reference value.
- [National Cancer Institute, Food Record at a Glance](https://epi.grants.cancer.gov/dietary-assessment-primer/profiles/record/) — preparation, amounts, and limitations of self-report.

---

[Product Guide](../guide/README.md) · [Help Center](../help-center/README.md) · [Contact support](../help-center/contact.md)
