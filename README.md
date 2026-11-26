# Armenian Supermarket Analysis

A comparative data analysis project exploring pricing strategies, product discounts, and market patterns across two major Armenian supermarket chains: **Tsiran** and **Yerevan City**.

The project combines web scraping, data preprocessing, statistical analysis, and visualization to investigate differences in product pricing and promotional strategies.

## 📌 Overview

The objective of this project is to examine how two Armenian supermarket chains approach product pricing and discounts, and to identify which offers better value across different product categories.

Using Python and several data science libraries, we collected and analyzed product information from both supermarkets, focusing on:

- Product prices and discount percentages
- Differences in pricing strategies
- Product categories and catalog distributions
- Branded versus non-branded products
- Relationships between product size, price, and discounts

The analysis aims to provide insights into consumer value and competitive pricing strategies in the Armenian retail market.

## 🛒 Data Sources

The project focuses on two supermarket chains:

- **Tsiran:** [tsiran.am](https://tsiran.am/hy/)
- **Yerevan City:** [yerevan-city.am](https://www.yerevan-city.am/)

The original data was collected through browser automation and subsequently stored in CSV files for analysis.

### Dataset Overview

| Supermarket | Initial Records | Final Records |
|---|---:|---:|
| Tsiran | 8,020 | 7,232 |
| Yerevan City | 27,346 | 20,496 |
| **Combined** | **35,366** | **27,728** |

The resulting dataset contains information about:

- Product categories and names
- Private-label classification
- Product sizes and measurements
- Current and original prices
- Discount percentages
- Catalog information

*Note: The datasets represent snapshots of the websites at the time of collection. Prices and product availability may change.*

## 🛠️ Technologies & Libraries

- **Python** – Main programming language
- **Pandas** – Data manipulation and preprocessing
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Label encoding
- **Selenium** – Browser automation and web scraping

## 🔍 Methodology

The project is organized into four main stages.

### 1. Web Scraping

Selenium was used to automate browser interactions and collect product information from both supermarket websites.

The scraping process involved:

- Navigating product categories
- Handling popups and confirmation dialogs
- Interacting with dynamically loaded content
- Switching between product pages and scrolling through listings
- Extracting product information into structured datasets

The scraping implementation is included for demonstration and project integrity. The notebook uses previously collected CSV snapshots for the main analysis.

### 2. Data Preprocessing

Both datasets required extensive cleaning before they could be analyzed.

The preprocessing stage included:

- Removing duplicate and incomplete records
- Correcting misplaced and shifted values
- Handling inconsistent data formats
- Converting product measurements into comparable units
- Cleaning and standardizing price values
- Reconstructing original prices and discount percentages
- Identifying and correcting suspicious measurement values

After preprocessing, the two datasets were combined into a single dataset containing **27,728 product records**.

### 3. Statistical Analysis

The analysis explored individual supermarket characteristics as well as their differences.

Methods included:

- Descriptive statistical summaries
- Covariance and correlation matrices
- Distribution analysis
- Pairplots
- Outlier identification and investigation
- Comparisons of pricing and discount patterns

### 4. Data Visualization

Visualizations were used to communicate the findings and compare the supermarkets.

The project includes:

- Price and discount comparisons
- Scatter plots examining price-discount relationships
- Category and catalog distributions
- Private-label product comparisons
- Three-dimensional analysis of product size, price, and discounts
- Boxplots and correlation heatmaps

## 💡 Key Findings

The analysis revealed several interesting patterns:

- **Tsiran generally had lower product prices**, making it comparatively affordable across much of the analyzed selection.
- **Yerevan City offered more discounts**, with approximately 8% of its products discounted, compared with approximately 6% for Tsiran.
- Yerevan City demonstrated a higher overall discount percentage, suggesting a more extensive promotional strategy.
- Both supermarkets concentrated many discounts around popular product categories, although their promotional patterns differed.
- Tsiran had a higher proportion of private-label products than Yerevan City.
- The relationship between product prices and discount percentages was not particularly strong or consistent.
- Product size, price, and discounts revealed additional patterns, although some unusual values required further investigation.

These findings describe the collected product data and should not be interpreted as definitive conclusions about the supermarkets' overall pricing strategies.

## 📊 Visualizations

The project's visualizations are stored separately to keep the main Jupyter notebook smaller and easier to navigate.

Selected visualizations can be displayed here:

<!-- Add your visualization images below. Example:

![Supermarket Price Comparison](images/price_comparison.png)

![Discount Distribution](images/discount_distribution.png)

![Category Distribution](images/category_distribution.png)

-->

See the `images/` directory for the complete collection of project visualizations.

## 📁 Project Structure

```text
Armenian-Supermarket-Analysis/
│
├── README.md
├── Supermarket_Analysis.ipynb
│
├── data/
│   ├── tsiran.csv
│   └── city.csv
│
├── images/
│   ├── price_comparison.png
│   ├── discount_distribution.png
│   ├── category_distribution.png
│   └── ...
│
└── requirements.txt
```

## 🚀 Getting Started

### Prerequisites

Make sure Python is installed.

Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn selenium jupyter
```

### Running the Project

1. Clone the repository:

```bash
git clone https://github.com/HapBub/Armenian-Supermarket-Analysis.git
```

2. Navigate to the project directory:

```bash
cd Armenian-Supermarket-Analysis
```

3. Make sure the CSV files are located inside the `data/` directory.

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Supermarket_Analysis.ipynb` and run the analysis cells.

### Important Notes

- The main analysis uses previously collected CSV files, so running the notebook does not require scraping the websites again.
- The Selenium scraping section requires a locally configured Chrome browser and compatible ChromeDriver.
- Website structures and dynamically loaded content may change, so the scraping implementation might require adjustments.
- The datasets represent historical snapshots rather than live product information.

## 🎯 Learning Outcomes

This project provided practical experience with:

- Collecting real-world data through browser automation
- Working with large, imperfect datasets
- Designing data-cleaning procedures for inconsistent information
- Applying statistical methods to comparative analysis
- Identifying outliers and investigating data quality issues
- Communicating analytical findings through visualization

## 📚 Additional Resources

- [Tsiran Official Website](https://tsiran.am/hy/)
- [Yerevan City Official Website](https://www.yerevan-city.am/)
- [Project Presentation](https://www.canva.com/design/DAGStFMj45E/ZsYKANJ1YmZiXy10tSdTeA/edit?utm_content=DAGStFMj45E&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

---

*Developed as a practical data analysis project exploring the Armenian retail market.*
