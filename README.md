\# Sales and Supplier Reliability for a Power Solutions Company



\## Project Overview



This project was undertaken as part of the \*\*Business Data Management (BDM) Capstone Project\*\* at the Indian Institute of Technology Madras (IITM).



The study focuses on \*\*Prism Adzen\*\*, a micro-scale power solutions manufacturing enterprise based in Palakkad, Kerala, India. The company operates across both B2B and B2C segments, specializing in batteries, UPS systems, inverters, solar panels, and related electrical components.



The project uses historical sales and supplier procurement data to identify business challenges and develop data-driven recommendations for revenue stabilization, supplier risk mitigation, and customer retention.



\## Business Objectives



The project addresses four key objectives:



1\. \*\*Sales Forecasting:\*\* Identify sales trends, forecast future revenue, and improve inventory planning.

2\. \*\*Supplier Reliability:\*\* Evaluate supplier contribution and reduce procurement risks arising from supplier overdependence.

3\. \*\*Customer Retention:\*\* Analyze customer purchasing behaviour and identify potential churn risks.

4\. \*\*Market Competitiveness:\*\* Recommend strategies to improve customer engagement and local brand visibility.



\## Dataset Overview



The analysis uses primary business data collected from Prism Adzen's internal records and physical invoices.



| Dataset | Records | Attributes | Period |

|---|---:|---:|---|

| Sales | 1,498 | 17 | Nov 2023 – May 2025 |

| Supplier Procurement | 2,388 | 12 | Oct 2023 – May 2025 |



The datasets capture transaction-level information, including product descriptions, quantities, prices, customer details, supplier information, and tax breakdowns.



Data preparation involved manual verification, handling missing values, correcting formatting inconsistencies, standardizing product and supplier names, and categorizing procurement items.



\## Methodology



\### 1. Sales Analysis and Forecasting



\- Descriptive statistical analysis using Pandas.

\- Monthly sales trend analysis and three-month moving averages.

\- Time-series forecasting using Facebook Prophet.

\- Quarterly and yearly seasonality analysis.

\- Monte Carlo simulation for forecast uncertainty and scenario planning.



\### 2. Product Segmentation and Revenue Prioritization



\- \*\*HML Classification:\*\* Categorizing products into High, Medium, and Low revenue contributors.

\- \*\*ABC Analysis:\*\* Applying the 70–20–10 revenue contribution approach to prioritize products.

\- \*\*Sales vs. Price Analysis:\*\* Examining the relationship between average selling price and sales volume.



\### 3. Supplier Contribution and Risk Analysis



\- Identifying the top suppliers based on invoice frequency.

\- Monthly procurement and category-wise purchase analysis.

\- Supplier coverage heatmaps.

\- Calculating supplier dependency percentages.

\- Categorizing supplier dependency into High, Moderate, and Low risk.



\### 4. Customer Segmentation and Retention



\- Customer segmentation using Recency, Frequency, and Variety (RMF) metrics.

\- Identifying regular, at-risk, and likely churned customers.

\- Calculating the overall customer retention rate.

\- Identifying frequent business customers for targeted engagement.



\## Tools and Technologies



\- \*\*Programming:\*\* Python

\- \*\*Data Manipulation:\*\* Pandas, NumPy

\- \*\*Visualization:\*\* Matplotlib

\- \*\*Time-Series Forecasting:\*\* Facebook Prophet

\- \*\*Analysis Environment:\*\* Google Colab



\## Key Findings



\### Sales Forecasting



\- Historical sales showed considerable monthly fluctuations, with peaks exceeding ₹11 lakhs and a decline to below ₹5 lakhs in March 2025.

\- Prophet forecasts indicated continued revenue instability and a declining long-term trend.

\- Seasonal patterns highlighted potential opportunities for improved inventory and promotional planning.



\### Product Prioritization



\- Six high-revenue products emerged as important contributors to overall sales.

\- ABC analysis identified six Category A products contributing approximately 70% of total revenue.

\- Nineteen Category C products collectively contributed only around 10% of revenue.

\- High-volume, lower-priced products demonstrated stronger recurring sales patterns than premium products.



\### Supplier Reliability



\- Approximately 78% of IC-based purchases were concentrated among two suppliers: Malabar Metals and MS Traders.

\- Solar component procurement was also concentrated, with Star Enterprises and Amrutha Marketing accounting for over 65% of purchases.

\- This concentration exposed the business to potential supply disruptions.



\### Customer Retention



\- The calculated customer retention rate was \*\*41.89%\*\*.

\- RMF segmentation classified approximately 12% of customers as Regular, 30% as At Risk, and 58% as Likely Churned.

\- A small group of frequent business customers accounted for repeated transactions.



\## Business Recommendations



Based on the findings, the project proposes:



\- Using sales forecasts to improve inventory planning and prepare for seasonal demand fluctuations.

\- Prioritizing high-revenue products through reorder point planning.

\- Introducing EMI options for high-value products and bundling complementary products.

\- Diversifying IC-based and solar component suppliers to reduce procurement concentration.

\- Developing a supplier rating tracker based on delivery speed, quality, and reliability.

\- Introducing customer follow-ups, feedback collection, and repeat-purchase incentives.

\- Improving local visibility through seasonal promotions, social media, and community engagement.



\## Project Reports



The project documentation is available in the \[`reports/`](reports/) directory:



1\. \*\*Midterm Report:\*\* `22f3002775\_Midterm\_Report\_BDM.pdf`

2\. \*\*Final Report:\*\* `22f3002775\_Final\_Report\_BDM.pdf`

3\. \*\*Project Presentation:\*\* `BUSINESS DATA MANAGEMENT PROJECT.pdf`



\## Analysis Notebook



The data analysis and modelling were performed using Google Colab.



\[Open Google Colab Notebook](https://colab.research.google.com/drive/1X2dnb-i1JArrELICQpzrhjAc4eaExeLA?usp=sharing)



\## Datasets



The original sales and supplier procurement datasets were obtained from Prism Adzen's internal business records.



\- Sales Dataset: \[Add Dataset Link]

\- Supplier Dataset: \[Add Dataset Link]



\## Academic Context



\*\*Course:\*\* Business Data Management (BSMS2001P)  

\*\*Institution:\*\* Indian Institute of Technology Madras  

\*\*Project Type:\*\* BDM Capstone Project  

\*\*Organization Studied:\*\* Prism Adzen, Palakkad, Kerala



\---



\*This project demonstrates the application of data management, exploratory data analysis, time-series forecasting, product segmentation, supplier risk assessment, and customer analytics to practical business challenges in a small manufacturing enterprise.\*

