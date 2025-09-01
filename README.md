# Jumia Web Scraping Project

## Overview
This project demonstrates web scraping of *Jumia Nigeria* to collect product information(Bags), clean the data, and visualize insights.  
It is designed as a *portfolio project* for data analysis, showing skills in scraping, data cleaning, and visualization.

---

## Folder Structure

jumia_webscraping/
├── jumia_scraper.py          # Python script for scraping and processing
├── jumia_scraping.ipynb      # Jupyter Notebook
├── README.md                 # Project explanation
├── data/
│   ├── raw/jumia_raw.csv
│   └── processed/jumia_clean.csv
└── visuals/
├── boxplot.png
├── histplot.png
├── scatter.png
└── lineplot.png


---

## How to Run

### Using Python Script
1. Open *Command Prompt* or *Anaconda Prompt*  
2. Navigate to the project folder:
```bash
cd path\to\jumia-webscraping

3. Run the script
python jumia_scraper.py

4.	The script will:
	•	Scrape all pages of the Jumia category.
	•	Save raw data in data/raw/jumia_raw.csv.
	•	Clean the prices and save processed data in data/processed/jumia_clean.csv.


Using Jupyter Notebook
	•	Open jumia_scraping.ipynb in Jupyter Notebook or JupyterLab.
	•	Run each cell to scrape, clean, and visualize the data.   

Sample Results

Scraped Data
Boxplot
Lineplot
Scatterplot
Histplot

Tools & Libraries
	•	Python 3.x
	•	Pandas
	•	Requests
	•	BeautifulSoup4
	•	Matplotlib (for visualizations)

Notes
	•	The raw folder contains the original scraped data (untouched).
	•	The processed folder contains cleaned, numeric price data ready for analysis.
	•	Screenshots in the visuals folder provide visual summaries of the data.


GitHub Repository

You can view or download the full project here:
https://github.com/mercyedwin-livingdata/jumia-webscraping

Author

Mercy Edwin
Data Analyst Portfolio Project
