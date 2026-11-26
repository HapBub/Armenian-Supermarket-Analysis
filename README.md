# Armenian Supermarket Analysis

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1YnYVSOrw_RrsWQ-sS8FPYRD50dllmout?usp=sharing)

A comparative data analysis project exploring pricing strategies, product discounts, and market patterns across two major Armenian supermarket chains: **Tsiran** and **Yerevan City**.

The project combines web scraping, data preprocessing, statistical analysis, and visualization to investigate differences in product pricing and promotional strategies.

<p align="center">
  <img src="resources/supermarket_logo.png"
       alt="Tsiran and Yerevan City logos"
       width="450">
</p>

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
  
<img width="1400" height="500" alt="image" src="https://github.com/user-attachments/assets/a39028a3-c8ce-4bb3-ac82-7d240c03ce48" />

Product information was collected through browser automation and subsequently stored in CSV files for analysis.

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

**1. Tsiran generally had lower product prices.**

Tsiran appeared comparatively more affordable across much of the analyzed product selection.

![Supermarket Price Comparison](images/price_comparison.png)

**2. Yerevan City offered discounts on a larger proportion of its products.**

Approximately 8% of Yerevan City's analyzed products were discounted, compared with approximately 6% for Tsiran.

![Discount Distribution](images/discount_distribution.png)

**3. The supermarkets demonstrated different product-category and promotional patterns.**

Their discount distributions varied across categories, suggesting differences in how promotions were distributed throughout their product selections.

![Category Distribution](images/category_distribution.png)

**4. Tsiran had a higher proportion of private-label products.**

This represents another notable difference in the composition of the two supermarkets' analyzed product selections.

Additional analysis also suggested that the relationship between product prices and discount percentages was not particularly strong or consistent.

These findings describe the collected product data and should not be interpreted as definitive conclusions about the supermarkets' overall pricing strategies.

## 📊 Additional Visualizations

The project's visualizations are stored separately to keep the main Jupyter notebook smaller and easier to navigate.

See the `images/` directory for the complete collection of project visualizations, including price comparisons, discount distributions, category analysis, and statistical plots.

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
└── resources/
    ├── supermarket_logo.png
    └── team_logo.png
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

Alternatively, use the **Open in Colab** badge at the top of this README to open the notebook in Google Colab.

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

<p align="center">
  <img src="resources/team_logo.png"
       alt="Project team logo"
       width="180">
</p>

## 📚 Additional Resources

- [Tsiran Official Website](https://tsiran.am/hy/)
- [Yerevan City Official Website](https://www.yerevan-city.am/)
- [Project Presentation](https://www.canva.com/design/DAGStFMj45E/ZsYKANJ1YmZiXy10tSdTeA/edit?utm_content=DAGStFMj45E&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

---

*Developed as a collaborative educational project exploring pricing and promotional patterns in the Armenian retail market.*
