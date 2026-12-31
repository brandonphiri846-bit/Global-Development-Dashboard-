# Global Development Dashboard (2000–2025)

An interactive Power BI dashboard built using World Bank World Development Indicators (WDI) data, prepared with Python and designed with a custom editorial layout.

![Global Development Dashboard](Dashboard_sreenshot.png)

## Project Objective
To analyze long-term global economic and demographic patterns—connecting GDP scale, multi-year growth trends, and living standards—without relying on default Power BI templates.

## Key Features
* **Executive KPIs:** Total Population (~8.04B), Total GDP (~$106.51T), Avg GDP per Capita (~$22.29K), and Avg Life Expectancy (~73.79 years).
* **Top 10 Economies Ranking:** Horizontal bar chart comparing the largest global economies.
* **Multi-Year Growth Trend:** Line chart tracking global GDP momentum from 2000 to 2025.
* **Development Relationship:** Scatter plot comparing GDP per capita against life expectancy.
* **Custom UI:** Midnight navy sidebar (`#0F172A`), soft canvas background (`#F8FAFC`), and Deep Ocean Teal (`#0F766E`) data visual hierarchy.

## Tools & Tech Stack
* **Python:** Data cleaning and preparation
* **Microsoft Power BI:** Data modeling, interaction controls, and visual design
* **Data Source:** World Bank World Development Indicators (WDI), 2000–2025

## Technical Note & Trade-off
* **Preserving Multi-Year Context:** When a user selects a single year in the slicer, a standard line chart collapses into a single point. To prevent this, cross-filtering was disabled on the **Global GDP Growth Trend** visual via **Edit interactions** so the full 2000–2025 timeline remains visible.

## Repository Contents
* `Global_Development_Dashboard.pbix` — Power BI Desktop source file
* `DATA_PREP.ipynb` — Python notebook used to prepare the WDI dataset
* `Dashboard_sreenshot.png` — High-resolution dashboard preview

## Author
**Brandon Phiri**  
[LinkedIn](https://www.linkedin.com/in/phiri-brandon-7779783691) • [GitHub](https://github.com/brandonphiri846-bit)
