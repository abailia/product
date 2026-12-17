[Home](../README.md) / [Science & Methodology](README.md) / Macronutrients

# Three meanings of a percentage

A 25% segment of a plate, a 25% contribution to food energy, and a 25% share of estimated fuel use describe different quantities. Start by identifying what counts as 100%.

| View | What counts as 100%? |
| --- | --- |
| Plate guide | The area of the visual food-group guide |
| My Day · Food | Calculated energy from available carbohydrate, fat, and protein in qualifying food entries |
| My Day · Estimated expenditure | Energy allocated across three fuels by the reference profiles for included intervals |

## Read the six tracks

In **My Day → Day Summary → Macronutrients → Share of energy**, each row corresponds to one macronutrient. Read the food column vertically to see the food distribution. Read the expenditure column vertically to see the estimated fuel distribution. The expenditure heading identifies whether elapsed background estimates are included.

A complete column totals 100%, subject to display rounding. The two values in a row do not need to add up to 100% or match each other. Empty tracks can mean no entries, missing nutrient information, or no positive energy total from which to calculate a share.

## Food energy shares

For this chart, abailia applies 4 kcal/g to **available carbohydrate**, 9 kcal/g to fat, and 4 kcal/g to protein. It divides each contribution by the sum of these three contributions.

Where a compatible source reports total carbohydrate by difference and supplies usable fiber data, the app can subtract fiber for this calculation. If the source already reports available carbohydrate, fiber must not be subtracted again. A total-carbohydrate figure on its own may be insufficient. The original recorded amounts are retained.

### Worked example

Suppose a food record reports 60 g of carbohydrate by difference, including 10 g of fiber, plus 20 g of fat and 30 g of protein. Assume the source supports this calculation.

| Component | Amount used | Energy contribution | Share |
| --- | --- | --- | --- |
| Available carbohydrate | 60 − 10 = 50 g | 50 × 4 = 200 kcal | 40% |
| Fat | 20 g | 20 × 9 = 180 kcal | 36% |
| Protein | 30 g | 30 × 4 = 120 kcal | 24% |
| **Total for this chart** | | **500 kcal** | **100%** |

A carbohydrate amount of 60 g can therefore appear beside a percentage calculated using 50 g. This convention is specific to the chart. Do not use it to determine medication doses.

## Why the calorie figures can differ

The food record can supply an energy value independently of these three components. Food-specific factors, fiber, other energy sources, and label rounding can all affect the comparison. The macro chart does not overwrite the recorded food energy.

There is a second distinction within abailia. **Moments** uses the recorded carbohydrate, fat, and protein amounts for its calorie breakdown of logged meals. **My Day** uses available carbohydrate for its food share and can include planned meals. Check both the carbohydrate basis and the set of meals before comparing charts.

## Estimated fuel use

On the expenditure side, the app uses a reference distribution for each eligible interval. It weights that distribution by the interval’s estimated energy.

For example, suppose two intervals contribute 120 and 60 kcal, with illustrative carbohydrate shares of 60% and 30%. The combined carbohydrate contribution is 72 + 18 = 90 kcal. The combined share is **90 ÷ 180 = 50%**. Taking the simple mean of the two percentages would give 45% and would give the smaller interval too much weight.

A reference distribution cannot establish how much fat a person oxidized during exercise or how much carbohydrate came from a particular meal. Even laboratory estimates of substrate oxidation require physiological measurements and assumptions. The difference between the two columns is not a recommendation to eat or exercise more.

[Why a percentage may be blank](../help-center/estimates.md#an-empty-macronutrient-track) · [How intervals are estimated](energy.md)

## Sources

- FAO. [Food energy conversion factors, chapter 3](https://www.fao.org/4/Y5022E/y5022e04.htm). General and food-specific factors.
- Simonson and DeFronzo. [Indirect calorimetry and its interpretation](https://pubmed.ncbi.nlm.nih.gov/2180312/). Physiological measurement and limitations.
- [Full references and the scope of each source](references.md)
