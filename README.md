# Data-harvesting-Project

Authors: [Ana Pérez](https://github.com/anaperezbarrera), [Laura Martínez](https://github.com/laura-martinez00)

This project scrapes nightlife events in Madrid from [Fourvenues](https://web.fourvenues.com/es/discotecas-top-de-madrid), enriches the results with Google Maps data, and explores the output with maps and charts in R.

## Repository Contents

- `Forvenues_scraper.Rmd`: End-to-end workflow (scraping, cleaning, API enrichment, and visualization)
- `discotecas_tibble1.csv` / `discotecas_tibble1.xlsx`: Example output datasets
- `Distritos.*`: Shapefile used to assign district names to venues

## Quickstart

1. Install system dependencies:
- Firefox
- Java (required by Selenium server setup in the notebook)

2. Install R packages used in the notebook (RSelenium, tidyverse packages, leaflet, sf, shiny, httr, googleway, etc.).

3. Create a `.env` file in the project root:

```env
apiKey=YOUR_GOOGLE_API_KEY
```

4. Open `Forvenues_scraper.Rmd` in RStudio and run sections in order.

## Google Maps API Setup

1. Create a Google Cloud project: [cloud.google.com](https://cloud.google.com/)
2. Enable:
- Geocoding API
- Places API
3. Create an API key in `APIs & Services -> Credentials`
4. Save the key in `.env` as shown above

## Notes

- The notebook now uses a relative CSV output path (`discotecas_data_harvesting.csv`) so it can run across different machines.
- Selenium scraping steps are marked with `eval=FALSE` because they require interactive browser actions (cookies, scrolling, and live page state).
