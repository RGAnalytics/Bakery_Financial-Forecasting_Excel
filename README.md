# Bakery Forecasting: Goldman Sachs Virtual Experience (Excel)

This repository contains a financial forecasting model developed as part of the Goldman Sachs Virtual Experience Program on Forage. The exercise simulates work done by the Goldman Sachs finance division and focuses on revenue modelling, cost estimation and cash flow forecasting for a hypothetical consumer goods company selling cupcakes, ice cream and drinks.

> Forage provided the template, brief, assumptions and glossary. I built all the forecast formulas, the debt schedule and the charts myself.

## Project Overview

The project involves building a five-year financial forecast (FY20E to FY24E) based on a set of business and operational assumptions. The model projects revenue, cost of goods sold (COGS), operating expenses (OpEx), profit, and cash flow items such as capex, working capital, dividends and debt repayment.

## Tools and Techniques

- **Microsoft Excel:** core tool for modelling, calculations and charts
- **Driver-based forecasting:** revenue = units sold x average price, with growth rates applied to volume, price and costs
- **Linked statements:** every forecast cell links back to one assumptions sheet, so changing an input updates the whole model
- **Debt schedule and cash sweep:** spare cash repays debt first, using `MIN()` so the repayment never exceeds the debt left
- **Interest on opening balances:** keeps the model free of circular references

## Key Insights

- **Revenue grows 62%**, from $705,000 in FY20 to $1.14 million in FY24. Growth slows each year (14.4% down to 11.3%) as volume growth tapers off.
- **Cupcakes are the core product**, making up 57% of revenue in FY20.
- **Margins widen every year.** Gross margin rises from 64.1% to 66.8%, and EBITDA margin from 32.2% to 43.3%, because prices and revenue grow faster than costs.
- **Net profit more than doubles**, from $139,000 to $352,000.
- **The $400,000 debt is fully repaid by FY24.** Cash then builds from $15,000 to $52,000.

## Output


<img width="1281" height="562" alt="image" src="https://github.com/user-attachments/assets/b69d6ce5-4408-45d8-b80c-9415d83e6df0" />

<img width="1318" height="558" alt="image" src="https://github.com/user-attachments/assets/3fdc42d4-cc08-4f5e-9bc2-4c14e1ff88ef" />
<img width="1282" height="559" alt="image" src="https://github.com/user-attachments/assets/7996203b-70ad-4e9e-b44b-2d791d8dc6c9" />
<img width="1252" height="556" alt="image" src="https://github.com/user-attachments/assets/fb8fcca7-65a3-426a-8876-cf90c56fe943" />



## Files

- **Model:** [GoldmanSachs Forecasting.xlsx](1_Excel_Output/GoldmanSachs%20Forecasting.xlsx)

## Learning Outcomes

- Built a bottom-up financial forecast from unit economics
- Applied consistent growth and inflation assumptions to model costs
- Linked the P&L, cash flow and debt schedule so the whole model updates from one set of inputs
- Gained hands-on experience with common finance division tasks at investment banks
