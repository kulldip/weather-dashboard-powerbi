# Weather Dashboard — Power BI

A live, interactive weather dashboard built in Power BI, designed first in Figma and powered by real-time weather API data.

![Dashboard Preview](media/DashBoard.png)

### Figma Design

![Figma Design](media/Figma%20Design.png)

### Demo

A short walkthrough of the dashboard's interactivity (drill-through, filters, and live visuals) is available at `media/power bi.mp4`.

## Overview

This dashboard pulls live weather data and presents it through a custom-designed interface — going beyond default Power BI visuals to build something that feels closer to a product than a report.

The UI was designed in Figma before any Power BI work started, so the layout, color system, and card hierarchy were intentional rather than default theme choices.

## Features

- **Live weather data** pulled from a weather API and cleaned/transformed via Power Query
- **SQL Server backend** for structured data storage and modeling
- **Custom DAX measures** for real-time metrics — temperature, precipitation, and AQI breakdown (SO2, O3, PM2.5, PM10, NO2, CO)
- **7-day forecast trend** and hourly breakdown using time-series visuals
- **Drill-through and cross-filtering** across pages for real interactivity
- **Custom-styled visual cards** — AQI gauge, sunrise/sunset, humidity, UV index — matched to the Figma UI design

## Tools & Tech Stack

| Layer | Tool |
|---|---|
| Design | Figma |
| Data Source | Weather API |
| Data Storage | SQL Server |
| ETL | Power Query |
| Modeling & Measures | DAX |
| Reporting | Power BI |

## Files

```
power bi video/
├── readme.md
├── weatherdashboard.pbix   # Power BI project file
└── media/
    ├── DashBoard.png       # Dashboard screenshot
    ├── Figma Design.png    # Original Figma UI design
    └── power bi.mp4        # Screen recording / demo
```

## What I Focused On

The data layer took the most effort — getting the API data clean and modeled well enough that the DAX measures and drill-throughs would hold up reliably. The custom UI came together faster once the underlying model was solid.

## Author

**Kuldip Mhase**
[LinkedIn](https://www.linkedin.com/in/kuldip-mhase/)
