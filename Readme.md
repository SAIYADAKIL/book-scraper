# Book Price Scraper

A Python web scraping project that extracts book data from a practice e-commerce website and saves the results into CSV format.

## Website Used

https://books.toscrape.com/

## Features

- Scrapes book title
- Scrapes book price
- Scrapes availability status
- Scrapes book rating
- Scrapes product link
- Handles multiple pages using pagination
- Saves extracted data into CSV format
- Includes basic request handling

## Technologies Used

- Python
- Requests
- BeautifulSoup
- Pandas
- CSV

## How It Works

1. Sends HTTP requests to multiple book listing pages using Requests.
2. Parses the HTML content using BeautifulSoup.
3. Finds all book cards from each page.
4. Extracts title, price, availability, rating, and product link.
5. Stores the extracted data in a structured list.
6. Converts the list into a table using Pandas.
7. Saves the final output into a CSV file.

## How to Run

Install required libraries:

```bash
pip install -r requirements.txt 