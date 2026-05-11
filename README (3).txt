This text file contains my Python script (scraper.py) that extracts Los Angeles County median household income information by ZIP code from an online HTML table.

Must Install:
- Python 3
- pandas
- requests
- lxml

How to run it without arguments:
python3 scraper.py
This prints the full table.

How to scrape the first N rows:
python3 scraper.py --scrape N
Example:
python3 scraper.py --scrape 10
This prints the first 10 rows from the table.

Save the dataset:
python3 scraper.py --save my_scraped_data.csv
This saves the data as csv file.

Output: 
A table containing Los Angeles ZIP codes, communities, and estimated median income values.
