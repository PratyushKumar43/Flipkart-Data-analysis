# Flipkart Data Analysis with PySpark

## 📊 Project Overview

This project demonstrates data engineering and analysis capabilities using Apache Spark (PySpark) on Flipkart e-commerce dataset. The analysis focuses on product ratings, categories, and revenue insights to understand customer preferences and business performance.

## 🗂️ Project Structure

```
Flipkart Data Analysis/
├── Flipkart Pyspark Project.ipynb    # Main Jupyter notebook with PySpark analysis
├── Flipkart.csv                      # Raw dataset (5,246 products)
├── flipkart-pyspark-project.pdf      # Project documentation/report
└── README.md                         # Project documentation
```

## 📋 Dataset Description

The Flipkart dataset contains **5,246 product records** with the following features:

| Column | Description |
|--------|-------------|
| `id` | Unique product identifier |
| `title` | Product name/title |
| `Rating` | Average customer rating (1-5 scale) |
| `maincateg` | Main product category (Men, Women, etc.) |
| `platform` | Sales platform (Flipkart) |
| `actprice1` | Actual product price |
| `norating1` | Number of ratings received |
| `noreviews1` | Number of reviews received |
| `star_5f` to `star_1f` | Count of 5-star to 1-star ratings |
| `fulfilled1` | Fulfillment status |

## 🛠️ Technologies Used

- **Apache Spark (PySpark)** - Distributed data processing
- **Python** - Programming language
- **Jupyter Notebook** - Interactive development environment
- **Spark SQL** - SQL queries on distributed data

## 🔍 Analysis Performed

### 1. Data Exploration & Cleaning
- **Schema Analysis**: Examined data types and structure
- **Missing Data Handling**: 
  - Identified null values across all columns
  - Dropped rows with critical missing data
  - Filled missing ratings with 0 and missing categories with "Men"

### 2. Data Quality Assessment
- Descriptive statistics generation
- Data type validation
- Missing value analysis and treatment strategies

### 3. Business Intelligence Queries

#### High-Quality Products Analysis
- **Filter Criteria**: Products with ratings > 4.0
- **Purpose**: Identify top-performing products for inventory optimization

#### Category Performance Analysis
- **Average Rating by Category**: Calculate mean ratings across product categories
- **Revenue Analysis by Category**: Aggregate sales performance metrics
- **Insights**: Understand which categories perform best

### 4. Data Persistence
- **Output**: Processed data saved as Spark table `Flipkart_Data_Analysis_table`
- **Format**: Overwrite mode for reproducible results
- **Access**: SQL queries enabled for further analysis

## 🚀 Key Features

- **Scalable Processing**: Leverages Spark's distributed computing capabilities
- **Data Quality Assurance**: Comprehensive missing data handling
- **Interactive Analysis**: Jupyter notebook environment for exploratory data analysis
- **SQL Integration**: Spark SQL queries for business intelligence
- **Reproducible Pipeline**: Structured workflow from raw data to insights

## 📈 Key Insights

1. **Product Quality Distribution**: Analysis of high-rated products (>4.0 rating)
2. **Category Performance**: Men's and Women's categories performance comparison
3. **Rating Patterns**: Understanding customer satisfaction across different product segments
4. **Data Quality**: Successfully handled missing values in ~5,246 product records

## 🔧 Setup & Usage

### Prerequisites
- Apache Spark 3.x
- Python 3.7+
- Jupyter Notebook
- PySpark library

### Running the Analysis
1. Ensure Spark session is properly configured
2. Load the `Flipkart.csv` dataset
3. Execute cells in `Flipkart Pyspark Project.ipynb` sequentially
4. View results in notebook outputs and saved Spark table

### Data Pipeline Steps
1. **Data Ingestion**: Load CSV with schema inference
2. **Data Cleaning**: Handle missing values and data quality issues
3. **Transformation**: Apply business logic and filtering
4. **Analysis**: Generate insights through aggregations
5. **Storage**: Save processed data for future use

## 📊 Sample Queries

```sql
-- View processed data
SELECT * FROM flipkart_data_analysis_table LIMIT 10;

-- High-rated products analysis
SELECT maincateg, AVG(Rating) as avg_rating 
FROM flipkart_data_analysis_table 
WHERE Rating > 4.0 
GROUP BY maincateg;
```

## 🎯 Business Value

- **Product Recommendation**: Identify high-quality products for promotion
- **Category Optimization**: Focus resources on best-performing categories  
- **Customer Insights**: Understand rating patterns and preferences
- **Inventory Management**: Data-driven decisions for stock optimization

## 🔮 Future Enhancements

- **Advanced Analytics**: Machine learning models for price prediction
- **Real-time Processing**: Streaming data analysis capabilities
- **Visualization**: Interactive dashboards using Spark + visualization tools
- **A/B Testing**: Framework for product performance testing

## 📝 Notes

- Dataset contains e-commerce data suitable for retail analytics
- PySpark enables scalable analysis for larger datasets
- Modular code structure allows for easy extension and modification
- Results demonstrate practical application of big data technologies

---

**Author**: Data Engineering Project  
**Technology Stack**: PySpark, Jupyter, Apache Spark  
**Dataset Size**: 5,246 product records  
**Last Updated**: August 2025