# Covid-19 Analysis (Power BI)

**Tools:** Power BI, DAX
**Data source:** [Our World in Data — COVID-19 dataset](https://ourworldindata.org/covid-deaths) (`owid-covid-data.xlsx`)

An interactive Power BI dashboard analyzing global COVID-19 case and death data
by country and continent, covering data through mid-2021.

## Dashboard

![Dashboard Screenshot](Dashboard_covid19_screenshot.png)

## Key Findings
- **Top 10 countries by total cases:** United States (~34M) and India (~31M)
  lead by a wide margin, followed by Brazil (~19M); the remaining seven
  countries in the top 10 each sit in the 4-6M range.
- **Asia and Europe drive the largest shares of new cases by continent**, with
  North and South America also contributing substantial shares; Africa
  consistently shows the smallest share across both new cases and total deaths.
- **Median age varies more within continents than between them** - Europe
  shows the widest spread of country-level median ages, while Africa has only
  sparse data coverage for this field in the source dataset.
- **Global totals (as of the dataset's mid-2021 cutoff):** ~191M total cases,
  ~530K new cases, ~4M total deaths.

## A data-quality note (worth knowing if you use this dataset yourself)
The OWID COVID dataset mixes country-level rows with aggregate rows (`World`,
continent names, income-group names) in the same `location` column. Any SUM
measure needs to filter to `continent IS NOT NULL` first, or aggregate and
country rows get summed together and inflate totals several times over. This
dashboard's measures are filtered accordingly.

## What this covers
- Top 10 countries by total cases
- Total deaths by continent
- New cases by continent
- Top 5 countries by total cases over time (trend line)
- Median age by continent and country
- KPI cards: total cases, new cases, new deaths

## Files
- `Covid-19_Analysis_PROJECT2.pbix` - the Power BI report file
- `dashboard_screenshot.png` - static preview of the dashboard
- Raw data: not included in this repo (16MB+); see the source link above to
  download the same file used here
