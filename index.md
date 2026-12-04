# Tong Chang

Data science student at the University of Macau. I work on the full analysis chain:
framing a question the data can actually answer, preparing it honestly, modelling it, and
being explicit about what the result does not tell you.

GitHub: [github.com/Tong-Chang](https://github.com/Tong-Chang)

## Technical skills

- **Languages:** Python, SQL
- **Data handling:** pandas, NumPy, data wrangling, missing-value treatment
- **Modelling:** scikit-learn, linear and polynomial regression, Ridge regularisation,
  pipelines, train/test evaluation
- **Visualisation:** matplotlib, seaborn, exploratory data analysis
- **Tools:** Jupyter Notebook, Git and GitHub, GitHub Pages

## Project showcase

[Semester Project: Macao tourism & gaming](#semester-project) · [Assignment 01: King County house prices](#assignment-01) · [Assignment 02: Automobile sales](#assignment-02)

<a id="semester-project"></a>

### Assessing the Economic Contribution of Tourism and Gaming Sectors in Macao

**Research question.** Did the relationship between visitor arrivals and gross gaming revenue change after the pandemic? How much did gaming, food and beverage, and wholesale and retail contribute to Macao's economy?

![Monthly visitor arrivals, hotel occupancy, and gross gaming revenue in Macao from 2018 through 2024](images/macao-monthly-indicators.png)

*The team used monthly official statistics to compare the pre-pandemic period, the disruption, and the recovery.*

![Separate scatter plots compare monthly changes in visitor arrivals and gross gaming revenue before and after the pandemic](images/macao-monthly-changes.png)

*Month-to-month changes in visitor arrivals versus gross gaming revenue before and after the pandemic, showing similar short-term correlations across both periods.*

**Findings.** The correlation between monthly arrivals and gaming revenue rose from 0.378 before the pandemic to 0.858 after reopening. The correlations for month-to-month changes were similar (0.677 and 0.656). The evidence did not establish a structural change in the relationship. Gaming value added accounted for 43.25% of Macao's 2024 GDP at producers' prices.

**My contribution.** I organized team meetings, prepared agendas, tracked progress, and maintained the task board and risk log. I collected and cleaned official statistics, worked with the data team to prepare the monthly datasets for analysis and visualization, and maintained the GitHub repository and coordinated code contributions.

**Limitation.** Aggregate statistics cannot identify how much individual visitors spent on gaming, and the analysis does not establish causality.

- **Repository:** [CISC7204 team project archive](https://github.com/Tong-Chang/cisc7204-Class_A-Team_01-FinalProjectArchive)
- **Status:** Completed team project

<a id="assignment-01"></a>

### House Sales in King County, USA — what actually drives price?

**Research question.** How accurately can a house's sale price in King County be predicted
from its structural attributes and location, and which attributes carry the most signal?

![Above-ground living area vs sale price](images/fig2_price_vs_sqft_above.png)

*Above-ground living area against sale price with a fitted regression line. The upward
slope confirms a positive relationship; the widening spread at larger areas shows size
alone becomes a weaker predictor as houses get bigger.*

**Findings.** Living area is the strongest single predictor of price (r = 0.702) and alone
explains about half the variance (R² = 0.493). Neighbourhood quality beats room count —
the living area of the 15 nearest neighbours (r = 0.585) predicts price far better than
bedroom count (r = 0.309). Raw geography misleads a linear model: longitude contributes
almost nothing (r = 0.022) and zipcode as a plain number is negative (r = −0.053). Adding
2nd-degree polynomial terms gives the largest gain, lifting R² on held-out data from
0.648 to 0.700.

**Limitation.** The best headline figure (R² = 0.751) is in-sample and therefore optimistic;
only the two Ridge models were tested on held-out data, using a single fixed split with no
cross-validation. The data also covers one county over twelve months in 2014–2015.

- **Repository:** [CISC7204 Assignment 01](https://github.com/Tong-Chang/cisc7204-assignment-01)
- **Status:** Completed

<a id="assignment-02"></a>

### Automobile Sales During Recessions

**Research question.** How did average automobile sales differ across recession and non-recession observations, and how did the difference vary by vehicle type?

![Grouped bar chart comparing average automobile sales by vehicle type and recession status](images/automobile-sales-by-vehicle-type.png)

*Average automobile sales by vehicle type during recession and non-recession periods. Every vehicle category shows a lower average during recessions.*

**Findings.** In the course dataset, average sales fell from about 3,680 automobiles per observation outside recessions to about 1,382 during recessions. Every vehicle type showed lower recession averages.

**Limitation.** These are descriptive comparisons from one course dataset. The comparisons do not isolate the causal effect of a recession.

- **Repository:** [CISC7204 Assignment 02](https://github.com/Tong-Chang/cisc7204-assignment-02)
- **Status:** Completed course case study
