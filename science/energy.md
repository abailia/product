[abailia](../README.md) / [Calculations and sources](README.md) / Energy expenditure

# How a scheduled activity becomes an energy estimate

A scheduled walk has two useful energy figures. One estimates the total energy used during those minutes. The other estimates how much that total would change if the walk replaced another activity. To compare two plans, calculate both over the same interval.

[Worked example](#worked-example) · [Include REE](#what-the-app-adds-under-include-ree) · [Sources of uncertainty](#where-uncertainty-enters)

## Start with the interval

In **Activities → Review Schedule**, read the start, duration and end time. Verify that the chosen activity describes what happened. If a 30-minute outing included 10 minutes seated, a calculation for 30 minutes of continuous walking will overstate time spent walking.

<p><img src="../guide/images/screens/appointment.png" width="354" alt="Walk the dog is scheduled from 4 PM to 4:30 PM, with 30 in the duration field."></p>

*The time fields establish a 30-minute interval. The task selected in the catalog determines which activity reference is used.*

### Terms used in the calculation

| Term | Meaning in this explanation |
| --- | --- |
| **BMR** · basal metabolic rate | The daily rate predicted for standardized basal conditions. |
| **PAR** · physical activity ratio | The cost of a task per unit time divided by basal expenditure over the same time. |
| **PAL** · physical activity level | Total daily expenditure divided by daily basal expenditure in the FAO framework. It describes a full day. |
| **REE** · resting energy expenditure | A physiological term for expenditure at rest. The app’s **Include REE** setting covers additional background intervals, described below. |

## Estimate one interval

For adults, abailia uses weight-based Schofield equations reported in Table 5.2 of the FAO/WHO/UNU consultation report. The reference equation depends on sex and age band, with adult bands of 18–29, 30–59 and 60 years or older. The weight input is in kilograms.

**Gross interval energy (kcal) = predicted BMR (kcal/day) × PAR × duration (minutes) ÷ 1,440**

Dividing by 1,440 converts a daily basal rate to a minute rate. The duration uses actual minutes. A daylight saving transition can change how many minutes fall in a local journal date.

### Worked example

For a fictional 35-year-old woman weighing 65 kg, use the female equation for ages 30–59. To make the calculation reproducible, this comparison uses the published mean ratios for **walking slowly** and **sitting quietly** in Annex 5. A specific catalog task such as walking a dog may use a different reference.

| Quantity | Calculation | Estimate |
| --- | --- | --- |
| Daily basal rate | 8.126 × 65 + 845.6 | 1,373.79 kcal/day |
| 30 minutes walking slowly | 1,373.79 × 3.0 × 30 ÷ 1,440 | 85.9 kcal |
| 30 minutes sitting quietly | 1,373.79 × 1.2 × 30 ÷ 1,440 | 34.3 kcal |
| Change if walking replaces sitting | 1,373.79 × (3.0 − 1.2) × 30 ÷ 1,440 | 51.5 kcal |

The walk accounts for **85.9 kcal** over the interval. Replacing the seated interval increases the estimate by **51.5 kcal**. The calculation rounds each final result separately. Subtracting the two rounded display values gives 51.6 kcal, which explains the apparent 0.1 kcal discrepancy.

The walking estimate already includes basal expenditure for those minutes. Adding another 30 minutes of basal energy would count that component twice.

## What the app adds under Include REE

<p><img src="../guide/images/screens/energy.png" width="354" alt="Day Summary labels energy out as scheduled activities and elapsed REE. REE included appears under the totals."></p>

*Read the second line of the expenditure card to see whether background time contributes.*

1. Explicit activity intervals take precedence in the schedule calculation.
2. With **Include REE** enabled, eligible background time fills intervals outside those activities. It can include sleep, quiet rest and modeled routines such as preparation and travel.
3. For today, that background estimate stops at the current time. For a future date, none of that background time has elapsed. The interval model adds no separate allowance for the thermic effect of food.

At noon a 4 p.m. walk can already appear in the scheduled activity total. The background period from noon to 4 p.m. has yet to accrue. Checking again at 3 p.m. can therefore produce a different total with no edits to the schedule. [Compare the screens in the app](../help-center/estimates.md#energy-out-changes-while-the-schedule-stays-the-same).

## Where uncertainty enters

- **Profile inputs.** Adults with the same age, reference sex and weight can differ in body composition and measured expenditure. This specific basal equation uses weight and omits height.
- **Activity match.** A task may use a direct match or a comparable reference. Pace, load, slope and pauses can materially change the cost. Intellectual work categories describe context and cannot quantify mental fatigue or brain glucose use.
- **Time coverage.** Planned and actual durations can differ. Check completed intervals, missing sleep times and conflicts before comparing two days.

The app’s background subtotal has a broader scope than measured resting expenditure. Adult examples cannot establish energy requirements for children or individual clinical needs during pregnancy, lactation, illness or recovery.

[Review a journal](journal-review.md) · [Interpret fuel estimates](macronutrients.md#estimated-fuel-use)

## Sources

- FAO/WHO/UNU. *Human energy requirements* (2004). [Chapter 5, particularly Table 5.2](https://www.fao.org/4/y5686e/y5686e07.htm) and [Annex 5, Energy costs of activities](https://www.fao.org/4/y5686e/y5686e0e.htm). The latter page contains several annexes. Search for “Walking slowly.”
- National Academies of Sciences, Engineering, and Medicine. *Dietary Reference Intakes for Energy* (2023). [Chapter 4, components of energy expenditure](https://www.nationalacademies.org/read/26818/chapter/6).
- [Annotated bibliography and evidence limits](references.md)

---

[Product Guide](../guide/README.md) · [Help Center](../help-center/README.md) · [Contact support](../help-center/contact.md)
