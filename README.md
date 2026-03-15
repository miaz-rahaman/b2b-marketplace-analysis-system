# B2B Marketplace Data Analysis Tool

A data pipeline for **collecting, analyzing, and visualizing B2B marketplace data** from platforms like **IndiaMART**.

This project combines **web scraping, statistical analysis, and visualization** to extract meaningful insights from supplier listings, pricing data, and product descriptions.

The system is designed to help researchers, analysts, and businesses understand **market pricing trends, supplier distribution, and product patterns in B2B marketplaces**.

---

# Key Features

## 1. Data Collection

Automated web scraping for IndiaMART with reliability and anti-blocking mechanisms.

Capabilities include:

* Robust error handling and retry mechanisms
* Rate limiting to prevent blocking
* Session persistence
* Rotating User-Agent headers
* Structured data extraction

Supported product categories:

* Industrial Machinery
* Electronics
* Textiles

Additional features:

* Automatic timestamped backups
* Logging for debugging and monitoring
* Modular scraper architecture

---

# 2. Data Analysis

The system performs comprehensive analysis on collected marketplace data.

## Statistical Analysis

* Price distribution analysis
* Supplier geographic distribution
* Supplier experience metrics
* Category-wise product insights
* Product description text analysis

## Supplier Insights

* Supplier experience distribution
* Supplier product volume analysis
* Market concentration insights

## Geographic Insights

* State-wise supplier distribution
* City-wise supplier density
* Regional pricing comparisons

---

# 3. Data Visualization

The tool generates multiple visualizations to help understand market patterns.

### Price Analysis

* Price distribution histograms
* Category-wise boxplots
* Price vs supplier experience correlations
* Regional price comparisons

### Supplier Analysis

* Supplier experience distribution charts
* Product volume charts

### Geographic Analysis

* State-wise distribution plots
* City-wise supplier maps

### Text Insights

* Word cloud of product descriptions
* Keyword frequency visualization

---

# 4. Text Mining & NLP

Advanced analysis of product descriptions using Natural Language Processing techniques.

Capabilities include:

* TF-IDF feature extraction
* Product clustering analysis
* Keyword importance scoring
* Identification of common product terms

These techniques help identify **product trends and common industry terminology**.

---

# Project Structure

```
b2b_marketplace_analysis/
│
├── src/
│   ├── scrapers/
│   │   ├── base_scraper.py
│   │   └── indiamart_scraper.py
│   │
│   ├── analysis/
│   │   └── data_analyzer.py
│   │
│   └── main.py
│
├── data/
│   ├── raw/
│   └── analysis/
│
├── requirements.txt
└── README.md
```

### Module Overview

**base_scraper.py**
Core scraping utilities and shared scraping logic.

**indiamart_scraper.py**
IndiaMART-specific implementation for product data extraction.

**data_analyzer.py**
Handles statistical analysis, visualizations, and text mining.

**main.py**
Entry point for running the scraping and analysis pipeline.

---

# Installation

## 1. Clone the Repository

```bash
git clone <repository-url>
cd b2b_marketplace_analysis
```

## 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

Mac / Linux

```bash
source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Usage

## Run Scraping + Analysis

To scrape data and perform analysis for a specific category:

```bash
python src/main.py --category industrial_machinery
```

---

## Run Analysis Only

If data has already been scraped:

```bash
python src/main.py \
--category industrial_machinery \
--skip-scraping \
--input-file data/indiamart_industrial_machinery.csv
```

---

# Available Categories

* `industrial_machinery`
* `electronics`
* `textiles`

---

# Generated Outputs

The pipeline generates multiple output artifacts.

## Data Files

Raw scraped dataset

```
data/indiamart_<category>.csv
```

Timestamped backup

```
data/indiamart_<category>_YYYYMMDD_HHMMSS.csv
```

---

## Analysis Results

Statistical summary

```
data/analysis_<category>_analysis.json
```

Visualizations

```
data/analysis_<category>_price_analysis.png
data/analysis_<category>_geo_analysis.png
data/analysis_<category>_supplier_analysis.png
data/analysis_<category>_wordcloud.png
```

---

## Logs

Scraper logs

```
data/<category>_scraper.log
```

Analysis logs

```
data/analysis_<date>.log
```

Main process logs

```
data/main_<date>.log
```

---

# Example Insights Generated

The analysis pipeline can reveal insights such as:

* Price ranges across suppliers
* Regional supplier density
* Supplier experience vs product pricing
* Most common product description keywords
* Category-level pricing trends

These insights help identify **market patterns and supplier dynamics in B2B ecosystems**.

---

# Future Improvements

Potential enhancements include:

* Support for additional B2B marketplaces
* Distributed scraping for large-scale data collection
* Interactive dashboards (Plotly / Streamlit)
* Advanced NLP for product similarity search
* Time-series analysis of marketplace trends

---

# Summary

This project provides a **complete B2B marketplace intelligence pipeline**, combining:

* Automated web scraping
* Market data analysis
* Visualization and reporting
* Text mining for product insights

It enables structured exploration of marketplace data to support **market research, supplier analysis, and pricing insights**.
