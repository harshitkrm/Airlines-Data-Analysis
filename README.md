# Airline Revenue & Occupancy Analysis

## Project Overview
This project focuses on exploratory data analysis (EDA) of airline flight data to understand revenue performance, pricing behavior, and aircraft occupancy patterns across routes and aircraft classes.

The objective is to identify underperforming flights and analyze whether low revenue is driven by pricing issues or inefficient capacity utilization.

---

## Dataset Description
- Source: Publicly available airline operations / revenue dataset
- Each row represents a single flight instance.
- Key attributes include:
  - Route (Origin–Destination)
  - Aircraft class
  - Total seats and seats sold
  - Revenue generated per flight
  - Flight date (if available)

---

## Objectives
- Analyze revenue performance across different routes
- Calculate aircraft occupancy rates and study utilization patterns
- Identify underperforming flights based on occupancy thresholds
- Assess the relationship between occupancy rate and revenue
- Compare performance across aircraft classes

---

## Feature Engineering
The following features were derived to support analysis:
- **Occupancy Rate**: Seats sold divided by total seats
- **Performance Flag**: Flights categorized as underperforming or normal based on occupancy threshold
- **Time-based Features** (optional): Derived from flight dates to analyze trends

These features help separate demand-related issues from pricing-related issues.

---

## Exploratory Data Analysis
The analysis includes:
- Route-wise revenue comparison
- Average occupancy rate by route
- Revenue vs occupancy relationship analysis
- Aircraft class-wise utilization comparison
- Identification of consistently underperforming flights

Visualizations such as bar charts, scatter plots, and line plots were used to highlight patterns and trends.

---

## Key Insights
- Several low-revenue routes are primarily affected by low occupancy rather than ticket pricing
- Certain aircraft classes show consistently lower utilization on specific routes
- Occupancy rate is a more informative performance metric than revenue alone
- Underperforming flights indicate opportunities for capacity optimization or route restructuring

---

## Limitations
- Analysis is descriptive and does not include demand forecasting or pricing optimization
- Passenger-level behavior is not available
- External factors such as seasonality or competition are not explicitly modeled

---

## Tools & Technologies
- Python (Pandas, NumPy)
- Matplotlib & Seaborn for visualization
- Jupyter Notebook

---

## Conclusion
This project demonstrates how exploratory data analysis and feature engineering can be used to identify operational inefficiencies in airline operations and support data-driven decision-making related to capacity planning and route performance.
