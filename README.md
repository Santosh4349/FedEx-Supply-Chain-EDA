# FedEx Logistics: Supply Chain Delivery Analysis

Exploratory data analysis of where, when and why shipments arrive late, and what drives freight cost.

**Author:** D Santosh Achary (individual data analytics internship project)

## Video Presentation
[▶ Watch the video presentation](https://drive.google.com/file/d/1y6KF-s-EHlPGQBaNwPc3oL3LM2LnYa0_/view?usp=sharing)

## Data
SCMS delivery history, studied as a FedEx Logistics case: 10,324 line items, 33 columns, 43 countries. Findings describe that programme, not FedEx’s own operations.

## Key findings
- 11.5% of line items were late (median delay of late items: 12 days).
- RDC shipments were late 17.2% of the time, against 5.3% for Direct Drop.
- Median freight cost per kg (shipments of 100 kg or more): air $8.09, truck $2.19, ocean $1.65.

## Recommendations
- Review the RDC process first, starting with trucking.
- Build country plans for Congo (DRC), Mozambique and Nigeria.
- Move predictable, non-urgent demand off air and track punctuality.
- Record weight, freight, mode and delay reason as required fields.

These are associations, not proof of cause, so pilot changes first.

## Files
- `FedEx_Logistics_EDA.ipynb`: analysis notebook
- `FedEx_Logistics_Supply_Chain_Delivery_Analysis.pptx`: presentation

## How to run
1. Install: `pip install numpy pandas matplotlib seaborn plotly scipy jupyter`
2. Put `SCMS_Delivery_History_Dataset.csv` in the same folder as the notebook.
3. Open the notebook and run all cells.
