# Books Web Scraper

A simple Python web scraper that extracts book data from http://books.toscrape.com and saves it into a CSV file.

## Project Description

This project demonstrates a basic web scraping workflow using Python.  
The script collects book information from the first page of the website and stores it in a structured CSV file for further analysis or processing.

The scraper extracts:

- Book Title
- Price
- Availability

The goal of this project is to showcase practical skills in web scraping, data extraction, and file handling using Python.

---

## Technologies Used

- Python
- Requests
- BeautifulSoup
- CSV
- HTML parsing

---

## Project Structure

```
books-web-scraper/
│
├── scraper.py
├── books.csv
├── requirements.txt
└── README.md
```

---

## Installation

Clone the repository:

```
git clone https://github.com/your-username/books-web-scraper.git
```

Navigate to the project folder:

```
cd books-web-scraper
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## Usage

Run the scraper:

```
python scraper.py
```

After execution, a CSV file will be created:

```
books.csv
```

---

## Example Output

```
Title,Price,Availability
A Light in the Attic,£51.77,In stock
Tipping the Velvet,£53.74,In stock
Soumission,£50.10,In stock
```

---

## Features

- Scrapes book data from a real website
- Extracts structured information
- Saves results into CSV
- Clean and simple Python implementation
- Easy to extend for multiple pages

---

## Future Improvements

- Scrape multiple pages
- Export to Excel or JSON
- Add logging
- Add error handling
- Convert to reusable scraping module

---

## Author

Marc Abdel Massih  
Computer Engineering Graduate  
Python & Automation Developer