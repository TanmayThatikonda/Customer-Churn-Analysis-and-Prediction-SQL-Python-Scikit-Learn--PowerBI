# Telecom Customer Churn Analysis and Prediction

This project provides an end-to-end analysis of customer churn for a fictional telecommunications company. It involves data extraction using SQL, in-depth analysis and predictive modeling with Python, and visualization through an interactive Power BI dashboard.

## Table of Contents
* [Project Goal](#project-goal)
* [Tech Stack](#tech-stack)
* [How to Run This Project](#how-to-run-this-project)
* [Key Analysis Insights](#key-analysis-insights)
* [Project Files](#project-files)

## Project Goal
The main objective of this project is to identify the key drivers of customer churn. By understanding which customers are most likely to leave and why, the business can develop targeted strategies to improve customer retention.

## Tech Stack
* **Database**: SQL Server
* **Data Analysis & Modeling**: Python (Pandas, Matplotlib, Scikit-learn) in a Jupyter Notebook
* **Dashboard & Visualization**: Microsoft Power BI

## How to Run This Project
To replicate this analysis, please follow the steps below:

### Prerequisites
* Microsoft SQL Server Management Studio
* Python 3.x installed
* Microsoft Power BI Desktop

### Instructions
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/Tanmay Thatikonda/Customer-Churn-Analysis-and-Prediction-SQL-Python-PowerBI.git](https://github.com/Tanmay Thatikonda/Customer-Churn-Analysis-and-Prediction-SQL-Python-PowerBI.git)
    ```
2.  **Database Setup:**
    * Open the `SQLQuery5.sql` file in SQL Server Management Studio.
    * Run the script to create the necessary tables and perform initial data cleaning and transformation.
3.  **Run the Analysis & Prediction Model:**
    * Open the `Churn_Prediction.ipynb` file in Jupyter Notebook.
    * Execute the cells sequentially to perform the data analysis, train the machine learning model, and generate predictions.
4.  **View the Interactive Dashboard:**
    * Open the `churn analysis.pbix` file in Power BI Desktop to explore the visualizations and findings.

## Key Analysis Insights
Our analysis uncovered several critical factors that contribute to customer churn:

* **Overall Churn Rate:** The company has an overall churn rate of 27.0%.
* **Contract Flexibility is Risky:** Customers on month-to-month contracts are the most likely to churn, with a rate of 46.5%.
* **Service-Specific Issues:** Customers with Fiber Optic internet service have a churn rate of 41.1%, significantly higher than other service types.
* **Payment Method Matters:** Customers paying by Mailed Check have a much higher churn rate (37.8%) than those using other methods.
* **Predictive Accuracy:** The machine learning model can predict whether a customer will churn with 84% accuracy, providing a powerful tool for proactive retention efforts.

## Project Files
* `SQLQuery5.sql`: SQL script for data extraction and preparation.
* `Churn_Prediction.ipynb`: Jupyter Notebook containing the Python code for data analysis and machine learning.
* `churn analysis.pbix`: The final interactive Power BI dashboard.
* `Data & Resources/`: Folder containing the raw data used in the analysis.
* `report.docx`: A detailed business report summarizing the project's findings and recommendations.

**Tanmay Thatikonda**  
📧 Email: tanmaythatikonda@gmail.com  
🔗 LinkedIn: [Tanmay Thatikonda](https://www.linkedin.com/in/tanmay-thatikonda-199a7a22b/)  
