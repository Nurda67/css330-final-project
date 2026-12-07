# Green Taxi Trips and Precipitation in New York City

**CSS 330 Final Project**  
January 2024, Data Wrangling and Visualization

## Research question

How did daily Green Taxi trip counts differ between dry days and days with precipitation in January 2024? The intended audience is the New York City Taxi & Limousine Commission operations planning team.

## Data sources and reuse terms

Both sources cover January 2024 in New York City. The project workbook stores the records on separate sheets, with one row per taxi trip on `Taxi_raw` and one row per day on `Weather_raw`.

| Source | Data used | Download and reuse terms |
|---|---|---|
| NYC Taxi & Limousine Commission (TLC) | 56,551 Green Taxi trip records. Fields include pickup and drop-off timestamps, trip distance, fare, and passenger count. | [TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) · [January 2024 Green Taxi Parquet](https://d37ci6vzurychx.cloudfront.net/trip-data/green_tripdata_2024-01.parquet) · [NYC Open Data reuse FAQ](https://www.nyc.gov/opendata/get-started/FAQs) |
| NOAA National Centers for Environmental Information (NCEI), GHCN-Daily v3 | 31 daily observations for Central Park station `USW00094728`. The fields are precipitation in millimeters and daily minimum and maximum temperature in degrees Celsius. | [Central Park station](https://www.ncei.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND%3AUSW00094728/detail) · [January 2024 CSV](https://www.ncei.noaa.gov/access/services/data/v1?dataset=daily-summaries&stations=USW00094728&startDate=2024-01-01&endDate=2024-01-31&dataTypes=PRCP,TMIN,TMAX&units=metric&format=csv) · [Dataset citation and use constraints](https://www.ncei.noaa.gov/metadata/geoportal/rest/metadata/item/gov.noaa.ncdc%3AC00861/html) |

NYC Open Data provides public data for reuse under its published guidance. For NOAA, cite **Menne et al. (2012), GHCN-Daily v3**, Central Park, January 1–31, 2024, accessed December 5, 2026. [Dataset DOI](https://doi.org/10.7289/V5D21VHZ) · [GHCN-Daily reference article](https://doi.org/10.1175/JTECH-D-11-00103.1)

## Project files

| File | Purpose |
|---|---|
| `CSS330_FinalProject_Jupiter_Notebook.ipynb` | Main notebook with the cleaning log, daily analysis, charts, and ACF/PACF results. |
| `CSS330_NYC_Taxi_Weather_Raw.xlsx` | Input workbook with the original taxi and weather records. |
| `css330_wrangling_analysis.py` | Optional standalone Python version of the analysis. |
| `dashboard_daily.csv` | Derived table with one row per day for Power BI. The notebook regenerates it. |
| `CSS330_Taxi_Dashboard.pbix` | Interactive Power BI report with the daily charts and day-type filter. |
| `CSS330_Final_Project_Report.docx` | Written report on methods, results, limitations, and recommendations. |
| `CSS330_Presentation_5_Slides.docx` | Five slides for the project defense. |

## Reproduce the analysis

1. Download the workbook and notebook from the repository. Keep the workbook name `CSS330_NYC_Taxi_Weather_Raw.xlsx` and put it beside the notebook or in your Downloads folder.
2. Install the dependencies in the Python environment you use to run the notebook.

   ```bash
   python -m pip install pandas openpyxl matplotlib statsmodels notebook
   ```

3. From the folder containing the notebook, run the following command, then select **Run All**.

   ```bash
   python -m notebook CSS330_FinalProject_Jupiter_Notebook.ipynb
   ```

4. Check that the cleaning log shows **56,549 January trips** and **31 matched days**. The final export cell saves `dashboard_daily.csv` in Downloads. If your Downloads folder is elsewhere, update `WORKBOOK` in the setup cell and `output` in the export cell.

### Run the standalone script

Place the same workbook in Downloads or edit `WORKBOOK` near the top of the script. From the folder containing the script, run:

```bash
python css330_wrangling_analysis.py
```

The script prints the analysis and displays the charts. Use the notebook to regenerate the dashboard CSV.

## Analysis workflow

1. **Inspect and clean.** Check data types, missing fields, exact duplicates, and unusual values. Exclude two December 31 pickups. Keep January trips with missing passenger counts or flagged fares and distances in the daily trip totals. The cleaning log records the decisions.
2. **Join by date.** Count trips by their New York pickup date, then match the counts to the daily weather observations. Classify positive `PRCP` values as precipitation days and zero values as dry days. Keep weekday and weekend categories separate.
3. **Compare daily trips.** Use summary statistics, `groupby()`, pivot tables, and Pearson correlation. Plot the daily series, group averages, and precipitation against trip counts.
4. **Analyze hourly patterns.** Count trips in 744 hourly intervals. Use ACF through 192 hours to examine recurrence and PACF through 48 hours to examine lag relationships after accounting for intervening hours.

## Key results

| Measure | Result |
|---|---:|
| January trips included | 56,549 |
| Mean daily trips on 15 dry days | 1,877.3 |
| Mean daily trips on 16 days with precipitation | 1,774.4 |
| Difference in group means | 102.9 fewer trips per day on precipitation days |
| Pearson correlation between precipitation amount and daily trips | −0.034 |
| ACF at 24 hours | 0.832 |
| PACF at one hour | 0.912 |

The difference in group means compares days with and without precipitation. The correlation measures linear association with the **amount** recorded. The 24-hour ACF shows recurring daily patterns in taxi activity.

## Power BI dashboard

Open `CSS330_Taxi_Dashboard.pbix` in Power BI Desktop. The report contains a total-trips card, a daily line chart, a grouped column chart of **mean** trips by day type and precipitation group, and a scatter plot of precipitation versus daily trips. Select **Weekend** in the slicer to compare weekend records and clear it to restore all 31 days.

To rebuild or refresh the data connection, use the notebook's `dashboard_daily.csv`. In Power Query, set `date` to Date, `trip_count` to Whole Number, and `PRCP` to Decimal Number. If `PRCP` loads as text, convert it using the English (United States) locale so decimal points are parsed correctly.

## Limitations and recommendation

The analysis covers one month of recorded Green Taxi trips and precipitation from one station. Holidays, local events, and taxi availability could also affect the daily counts. The data support comparisons within this sample.

Use separate weekday and weekend baselines for planning. Compare several months before using precipitation to adjust those baselines.
