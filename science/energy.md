[Home](../README.md) / [Science & Methodology](README.md) / Energy expenditure

# Estimating energy expenditure

abailia estimates the energy associated with an interval from a predicted basal rate, a reference activity ratio, and elapsed time. This approach can help compare possible schedules. It cannot measure an individual’s metabolism.

## Four terms worth separating

| Term | Meaning |
| --- | --- |
| **BMR** · basal metabolic rate | Energy expenditure under standardized basal conditions. The app predicts a daily value from an equation. |
| **PAR** · physical activity ratio | Energy cost per unit time for a task divided by basal energy expenditure over the same duration. |
| **PAL** · physical activity level | In the FAO framework, the ratio of total daily energy expenditure to daily basal energy expenditure. One task’s ratio cannot describe the whole day. |
| **REE** · resting energy expenditure | In physiology, energy expenditure at rest. The app’s **Include REE** setting covers a broader set of background intervals, explained below. |

## Estimate one interval

The adult model uses the weight-based Schofield equations reported in Table 5.2 of the FAO/WHO/UNU consultation report. The app selects the equation by reference sex and age band (18–29, 30–59, or 60 and over), using body mass in kilograms. The reported equations are population predictions. Individual error can be substantial.

**Gross energy for an interval (kcal) = predicted BMR (kcal/day) × PAR × duration (minutes) ÷ 1,440.**

The 1,440 minutes convert a daily basal rate to a per-minute rate. An interval contributes its actual duration. A local day that includes a daylight saving transition can contain more or fewer than 1,440 minutes.

### Worked example

Consider a fictional 35-year-old woman weighing 65 kg. For this demonstration, use the female 30–59 equation and the female mean PAR for walking slowly in Annex 5. The ratios come from the published reference tables. The activity selected in the app may use a different match.

| Step | Calculation | Estimate |
| --- | --- | --- |
| Daily basal rate | 8.126 × 65 + 845.6 | 1,373.79 kcal/day |
| Walking slowly for 30 minutes | 1,373.79 × 3.0 × 30 ÷ 1,440 | 85.9 kcal |
| Sitting quietly for the same time | 1,373.79 × 1.2 × 30 ÷ 1,440 | 34.3 kcal |
| Difference if walking replaces sitting | 1,373.79 × (3.0 − 1.2) × 30 ÷ 1,440 | 51.5 kcal |

The figure for walking includes the energy associated with being alive during those minutes. Adding another 30 minutes of basal expenditure would count part of the interval twice. The **51.5 kcal** comparison depends on what the walk replaces. Values are rounded after calculation.

## What the app adds under Include REE

The setting covers elapsed background intervals such as sleep, quiet rest, and selected everyday routines. Some modeled intervals can involve movement, including preparation or travel. Clinical REE has a narrower meaning. Do not use the app’s background subtotal as a measured resting metabolic rate.

For a schedule-based summary, explicit activity windows take precedence. The app adds eligible background time outside those windows up to the current time for today. A future date has no elapsed background time. The model does not add a separate thermic effect of food allowance to the interval calculation.

A 30-minute walk scheduled for this evening can therefore appear in the activity total this morning. The afternoon’s background estimate has yet to accrue. This is why the schedule difference can change even when no new meals are added.

## Where uncertainty enters

- **Person.** Two adults with the same age, reference sex, and weight may differ in body composition, health status, and measured energy expenditure. Height is not an input to this particular weight-based equation.
- **Task.** A catalog entry may match a directly described task, a broader group, or a comparable activity. Pace, gradient, load, and pauses can materially change energy cost. The number of named tasks does not represent the number of independently measured activities.
- **Time.** Scheduled duration can differ from time spent. A gap in the timeline can leave expenditure incomplete. Overlapping tasks cannot justify counting the same minutes twice.
- **Context.** The intellectual activity category helps describe how time was spent. It does not quantify cerebral glucose use, stress, or cognitive load.

Do not extrapolate an adult equation to children or use a schedule estimate to set clinical energy requirements during pregnancy, lactation, acute illness, or recovery. The methods described here do not establish validity in those circumstances.

[Review a day](journal-review.md) · [Understand the two macro columns](macronutrients.md) · [Troubleshoot missing estimates](../help-center/estimates.md)

## Sources

- FAO/WHO/UNU. *Human energy requirements* (2004). [Chapter 5, particularly Table 5.2](https://www.fao.org/4/y5686e/y5686e07.htm) and [Annex 5, Energy costs of activities](https://www.fao.org/4/y5686e/y5686e0e.htm). The latter page contains several annexes. Search for “Walking slowly.”
- National Academies of Sciences, Engineering, and Medicine. *Dietary Reference Intakes for Energy* (2023). [Chapter 4, components of energy expenditure](https://www.nationalacademies.org/read/26818/chapter/6).
- [Annotated bibliography and evidence limits](references.md)
