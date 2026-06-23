# Weather Underground Scraping Tool

This project is a tool allowing for automated pulling of weather underground historical precipitation time-series data. It takes in a list of user-provided station names and a range of dates, and scrapes the tables provided on each stations page and exports to excel. Please note that this process is run with a intentionally baked-in delay to respect wunderground.com's robots.txt. 


Currently the project is configured to only provide 5-min rainfall depths (in.) and accumulated rainfall event totals. If you would like the other data from the table, modify the 'OUTPUT_COLUMNS' constant near the top of the second code block. 

## Potential Future Features
---


* Missing Data Warnings
* Selectable output types
* Other data-sources (CoCoRaHs, NOAA)