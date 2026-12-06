# Boston Air Workbench

A free, browser-based tool for Community Clean Air Grant groups to check and graph their own air quality sensor data. Johns Hopkins University project with the City of Boston Environment Department, Fall 2026.

## Use it
Double-click `index.html` to open it in Chrome, Edge, Safari or Firefox. No install and no internet needed. Imported files are read on your own computer and never uploaded.

## Features
Organized in tabs: Time series, Calendar, Hour of day, Summary stats, and QA flags. The Measurement menu at the top applies to every tab, and you can link straight to a tab (for example index.html#calendar).

- Import one or more Clarity Node-S hourly CSV exports (combined into one record)
- Timestamps converted from UTC to Boston local time
- Concentration over time chart (hourly or daily means) with EPA 2024 PM2.5 AQI color bands
- Calendar of daily averages, colored by AQI category for PM2.5
- Daily pattern: hour-of-day averages, weekdays vs. weekends
- Summary statistics per sensor: coverage, mean, median, 98th percentile, max hourly, max daily mean, days over 35 µg/m³
- Quality flags: missing values, duplicate hours, flatlines, isolated spikes, high humidity. Nothing is deleted.
- Exports: chart image (PNG), readings with flags (CSV), plotted values (CSV), calendar values (CSV), hourly pattern (CSV), summary table (CSV)
- Built-in user guide

`sample-test-file.csv` has problems planted on purpose, so you can see the quality flags work.

## Put it online (GitHub Pages, free)
1. Create a public GitHub repository and upload `index.html` to the root of the main branch.
2. Go to Settings → Pages → Deploy from a branch → main, /(root) → Save.
3. Open the URL shown when deployment finishes. Anyone with the link can use it.
