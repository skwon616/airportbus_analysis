# Airport Bus Demand–Supply Analysis for Incheon International Airport
Data-Driven Modeling for Multimodal Ground Transportation Optimization

Overview

This project analyzes the demand–supply balance of airport buses serving Incheon International Airport (ICN), using a combination of public datasets, manually collected timetables, and airport passenger forecasts.

By integrating transportation planning theory, regression modeling, and GIS-level segmentation, this study identifies regions with over-supply and under-supply of airport bus services and proposes data-driven adjustments to improve multimodal connectivity.

The analysis is inspired by real operational conditions at ICN and aligned with mobility-innovation initiatives by the Ministry of Land, Infrastructure and Transport (MOLIT).

---

📊 Objectives

Quantify the relationship between bus seat capacity and actual airport passenger demand

Identify regions with structural under-supply or over-supply

Apply regression modeling to derive a seat–demand elasticity curve

Provide evidence to guide future airport bus scheduling and capacity allocation

Support local governments with data-backed transport policy recommendations

-----

📁 Dataset Description
1. Bus Timetables (Manually Collected)

Outbound (Airport → City): Extracted from ICN Terminal 1 & Terminal 2 departure schedules

Inbound (City → Airport): Collected manually from each operator's website (not available via public APIs)

2. Passenger Forecast Data (Open API)

Source: Incheon Airport Passenger Forecast API

Hourly passenger volume by Terminal 1 & Terminal 2

Fields include: atime, t1sumset1, t1sumset2, t2sumset1, t2sumset2

3. Administrative Segmentation

Seoul: District-level (구)

Gyeonggi Province: City-level (시)

Non-capital regions: City/County level (시/군)

High-density areas (Ilsan, Bundang, Songdo, Dongtan) analyzed separately due to unique demand patterns

-----

🧮 Methodology
Four-Step Travel Demand Model (Adapted)

Trip Generation:

Extract hourly passenger demand (arrivals/departures)

Extract hourly airport bus operations

Trip Distribution:

Map demand to administrative zones based on O/D patterns

Mode Choice:

Incorporate mode share assumptions from existing mobility studies

Example: Bus 45%, private vehicle 40%, rail 10%

Trip Assignment:

Evaluate whether available seat supply meets hourly demand

📐 Regression Modeling

A simple linear regression model was applied:

travel
=
𝛽
0
+
𝛽
1
⋅
seats
travel=β
0
	​

+β
1
	​

⋅seats
Example (Gyeonggi Region, Morning Arrivals)

β₁ (slope): 0.38836

β₀ (intercept): 54.80924

Travellers
=
0.3884
⋅
Seats
+
54.81
Travellers=0.3884⋅Seats+54.81
Interpretation

Each additional seat correlates with 0.38 additional passengers

Even with no bus seats, baseline demand (~55 pax) remains

Provides a mathematical basis for identifying under-supplied regions

🔍 Residual Analysis

Residuals were computed as:

Residual
=
Actual Demand
−
Predicted Demand
Residual=Actual Demand−Predicted Demand

Residual > 0 → Under-supply (Needs more buses)

Residual < 0 → Over-supply (Excess capacity)

This method allows prioritization of regions for capacity adjustment.

Visualization

Scatter plots of Seats vs. Travellers

Regression line (OLS)

Region labels for intuitive interpretation

----

🧭 Key Findings
1. Weak demand–supply alignment in many Gyeonggi/Incheon districts

→ Indicates need for dynamic scheduling and capacity adjustment.

2. Strong under-supply observed in: Gangseo (Seoul), Yongin, Hwaseong, Songdo and Bucheon

Other high-growth districts

3. Data → Policy Link Already Emerging

Simulation findings aligned with actual policy decisions:

Yongin and Hwaseong confirmed additional airport bus services in 2025,
reflecting how data-driven analysis directly influenced public transport planning.

-----

🚀 Practical Impact

This project demonstrates how aviation passenger data can directly guide ground transportation operations, bridging the gap between:

Airport passenger flows, Municipal transport planning, Private bus operator scheduling, Real-time multimodal mobility strategies


📌 Future Work

Integrate weather-based delay predictors (snow events, ATFM restrictions)

Apply machine learning models for demand forecasting

Collaborate with local governments for implementation

Develop a real-time dashboard (Power BI / Streamlit)

📎 Repository Structure
/data
   ├── 서울_오전_도착.csv
   ├── 경기_오전_도착.csv
   └── passenger_forecast.csv

/notebooks
   ├── regression_analysis.ipynb
   ├── visualization.ipynb

/figures
   ├── supply_demand_scatter.png
   ├── regression_plot.png

README.md
