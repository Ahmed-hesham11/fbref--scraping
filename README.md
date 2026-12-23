# FBref Scraper

A Scrapy spider that collects La Liga passing statistics from FBref (fbref.com). It uses Selenium through scrapy-selenium to load the pages, and a proxy pool and rotating user agents to make requests.

**Stack:** Python, Scrapy, scrapy-selenium, scrapy-proxy-pool, fake-useragent

## Project structure

- fbref/: the Scrapy project
  - spiders/item.py: the item spider, which starts from the La Liga passing stats page
  - settings.py: Scrapy settings, including the proxy pool (PROXY_POOL_ENABLED)
  - items.py, pipelines.py, middlewares.py
- data.csv: CSV output included in the repository
- scrapy.cfg: Scrapy project configuration
- search_results_screenshot.png: screenshot of the search results

## Setup

scrapy-selenium needs Google Chrome and a ChromeDriver that matches your Chrome version. Install the Python packages with:

    pip install scrapy scrapy-selenium scrapy-proxy-pool fake-useragent

## How to run

From the repository root:

    scrapy crawl item

To save the output:

    scrapy crawl item -o output.json
    scrapy crawl item -o output.csv

## Author

Ahmed Hesham · [GitHub](https://github.com/Ahmed-hesham11) · [LinkedIn](https://www.linkedin.com/in/ahmed-hesham-76a29a285/)
