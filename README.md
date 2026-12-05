\# 📊 Retail Sales Analysis Using Python



\## 1. Project Overview



The \*\*Retail Sales Analysis\*\* project focuses on analysing retail transaction data to understand business performance, identify sales trends, and evaluate profitability.



Using Python and its data analysis and visualization libraries, this project explores sales and profit across different months, product categories, sub-categories, and customer segments.



The main goal is to extract meaningful business insights from raw retail data and understand how different factors contribute to the store's overall performance.



\## 2. Dataset Description



This project uses the \*\*Superstore Dataset\*\*, obtained from Kaggle.



The dataset contains retail transaction information, including:



\- Order and shipping dates

\- Customer details and segments

\- Product categories and sub-categories

\- Sales and quantity

\- Discounts and profits

\- Geographical information



\*\*Dataset Source:\*\* \[Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)



\## 3. Tools and Technologies



The following tools and libraries were used:



| Tool / Library | Purpose |

|---|---|

| Python | Main programming language |

| Pandas | Data manipulation and analysis |

| NumPy | Numerical operations |

| Matplotlib | Data visualization |

| Seaborn | Statistical data visualization |

| Jupyter Notebook | Writing and executing Python code |



\## 4. Project Objectives



The main objectives of this project are:



1\. Analyse monthly sales and identify the months with the highest and lowest sales.

2\. Analyse sales across product categories.

3\. Perform sales analysis based on sub-categories.

4\. Analyse monthly profits and identify the highest and lowest profit months.

5\. Analyse profit across product categories and sub-categories.

6\. Compare sales and profit across customer segments.

7\. Calculate and analyse the sales-to-profit ratio.



\## 5. Project Workflow



The project was completed using a structured data analysis workflow.



\### Step 1: Data Loading and Exploration

\- Imported the required Python libraries.

\- Loaded the dataset using Pandas.

\- Examined the dataset structure using `head()`, `info()`, and `describe()`.

\- Checked the number of records and columns.

\- Identified missing values and duplicate records.



\### Step 2: Data Cleaning

\- Checked and handled missing values where necessary.

\- Checked for duplicate records.

\- Converted date columns into appropriate datetime formats.

\- Verified numerical data types.

\- Prepared the dataset for further analysis.



\### Step 3: Exploratory Data Analysis (EDA)

\- Analysed monthly sales trends.

\- Compared sales across categories and sub-categories.

\- Examined monthly profit trends.

\- Analysed profitability across categories and sub-categories.

\- Compared sales and profit across customer segments.

\- Calculated the sales-to-profit ratio.

\- Identified important business insights.



\### Step 4: Data Visualization

\- Created charts to understand monthly sales and profit trends.

\- Visualized category-wise and sub-category-wise performance.

\- Compared sales and profit across customer segments.

\- Used visualizations to identify patterns and differences in business performance.



\### Step 5: Insights and Conclusion

\- Interpreted the results of each analysis.

\- Identified high-performing and low-performing categories.

\- Examined the relationship between sales and profitability.

\- Suggested potential areas for business improvement.



\## 6. Key Business Insights



Some of the important findings from the analysis include:



\- \*\*Monthly Sales:\*\* November recorded the highest sales, while February recorded the lowest sales.

\- \*\*Category Sales:\*\* Technology generated the highest sales among the three product categories.

\- \*\*Sub-Category Sales:\*\* Phones generated the highest sales, while Fasteners recorded the lowest.

\- \*\*Monthly Profit:\*\* Profit performance varied across months, with November and December among the strongest months.

\- \*\*Category Profitability:\*\* Furniture recorded the lowest profit despite generating considerable sales.

\- \*\*Sub-Category Profitability:\*\* Copiers generated the highest profit, while Tables, Bookcases, and Supplies recorded losses.

\- \*\*Customer Segments:\*\* Consumer generated the highest sales and total profit.

\- \*\*Profit Margin:\*\* Home Office had the highest profit margin among the three customer segments.



\## 7. Conclusion



This analysis helped identify sales trends, understand product performance, and evaluate the store's profitability.



One of the major findings was that higher sales do not necessarily guarantee higher profits. This was particularly noticeable in the Furniture category.



The analysis also highlighted certain loss-making sub-categories and differences in profitability across customer segments.



By focusing on low-performing products, reducing losses, and improving profitability, the business can make better decisions and improve its overall performance.



\## 8. Future Improvements



Possible improvements to this project include:



\- Building an interactive dashboard using Power BI.

\- Performing advanced customer segmentation.

\- Analysing regional sales performance.

\- Studying the impact of discounts on profitability.

\- Analysing customer purchasing behaviour.

\- Adding additional business performance metrics.



\## 9. Repository Structure



```text

Retail-Sales-Analysis/

│

├── Dataset/

│   └── Superstore.csv

│

├── Python Notebook/
     └── Retail_Sales_Analysis.ipynb
│ 

│

├── README.md

│

└── requirements.txt

```



\## 10. How to Run This Project



1\. Clone this repository:



&#x20;  ```bash

&#x20;  git clone https://github.com/dhanush-poojary/Retail-Sales-Profitability-Analysis.git

&#x20;  ```



2\. Navigate to the project directory:



&#x20;  ```bash

&#x20;  cd Retail-Sales-Profitability-Analysis

&#x20;  ```



3\. Install the required libraries:



&#x20;  ```bash

&#x20;  pip install -r requirements.txt

&#x20;  ```



4\. Open Jupyter Notebook:



&#x20;  ```bash

&#x20;  jupyter notebook

&#x20;  ```



5\. Open `python notebook\Retail_Sales_Analysis.ipynb` and run the cells.



\---



\*\*If you find this project useful, feel free to explore the repository!\*\*

