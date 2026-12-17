[Home](../README.md) / [Science & Methodology](README.md) / Food composition

# Food composition, portions, and missing values

For each item, identify the food, the reference amount, and the amount consumed. An error at any of these steps carries through to the meal total.

## Identify the food

abailia uses food records from USDA FoodData Central. The optional Full Food Catalog expands the range of records available on the device. The origin of a value varies by data type.

| Source | What the figure represents | What to verify |
| --- | --- | --- |
| Foundation Foods | Analytical data for sampled foods, with information on variability | Food description, edible portion, preparation |
| SR Legacy | Historical reference values from several kinds of evidence | Preparation, source date, fit to the current product |
| Branded Foods | Product information drawn from labels | Brand, formulation, market, serving size |
| A personal label | Values transcribed from the package in hand | Product identity, units, serving basis, transcription |
| A comparable food | An estimate for an eligible gap | Whether the source is sufficiently similar for the question being asked |

A FoodData Central identifier (FDC ID) helps distinguish similar descriptions. Record the ID when discussing a questionable result with support. A different ID can indicate a different preparation, product, or data release.

## Scale the reference amount

For a nutrient expressed on a compatible basis, multiply the reference value by the amount used divided by the reference amount. These are illustrative calculations.

| Reference | Amount used | Calculation | Result |
| --- | --- | --- | --- |
| 120 kcal per 100 g | 150 g | 120 × 150 ÷ 100 | 180 kcal |
| 8 g protein per 170 g serving | 85 g | 8 × 85 ÷ 170 | 4 g protein |
| 46 kcal per 100 mL | 250 mL | 46 × 250 ÷ 100 | 115 kcal |

### Why preparation matters

If 75 g of dry grain yields 225 g after cooking in water, 150 g of that cooked batch represents two thirds of the batch, or 50 g of the original dry grain. That equivalence applies to this example only. Yield varies with cooking method and water uptake. Account for added oil or other ingredients separately unless already included in the selected record.

### Why weight can be missing when calories are known

A beverage can provide 46 kcal per 100 mL without specifying a weight. Its energy can be scaled by volume. A mass in grams would require a compatible weight–volume relationship for the food. **Converted** indicates that a supported conversion was used. **Not recorded** indicates that a weight was unavailable. A partial plate weight may exclude items with no verified mass.

In US units, distinguish **oz** (mass) from **fl oz** (volume). A fluid ounce of one food need not weigh the same as a fluid ounce of another.

## Treat missing data explicitly

A reported zero, an absent value, and an estimate have different meanings. For example, if a package lists energy and protein but omits a mineral, the omission supplies no evidence that the mineral is absent.

With **Use estimates for missing nutrition data** enabled, the app can fill eligible gaps from a comparable food when a suitable match exists. An explicit zero is retained. Where no suitable value is available, the gap remains. A verified label for the actual product can be more informative than an estimate.

Consider reporting both the known values and the missing components. A meal with 420 known kcal and one unquantified dressing has a **420 kcal subtotal**. The dressing is still part of the history.

## Interpret a label in context

The serving printed on a US Nutrition Facts label provides the reference amount. Check whether figures are given per serving, per container, or in two columns. The 2,000-calorie statement in Food Details gives general labeling context. It does not set the user’s daily target.

[Enter a label](../help-center/food.md#use-a-package-label) · [Why energy and macro totals can differ](macronutrients.md#why-the-calorie-figures-can-differ)

## Sources

- [USDA FoodData Central, Data Documentation](https://fdc.nal.usda.gov/data-documentation/) — data types and provenance.
- [FDA, How to Understand and Use the Nutrition Facts Label](https://www.fda.gov/food/nutrition-facts-label/how-understand-and-use-nutrition-facts-label) — servings, calories, and the general reference value.
- [National Cancer Institute, Food Record at a Glance](https://epi.grants.cancer.gov/dietary-assessment-primer/profiles/record/) — preparation, amounts, and limitations of self-report.
