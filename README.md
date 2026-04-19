# Google Reviews Scraper Suite

A comprehensive Python-based toolkit designed to automate the extraction of user-generated content from Google Maps. This suite provides two distinct methodologies for data collection, catering to both static and dynamic web environments.

## Modules

### 1. Static Scraper (BeautifulSoup)
* **Target:** Fast extraction from static HTML elements.
* **Workflow:** Utilizes `Requests` and `BS4` to parse review structures quickly without the overhead of a browser instance.
* **Best for:** Rapid prototyping and lightweight data collection.

### 2. Dynamic Automation (Selenium)
* **Target:** JavaScript-heavy, infinite-scroll pages.
* **Workflow:** Simulates real user behavior via `Selenium WebDriver`. It handles "Load More" triggers, expands long reviews, and extracts metadata that only appears upon interaction.
* **Features:** Captures reviewer names, ratings, full text, relative dates, and direct links to uploaded photos.

## Technical Implementation
- **Data Engineering:** Automated cleaning of scraped strings into structured `.csv` files.
- **Exception Handling:** Robust logic to manage missing elements (e.g., reviews without text) and connection timeouts.
- **Path Management:** Integrated Google Colab drive mounting for direct cloud storage of results.

## Requirements
- Python 3.x
- Selenium & Webdriver Manager
- BeautifulSoup4
- Pandas

## File Descriptions
- `scrapping_GooReviews.ipynb`: Implementation of the BeautifulSoup-based extraction logic.
- `GoogleMaps_Selenium_Suite.ipynb`: Full automation script for dynamic content.

---
*This tool is intended for academic research and data analysis purposes. Please ensure compliance with terms of service when using web scrapers.*
