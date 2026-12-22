# Health & Performance Tracker — Power BI Dashboard

## Situation & Task
Fitness and gym operations teams needed an interactive visual report to evaluate member workout distribution, calorie burn efficiency, heart rate intensity, and daily hydration patterns across **565 gym members** segmented by experience levels (`Beginner`, `Intermediate`, `Expert`).

## Action (Tech Stack & Workflow)
* **Tools Used:** Power BI Desktop, Power Query, DAX
* **Data Preparation & Modeling:** Cleaned and formatted the gym member exercise dataset (`gym_members_exercise`) in Power Query, structured age-group and experience-level categories, and built custom DAX measures for average weekly workout frequency, calories burned, and resting vs. active BPM.
* **Interactive Dashboard Design:**
  * Designed custom workout-category cards (`Yoga`, `Strength`, `Cardio`, `HIIT`) displaying member counts, average weekly workout hours, and average calories burned.
  * Added **Experience Level** slicer buttons (`Beginner`, `Expert`, `Intermediate`) for dynamic cross-filtering across all visuals.
  * Built scatter, donut, clustered column, and horizontal bar charts comparing BMI/fat percentage, workout distribution, heart rate metrics, and water intake by age group.

## Result & Key Business Insights
* **Balanced Workout Split:** Total **565 members** were fairly evenly distributed across **Yoga** (153 members, 25.54%), **Strength** (147 members, 25.27%), **Cardio** (140 members, 25.18%), and **HIIT** (125 members, 24.01%).
* **Calorie Burn & Frequency Leaders:** **Cardio** achieved the highest average calorie burn (**234.98 kcal**), followed by **Yoga** (**222.77 kcal**), while **HIIT** showed the highest weekly workout frequency (**4.99 hrs/week**).
* **Cardiovascular & Hydration Trends:** Activity BPM remained consistently near **~143–145 BPM** against resting BPM (**~62–63 BPM**) across all routines, while members **below 40** recorded the highest average daily water intake (~2.75 L) compared to the `40–50` and `51–60` age groups.

## Dashboard Preview
![Health & Performance Dashboard](Dashboard.png)

## Repository Structure
* `FitnessDashboard.pbix` — Power BI Desktop report file with Power Query transformations, DAX measures, and visual layout
* `Dashboard.png` — High-resolution preview of the interactive Health & Performance Tracker
