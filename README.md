## **# Global Superstore Sales Analysis**



An exploratory data analysis of global retail sales data to identify profit drivers, underperforming regions, and product performance patterns.



\## Question



Which product categories and regions drive the most profit for the Global Superstore, and where is the business losing money?



\## Dataset



\- \*\*Source:\*\* \[Kaggle - Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

\- \*\*Size:\*\* 9,994 rows × 21 columns

\- \*\*Time period:\*\* 2014-2017

\- \*\*Key fields:\*\*

&nbsp; - Order Date, Ship Date - Transaction timing

&nbsp; - Category, Sub-Category - Product classification

&nbsp; - Sales, Quantity, Discount, Profit - Financial metrics

&nbsp; - Region, Country, State, City - Geographic data

&nbsp; - Customer Name, Segment - Customer information



\## Tools Used



\- Python 3.11

\- pandas - Data manipulation and analysis

\- matplotlib \& seaborn - Data visualization

\- Jupyter Notebook - Interactive analysis environment



\## Key Findings



1\. \*\*Technology leads in sales\*\* - Technology category generates the highest sales revenue, accounting for a significant portion of total business.



2\. \*\*Regional profit disparities\*\* - Strong performance in profitable regions contrasts with concerning losses in underperforming markets, requiring strategic intervention.



3\. \*\*Sales show growth trend\*\* - Monthly sales demonstrate overall growth patterns with seasonal variations worth monitoring.



4\. \*\*Profit margins reveal optimization opportunities\*\* - Overall business profitability indicates room for improvement through better discount management and operational efficiency.



\## Visualizations



\### Sales by Product Category

!\[Sales by Category](output/sales-by-category.png)



This chart reveals which product categories contribute most to revenue. Technology and Furniture dominate sales, while Office Supplies maintains steady performance.



\### Profit by Region

!\[Profit by Region](output/profit-by-region.png)



Regional profitability analysis shows significant geographic variation. Green bars indicate profitable regions requiring sustained growth strategies, while red bars highlight loss-making regions needing immediate corrective action.



\### Monthly Sales Trend

!\[Sales Trend](output/sales-trend.png)



The sales trend line demonstrates business growth over time with notable seasonal patterns. Understanding these patterns helps with inventory planning and sales forecasting.



\## Project Structure

```

superstore-sales-analysis/

├── data/

│   ├── raw/                    # Original untouched dataset

│   └── cleaned/                # Processed data ready for analysis

├── notebooks/

│   └── 01-exploration.ipynb    # Main analysis notebook

├── output/                     # Generated visualizations

│   ├── sales-by-category.png

│   ├── profit-by-region.png

│   └── sales-trend.png

├── docs/                       # Additional documentation

├── README.md                   # This file

└── LICENSE                     # MIT License

```



\## How to Reproduce



1\. \*\*Clone this repository:\*\*

```bash

&nbsp;  git clone https://github.com/Bimbo-Danalyst/superstore-sales-analysis.git

&nbsp;  cd superstore-sales-analysis

```



2\. \*\*Install required Python packages:\*\*

```bash

&nbsp;  pip install pandas matplotlib seaborn jupyter

```



3\. \*\*Launch Jupyter Notebook:\*\*

```bash

&nbsp;  jupyter notebook

```



4\. \*\*Open and run the analysis:\*\*

&nbsp;  - Navigate to `notebooks/01-exploration.ipynb`

&nbsp;  - Run all cells (Cell → Run All)



\## What I'd Do Next



With more time and resources, I would:



\- \*\*Deep-dive into loss-making regions\*\* - Analyze specific factors causing losses (high discounts, shipping costs, product mix)

\- \*\*Customer segmentation analysis\*\* - Identify high-value customer segments and their purchasing patterns

\- \*\*Predictive modeling\*\* - Build models to forecast sales and identify products at risk of low profitability

\- \*\*Sub-category analysis\*\* - Examine which specific sub-categories drive profit within each main category

\- \*\*Discount optimization\*\* - Analyze the relationship between discount levels and profitability to find optimal pricing strategies



\## Author



\*\*Bimbo-Danalyst\*\*  

Data Analyst | edMotion Learner  

\[GitHub Profile](https://github.com/Bimbo-Danalyst)



\## License



This project is licensed under the MIT License - see the LICENSE file for details.



---



\*Project completed as part of edMotion Data Analytics Program - Milestone 3: First Data Project\*

