# Armenian Supermarket Analysis

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1idutznxWlzhCsyVDh6rNjw_iJooy3AzU?usp=sharing)
[![View Presentation](https://img.shields.io/badge/Canva-View%20Presentation-00C4CC?logo=canva&logoColor=white)](https://canva.link/572gpoed269k5y9)

A comparative data analysis project exploring pricing strategies, product discounts, and market patterns across two major Armenian supermarket chains: **Tsiran** and **Yerevan City**.

The project combines web scraping, data preprocessing, statistical analysis, and visualization to investigate differences in product pricing and promotional strategies.

---

## 📌 Research Question & Overview

**How do Tsiran and Yerevan City differ in their pricing and discount strategies, and what patterns can be identified across product categories?**

The objective is to examine how these two Armenian supermarket chains approach product pricing and discounts, and to identify which offers comparatively better value across different product categories.

The analysis focuses on:

- Product prices and discount percentages
- Differences in pricing strategies
- Product categories and catalog distributions
- Branded versus private-label products
- Relationships between product size, price, and discounts

The project aims to provide insights into consumer value and competitive pricing patterns in the Armenian retail market.

## 🛒 Data Sources

The project focuses on two supermarket chains:

- **Tsiran:** [tsiran.am](https://tsiran.am/hy/)
- **Yerevan City:** [yerevan-city.am](https://www.yerevan-city.am/)

Product information was collected through browser automation and subsequently stored in CSV files for analysis.

### Dataset Overview

After preprocessing and cleaning, the datasets contain:

| Supermarket | Final Records |
|---|---:|
| Tsiran | 6,865 |
| Yerevan City | 16,524 |
| **Combined** | **23,389** |

The resulting dataset contains information about:

- Product categories and names
- Private-label classification
- Product sizes and measurements
- Current and original prices
- Discount percentages
- Catalog information

*Note: The datasets represent snapshots of the websites at the time of collection. Prices and product availability may change.*

### Data Use & Scraping Etiquette

This project was developed for educational and research purposes. Product information and prices were collected from publicly accessible supermarket websites.

The collected data should be treated as historical snapshots rather than live commercial information. Website content, product descriptions, and other associated materials remain the property of their respective owners.

Before redistributing the collected datasets, users should review the supermarkets' applicable terms of use and any relevant restrictions on automated access and data reuse.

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

The scraping implementation is included for demonstration and project integrity. The main analysis uses previously collected CSV snapshots.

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

After preprocessing, the two datasets were combined into a single dataset containing **23,389 product records**.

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

The analysis explored several patterns in the collected product data:

1. **Price differences:** Comparing product prices across the two supermarket chains to identify differences in affordability.
2. **Discount strategies:** Examining the proportion of discounted products and how promotional offers are distributed.
3. **Product categories:** Investigating differences in product-category distributions and promotional patterns.
4. **Private-label products:** Comparing the representation of private-label products in each supermarket's catalog.

Additional analysis examined the relationships between product prices, sizes, and discount percentages.

These findings describe the collected product data and should not be interpreted as definitive conclusions about the supermarkets' overall pricing strategies.

## 📊 Visual Highlights

The following visualizations showcase selected results from the analysis.

### Price Comparison

![Average Price Comparison](images/average_price_comparison.png)

### Category and Catalog Distribution

![Category and Catalog Distribution](images/category_and_catalog_distribution.png)

### Branded vs. Non-Branded Products

![Branded vs. Non-Branded Prices](images/branded_vs_nonbranded_prices.png)

### Correlation Analysis

The correlation matrices below provide a closer look at relationships between numerical variables within each supermarket's dataset.

**Tsiran**

![Tsiran Correlation Matrix](images/tsiran_correlation_matrix.png)

**Yerevan City**

![Yerevan City Correlation Matrix](images/yerevan_city_correlation_matrix.png)

## ⚠️ Limitations

Several limitations should be considered when interpreting the results:

- **Snapshot-based data:** The datasets represent information collected at particular points in time and may not reflect current prices or availability.
- **Unequal dataset sizes:** The two supermarkets have different numbers of analyzed products, which can affect direct comparisons.
- **Product comparability:** Products may differ in brand, packaging, size, and other characteristics, making some price comparisons less straightforward.
- **Web scraping reliability:** Website structures and dynamically loaded content may change, potentially affecting the scraping implementation.
- **Data quality:** Some product records contained inconsistent or suspicious values that required cleaning and interpretation.
- **Scope of analysis:** The findings are based on the collected product listings and do not necessarily represent the supermarkets' complete inventories or overall business strategies.

## 📁 Project Structure

```text
Armenian-Supermarket-Analysis/
│
├── images/
│   ├── average_price_comparison.png
│   ├── category_and_catalog_distribution.png
│   ├── branded_vs_nonbranded_prices.png
│   ├── tsiran_correlation_matrix.png
│   └── yerevan_city_correlation_matrix.png
│
├── resources/
│   ├── supermarket_logo.png
│   └── team_logo.png
│
├── .gitignore
├── LICENSE
├── README.md
├── Supermarket_Analysis.ipynb
└── data.zip
```

The `data.zip` archive contains the datasets used in the analysis, while the `images/` directory stores selected visualizations generated by the notebook.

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

3. Extract `data.zip` into a `data/` directory, making sure the CSV files are available to the notebook.

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Supermarket_Analysis.ipynb` and run the analysis cells.

Alternatively, use the **Open in Colab** badge at the top of this README to open the notebook in Google Colab. Make sure the datasets are available in the environment and update the file paths if necessary.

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

## 👥 Team & Contributions

**Project collaborators:**

- Ani Sahakyan
- Elen Karamyan
- Davit Meliksetyan

**My contribution:** Led the data analysis, including data preprocessing, statistical exploration, visualization, and interpretation of findings.

---

*Developed as a collaborative educational project exploring pricing and promotional patterns in the Armenian retail market.*
