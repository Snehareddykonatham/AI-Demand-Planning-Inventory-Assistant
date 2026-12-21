
# AI-Powered Demand Planning & Inventory Assistant

**Developed by:** Sneha Reddy Konatham

## Project Overview

An AI-powered supply chain decision-support solution that combines demand forecasting, inventory planning, logistics analytics, and generative AI to support data-driven business decisions.

## Business Problem

Supply chain organizations face challenges in predicting customer demand, maintaining optimal inventory levels, preventing stockouts, managing transportation costs, and monitoring shipment performance.

This project addresses these challenges through predictive analytics and an interactive AI assistant.

## Project Objectives

- Forecast monthly demand at the SKU level.
- Analyze seasonal and promotional demand patterns.
- Identify stockout and overstock risks.
- Calculate recommended replenishment quantities.
- Evaluate carrier and transportation performance.
- Generate AI-powered business recommendations.
- Validate AI-generated responses against analytical results.

## Tools and Technologies

- Microsoft Excel
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- Google Gemini API
- Google Colab
- GitHub

## Dataset

The project uses synthetic consumer product data created for demonstration purposes.

| Dataset | Records |
|---|---:|
| Product Master | 10 |
| Historical Sales | 350 |
| Inventory | 10 |
| Shipments | 20 |

No confidential company or customer information is used.

## Project Methodology

### 1. Data Cleaning and Validation

- Missing value and duplicate checks
- Data type conversion
- Revenue calculation validation
- Product ID integrity checks

### 2. Exploratory Data Analysis

- Historical sales trends
- Product-level demand analysis
- Seasonal demand patterns
- Promotional sales analysis
- Revenue and category performance

### 3. Demand Forecasting

Forecasting models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)
- Weighted Absolute Percentage Error (WAPE)
- Forecast Bias

The best-performing model for each SKU was selected based on the lowest evaluation WAPE.

### 4. Inventory and Replenishment Planning

- Available stock calculation
- Lead-time demand estimation
- Reorder point calculation
- Projected ending inventory
- Stockout and overstock classification
- Recommended order quantities
- Estimated replenishment costs

### 5. Logistics and Carrier Analysis

- On-Time In-Full (OTIF) performance
- Shipment delays
- Freight costs
- Short shipments
- Carrier performance comparison
- Transportation mode analysis

### 6. Generative AI Assistant

An interactive AI assistant powered by the Google Gemini API enables users to ask natural language questions about:

- Demand forecasts
- Inventory risks
- Replenishment recommendations
- Carrier performance
- Transportation costs
- Operational risks

### 7. AI Response Validation

AI-generated responses were compared against independently calculated Python results.

Eight of nine documented validation checks passed initially, and one passed after correction and retesting.

## Key Business Findings

| Performance Indicator | Result |
|---|---:|
| December 2026 Forecasted Demand | 889 units |
| Products Analyzed | 10 |
| Products at Stockout Risk | 4 |
| Products at Overstock Risk | 3 |
| Products with Healthy Stock | 3 |
| Recommended Replenishment | 277 units |
| Estimated Replenishment Cost | $13,950 |
| Total Shipments | 20 |
| Overall OTIF Rate | 60% |
| Total Freight Cost | $21,800 |
| Observed Promotional Sales Lift | 36.35% |

## Business Recommendations

- Prioritize replenishment planning for stockout-risk products.
- Monitor excess inventory to reduce potential holding costs.
- Review forecasting models for products with high forecast errors.
- Evaluate carrier performance by transportation mode and shipment volume.
- Introduce container tracking and demurrage reporting.
- Validate AI recommendations before operational execution.

## Repository Structure

| File | Description |
|---|---|
| AI_powered_supply_chain_assistant.ipynb | Complete Python analysis and interactive AI assistant |
| supply_chain_data.xlsx | Synthetic source dataset and Excel analysis |
| Supply_Chain_Analysis_Results.xlsx | Forecasting, inventory, logistics and validation results |
| README.md | Project documentation |

## How to Run the Project

1. Download the Jupyter notebook and source Excel dataset.
2. Open the notebook in Google Colab.
3. Upload the source Excel dataset.
4. Install the required Python libraries.
5. Configure your Gemini API key using Google Colab Secrets.
6. Execute the notebook cells sequentially.
7. Enter business questions into the interactive AI assistant.

Never expose API keys in public repositories.

## Project Limitations

- Synthetic demonstration data.
- Simplified inventory planning assumptions.
- Limited shipment sample size.
- Observed promotional lift does not establish causation.
- AI-generated recommendations require human validation.
- API availability may affect response times.

## Future Enhancements

- SAP, ERP, WMS and TMS integration
- Automated data refresh workflows
- Advanced promotional forecasting
- Container tracking and demurrage analysis
- Power BI dashboard integration
- Automated inventory risk notifications
- Standalone business application deployment

## Conclusion

This project demonstrates how predictive analytics, inventory management, logistics analytics, and generative AI can be integrated into a practical supply chain decision-support solution.

The solution transforms historical data into actionable insights while emphasizing analytical accuracy, AI response validation, and human oversight.
