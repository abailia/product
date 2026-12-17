[abailia](../README.md) / [Calculations and sources](README.md) / Macronutrients

# Read the six macronutrient bars in My Day

Go to **My Day → Day Summary → Macronutrients → Share of energy**. Read each column from top to bottom. Carbs, fat and protein divide the energy in that column into three shares. The horizontal pairs let you compare two distributions.

<p><img src="../guide/images/screens/macros.png" width="354" alt="The food column shows 47.5%, 31.5% and 21.0%. The expenditure column shows 40.0%, 50.0% and 10.0%."></p>

*Both columns total 100%. The two carbohydrate bars describe different totals, so there is no reason for them to match or add to 100%.*

[Food calculation](#food-energy-shares) · [Worked example](#worked-example) · [Missing percentages](#when-an-amount-has-no-percentage) · [Estimated fuel use](#estimated-fuel-use)

## Three different percentages

| Where the percentage appears | What represents 100% |
| --- | --- |
| **Nutrition → Plate guide** | The illustrated plate area allocated to food groups |
| **My Day → Food** | Calculated energy from available carbohydrate, fat and protein in the food entries included in this view |
| **My Day → Scheduled activities & elapsed REE** | Estimated energy distributed across three fuels by reference profiles for the included intervals |

<p><img src="../guide/images/screens/guide.png" width="354" alt="The Plate guide divides a visual plate into 50% vegetables, 25% carbohydrate foods and 25% protein foods."></p>

*A food in the protein quarter can also supply fat. A quarter of the plate does not imply a quarter of the calories.*

## Food energy shares

For this chart, abailia uses **4 kcal/g of available carbohydrate**, **9 kcal/g of fat** and **4 kcal/g of protein**. Each percentage is the component’s energy divided by the sum of all three contributions, multiplied by 100.

For a compatible source that reports carbohydrate by difference and provides suitable fiber data, the app can subtract fiber to estimate available carbohydrate. If the source already reports available carbohydrate, subtracting fiber again would understate the result. The original recorded amount is retained.

### Worked example

The first screenshot shows 200 g of carbohydrate alongside a 47.5% food share. Suppose the source supports subtraction of 10 g of fiber from those 200 g. The chart uses **190 g** of available carbohydrate. The other recorded amounts are 56 g of fat and 84 g of protein.

| Nutrient | Energy calculation | Share |
| --- | --- | --- |
| Available carbs | (200 − 10) × 4 = 760 kcal | 760 ÷ 1,600 = **47.5%** |
| Fat | 56 × 9 = 504 kcal | 504 ÷ 1,600 = **31.5%** |
| Protein | 84 × 4 = 336 kcal | 336 ÷ 1,600 = **21.0%** |
| **Total** | 760 + 504 + 336 = **1,600 kcal** | **100%** |

Using 200 g directly in the calculation would give a different total and change all three percentages. Use this explanation to read the chart. Do not use these figures to calculate medication doses.

## When an amount has no percentage

<p><img src="../guide/images/screens/empty.png" width="354" alt="Food amounts remain visible, but the food percentage for each nutrient is a dash. Text explains that carbohydrate details are missing."></p>

*A missing carbohydrate basis prevents the app from establishing the combined food energy used for all three shares.*

The right-hand column has its own inputs. It can remain complete when food is missing, or be unavailable when the food column is complete. A percentage also needs a positive total. [Check which input is missing](../help-center/estimates.md#an-empty-macronutrient-track).

## Why the calorie figures can differ

The energy value on a food record can come from the source independently of the chart. Food-specific factors, fiber, other sources of energy and label rounding can all change the relationship. The agreement with the 1,600 kcal schedule in this example is incidental.

**Moments** uses recorded carbohydrate, fat and protein amounts for its breakdown of logged meals. **My Day** uses available carbohydrate for its food percentage and can include plans. To compare the views, first match the meals and then check the carbohydrate basis.

## Estimated fuel use

The right-hand column assigns an illustrative fuel distribution to each eligible interval and weights it by the interval’s estimated energy. Consider two intervals.

| Interval | Energy and carbohydrate share | Carb energy |
| --- | --- | --- |
| A | 120 kcal × 60% | 72 kcal |
| B | 60 kcal × 30% | 18 kcal |

Together the intervals contribute 90 kcal from carbohydrate out of 180 kcal, or **50%**. Averaging 60% and 30% directly would give 45% and give too much weight to the smaller interval.

The reference profiles cannot identify how much fat a person oxidized or which meal supplied the energy for a walk. A difference between columns cannot establish a deficiency or determine what someone should eat next.

[How an activity interval is estimated](energy.md) · [Review the scope of a day](journal-review.md)

## Sources

- FAO. [Food energy conversion factors, chapter 3](https://www.fao.org/4/Y5022E/y5022e04.htm). General and food-specific factors.
- Simonson and DeFronzo. [Indirect calorimetry and its interpretation](https://pubmed.ncbi.nlm.nih.gov/2180312/). Physiological measurement and limitations.
- [Full references and the scope of each source](references.md)

---

[Product Guide](../guide/README.md) · [Help Center](../help-center/README.md) · [Contact support](../help-center/contact.md)
