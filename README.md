# Sales Performance Analysis

## Overview
This project analyzes a retail sales dataset to understand business performance across time, products, and locations. The analysis focuses on identifying sales trends, top-performing sub-categories, high-revenue cities, and seasonal patterns using Python and common data analysis libraries.

## Project Objectives
The main goals of this project are to:
- clean and prepare raw sales data for analysis
- calculate core sales metrics
- identify the best-performing product sub-categories
- identify the cities generating the highest sales
- analyze monthly and yearly sales trends
- examine seasonality patterns across different years
- communicate insights clearly through visualizations

## Dataset
The dataset contains order-level retail sales records with fields such as:
- Order Date
- Ship Date
- Category
- Sub-Category
- City
- Sales
- Postal Code

## Tools and Libraries
- Python
- Jupyter Notebook
- pandas
- matplotlib
- seaborn

## Workflow
### 1. Data Loading
The dataset is loaded into pandas from a CSV file.

### 2. Data Cleaning
The following cleaning steps were performed:
- checked for missing values
- identified rows with null values
- filled missing values in `Postal Code`
- checked for duplicate records
- verified data types
- converted `Order Date` and `Ship Date` to datetime format

### 3. Exploratory Data Analysis
The analysis includes:
- total sales calculation
- sales by sub-category
- sales by city
- monthly sales trend analysis
- yearly sales comparison
- monthly seasonality analysis across years

### 4. Data Visualization
The project includes the following visualizations:
- **Monthly Sales Trend** – line chart showing changes in sales over time
- **Yearly Sales** – bar chart comparing total sales by year
- **Monthly Sales Seasonality** – heatmap showing monthly sales patterns across years

## Key Insights
A few business-oriented insights from the analysis include:
- some sub-categories generate significantly more revenue than others
- a small number of cities contribute a large share of overall sales
- sales vary across months, showing possible seasonal demand patterns
- yearly sales comparison helps reveal whether the business is growing over time

## Repository Structure
```text
sales-performance-analysis/
├── analysis.ipynb
├── README.md
└── train.csv
```

## How to Run the Project
1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   ```
2. Open the project folder.
3. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
5. Open `analysis.ipynb` and run the cells.

