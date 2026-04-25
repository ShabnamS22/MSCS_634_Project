# Advanced Data Mining Project

## Data-Driven Insights and Predictive Modeling
## Project Overview

This project presents a comprehensive implementation of data mining techniques to extract meaningful insights from real-world transactional data. It integrates multiple stages of the data mining pipeline, including data preprocessing, exploratory data analysis (EDA), regression modeling, classification, clustering, and association rule mining.

The objective of this project is to:

* Analyze customer purchasing behavior
* Build predictive models for transaction values
* Identify customer segments
* Discover hidden relationships between products

The insights derived from this project can support business decision-making, targeted marketing, and recommendation systems.

## Dataset Description

* Dataset Name: Online Retail Dataset
* Source: UCI Machine Learning Repository
* Records: ~500,000 transactions
* Attributes: 8+ features

### Key Features:

* `InvoiceNo` – Unique transaction identifier
* `StockCode` – Product code
* `Description` – Product name
* `Quantity` – Number of items purchased
* `InvoiceDate` – Date of transaction
* `UnitPrice` – Price per item
* `CustomerID` – Unique customer identifier
* `Country` – Customer location

### Why this dataset?

* Real-world transactional data
* Large size suitable for data mining
* Supports multiple analytical techniques

---

## Data Preprocessing

Data cleaning was performed to ensure high-quality input for modeling:

* Removed missing values (especially `CustomerID`)
* Eliminated duplicate records
* Filtered out invalid entries (negative quantity and price)
* Converted date columns to appropriate formats

These steps improved data consistency and reliability.

## Exploratory Data Analysis (EDA)

EDA was conducted to understand patterns and relationships in the data.

### Key Visualizations:

* Distribution plots for Quantity and Unit Price
* Country-wise transaction analysis (bar chart)
* Monthly sales trends (line chart)

### Key Insights:

* Majority of transactions occur in the United Kingdom
* Data exhibits skewness and outliers
* Seasonal patterns are visible in sales trends

## Feature Engineering

New features were created to enhance model performance:

* TotalPrice = Quantity × UnitPrice
* Extracted time-based features (Month, Day, Hour)

These features provided better representation of transaction behavior.

## Regression Modeling
### Models Implemented:

* Linear Regression
* Ridge Regression

### Evaluation Metrics:

* R² Score
* Mean Squared Error (MSE)
* Cross-validation

### Observations:

* Linear Regression performed well due to direct feature relationships
* Ridge Regression helped reduce overfitting

## Classification
### Objective:

Classify transactions as High Value or Low Value

### Models Used:

* Decision Tree Classifier
* K-Nearest Neighbors (KNN)

### Evaluation:

* Accuracy Score
* Confusion Matrix
* ROC Curve and AUC

### Insights:

* Decision Tree provided interpretable results
* KNN performance depended on feature scaling

## Clustering
### Technique:

* K-Means Clustering

### Purpose:

Segment customers based on purchasing behavior

### Results:

* Identified distinct customer groups
* Segments based on spending and purchase volume

## Association Rule Mining
### Technique:

* Apriori Algorithm

### Metrics Used:

* Support
* Confidence
* Lift

### Insights:

* Identified frequently co-purchased products
* Useful for recommendation systems and cross-selling strategies

## Key Findings

* The UK dominates transaction volume
* Strong relationship between quantity and total price
* Customer segmentation reveals distinct buying patterns
* Frequent itemsets highlight product relationships

## Challenges Encountered

* Missing values in key attributes
* Large dataset affecting computation time
* Skewed distributions and outliers
* Complexity in association rule mining

### Solutions:

* Data cleaning and filtering
* Feature engineering
* Efficient transformations and aggregation

## Ethical Considerations

*Data Privacy: Customer identifiers were handled carefully
*Bias: Dataset heavily skewed toward UK customers
*Fairness: Models may not generalize globally

Efforts were made to ensure responsible data handling and interpretation.

## Practical Applications

* Customer segmentation for targeted marketing
* Product recommendation systems
* Inventory optimization
* Sales forecasting

## Technologies Used

* Python
* Pandas, NumPy
* Matplotlib
* Scikit-learn
* mlxtend

## References

1. Han, J., Kamber, M., & Pei, J. (2012). *Data Mining: Concepts and Techniques*
2. Tan, P.-N., Steinbach, M., & Kumar, V. (2019). *Introduction to Data Mining*
3. Pedregosa et al. (2011). *Scikit-learn: Machine Learning in Python*
4. UCI Machine Learning Repository

## Conclusion

This project demonstrates the complete data mining workflow, from raw data preprocessing to advanced modeling techniques. The combination of regression, classification, clustering, and pattern mining provides a comprehensive understanding of customer behavior and supports data-driven decision-making.