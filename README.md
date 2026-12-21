# tesla-gamestop-stock-revenue-dashboard
Extracts Tesla and GameStop stock data with yfinance, scrapes quarterly revenue with BeautifulSoup and plots stock price vs. revenue dashboards using Matplotlib.
# Tesla & GameStop Stock and Revenue Dashboard

A data science project that extracts stock and revenue data for Tesla (TSLA) and GameStop (GME) and visualizes them in dashboards.

## What this project does
- Pulls historical stock prices for TSLA and GME using the `yfinance` library
- Scrapes quarterly revenue data from web pages using `requests` and `BeautifulSoup`
- Cleans the revenue data (removes `$` and `,` and drops empty rows) with `pandas`
- Plots share price and revenue together for each company using `matplotlib`

## Tools and libraries
Python, Jupyter Notebook, yfinance, pandas, requests, BeautifulSoup, matplotlib

## How to run
1. Clone the repository
2. Install dependencies:
   `pip install yfinance bs4 nbformat matplotlib pandas requests`
3. Open `Revenue_Data_and_Building_a_Dashboard-completed.ipynb` in Jupyter
4. Run all cells in order

## Project structure
| Section | Description |
|---|---|
| Question 1 | Extract Tesla stock data |
| Question 2 | Scrape Tesla revenue data |
| Question 3 | Extract GameStop stock data |
| Question 4 | Scrape GameStop revenue data |
| Question 5 | Tesla stock and revenue dashboard |
| Question 6 | GameStop stock and revenue dashboard |

## Author
Muhammad Meer Qureshi
