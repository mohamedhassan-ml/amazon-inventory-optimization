# Amazon Inventory Optimization

Demand forecasting and inventory decision support on four years of Amazon order data (2020–2023, 3,203 orders, 17 product categories). The project has two parts: a full exploratory analysis of where the money is actually made, and a monthly demand forecast per category for 2024 that turns into a replenishment decision.

## Why

Inventory decisions in retail are usually made on gut feel or on last month's numbers. This project asks two questions with data instead:

1. Which products and categories are worth holding stock for at all?
2. How much of each category should be ordered for the coming year?

## What's in the repo

| Notebook | What it does |
|---|---|
| `raw_data_analysis.ipynb` | Cleaning and exploratory analysis: product and category performance, profitability, loss-making lines, geography |
| `demand_forecasting.ipynb` | Monthly demand per category, linear trend fitted per category, 2024 forecast month by month |

## Data

3,203 orders, 10 columns, no missing values and no duplicate rows. Fields: order ID, order date, ship date, geography, category, product name, sales, quantity, profit.

The raw file is not included in this repo. The analysis expects `raw data.xlsx` in the working directory with the same schema.

## Key findings

**Where the money is**
- Profit is not proportional to sales. The three highest-selling categories are Chairs, Phones and Tables, but the two categories that lose money over the period are Machines and Bookcases.
- The single most profitable product is the Canon ImageCLASS 220 Advanced Copier. The biggest loss-maker is the Lexmark MX611dhe Monochrome Laser Printer — a product that sells and still loses money on every order.
- Total profit across the period is 131,139.41, of which the loss-making lines are a real drag rather than noise.

**Demand**
- Binders and Paper are the two highest-volume categories: 471 and 450 orders over the period.
- The 2024 trendline forecast puts Binders at roughly 200 units for the year and Paper at roughly 170 — the two categories worth stocking deepest.
- December is consistently the peak month across almost every category, and the trendline picks this up as an upward slope rather than as seasonality.

## How to run

```
pip install -r requirements.txt
jupyter notebook
```

Open `raw_data_analysis.ipynb` first, then `demand_forecasting.ipynb`.

## Method and limitations

The forecast is a linear trend fitted to monthly demand with `numpy.polyfit` — deliberately simple, and it does the job of showing direction and rough volume.

It has a real limitation: a straight line cannot represent seasonality, and this data is strongly seasonal (December is roughly double an average month in most categories). A model that captures month-of-year effects — SARIMA, or a regression with seasonal terms — would forecast materially better, and that is the next step for this project.

A second limitation: the categories with very few orders (Copiers, 25 orders over four years) produce unstable trendlines, and their forecasts should not be trusted at the same level as Binders or Paper.
