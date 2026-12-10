# Vehicle CO₂ Emissions: Analysis and Prediction in R

Regression analysis of rated vehicle CO₂ emissions (g/km) using engine size, fuel consumption, and fuel type. Models are compared with grouped cross-validation and evaluated on vehicle models held out of training.

**Course:** OPIM 5603 Statistics in Business Analytics, University of Connecticut (final group project, Dec. 2026)

**Group 10:** Igor Lopes, Marcelus Lyse-Myrtha, Yadiris Vega, Cliff Weed

**Tools:** R, R Markdown

**Methods:** descriptive statistics, IQR outlier screening, simple and multiple linear regression, VIF, interaction terms, grouped cross-validation, sensitivity analysis

📄 [Full report (PDF)](report/Group10_Final_Report.pdf) · 🎞️ [Final presentation](presentation/Group10_Final_Presentation.pptx)

## Business question

Which vehicle characteristics are most strongly associated with CO₂ emissions, and which regression model predicts them reliably? The answer informs vehicle design, purchasing, fleet management, and emissions reporting.

## Results

| Measure (held-out test set) | Engine size only (M1) | Selected model (M6) |
|---|---|---|
| Test R² | 0.7347 | 0.9965 |
| Test RMSE (g/km) | 31.26 | 3.61 |
| Prediction error reduction | n/a | **88.5%** |

M6 models CO₂ from combined fuel consumption, fuel type, and their interaction.

## Key findings

- **Engine size alone is a rough screen.** It explains about 73% of the variation in emissions, with each extra litre associated with about 37 g/km more CO₂.
- **Fuel consumption and fuel type do most of the work.** Adding them cuts held-out error by 88.5%.
- **The fuel-to-CO₂ slope differs by fuel.** One extra L/100 km is associated with about 23 g/km of CO₂ for gasoline, 27 for diesel, and 16 for E85.
- **Overlapping predictors inflate coefficients.** Including city, highway, and combined consumption together pushed the largest VIF from 8.7 to 4,754, so only combined consumption was kept.
- **M6 was chosen over a more complex model.** A model adding engine size and cylinders (M7) had a slightly lower cross-validation error, but M6 was within one standard error of it with two fewer coefficients.
- **Results are stable.** Restoring repeated rows or removing outliers and influential points changed test RMSE by less than 0.1 g/km.

## Data

The Car CO₂ dataset (7,385 rows, 12 variables) was provided for the course and is **not included** in this repository. It reports Canadian fuel consumption ratings and CO₂ emissions by vehicle configuration. Variable definitions were interpreted using Natural Resources Canada documentation.

Data preparation: 1,104 repeated records were removed, leaving 6,281 unique records. The single natural-gas record was kept for exploration only, so 6,280 records were modeled. Training and test sets were split 80/20 by make and model, so no vehicle model appears in both (4,977 training rows across 1,638 groups; 1,303 test rows across 410 groups).

## Limitations

- The data are observational, so results show associations, not causal effects.
- The file has no model year, vehicle weight, or sampling information, and rated lab values may differ from on-road emissions.
- The very high R² largely reflects the physical link between fuel burned and CO₂ released. It does not mean emissions could be predicted this accurately before fuel consumption is known.
- Natural gas has only one record, so no reliable estimate is possible for it.

## Repository structure

```
├── README.md
├── report/Group10_Final_Report.pdf          # submitted written report
├── presentation/Group10_Final_Presentation.pptx
├── analysis/vehicle_co2_analysis.Rmd        # reproducible analysis
└── .gitignore                               # keeps the course data out of the repo
```

## How to run

1. Obtain the Car CO₂ dataset from your course materials and save it as `Car CO2.csv` in the `analysis/` folder (the file is ignored by Git).
2. Open `analysis/vehicle_co2_analysis.Rmd` in RStudio and knit it. The report knits to PDF, so a LaTeX distribution is required.
3. Tables and figures are written to `results/` and `figures/` next to the Rmd file (random seeds are fixed at 2026 and 2027).

## My contribution

I worked on the full R analysis, built and compared the regression models, and helped decide which results and model to carry into the final report. The report and presentation were completed as a team of four.

## AI usage disclosure

AI tools were used as a learning aid, to assist with understanding probability concepts and enhance clarity, provide feedback on report organization and presentation, assist with R Markdown and LaTeX formatting, PDF rendering, and presentation design. All calculations, code, interpretations, and submitted work were reviewed, verified, and approved by the group members.
