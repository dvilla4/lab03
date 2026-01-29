# COVID-19 in the United States (2020)
### GEOG 458 – Lab 3: Web Map Application

This project presents two interactive web maps visualizing COVID-19 impacts across the United States at the county level for the year 2020. The maps were created using Mapbox GL JS and demonstrate two common thematic mapping techniques: a choropleth map and a proportional symbol map.

---

## Overall Overview

The purpose of this project is to explore spatial patterns of COVID-19 cases and case rates across U.S. counties while practicing web-based GIS development. 

The two maps included are:
1. **COVID-19 Case Rates (Choropleth Map)**  
   - Displays COVID-19 case rates (cases per 1,000 residents) by county.
   - Allows users to click on counties to view detailed statistics.

2. **COVID-19 Total Cases (Proportional Symbol Map)**  
   - Uses proportional circles to represent total COVID-19 cases by county.
   - Larger circles indicate higher case counts.

---

## Maps

- **Choropleth Map (Case Rates):**  
  https://dvilla4.github.io/lab03/map1.html

- **Proportional Symbol Map (Total Cases):**  
  https://dvilla4.github.io/lab03/map2.html

---

## Libraries Used

- **Mapbox GL JS**
- **HTML / CSS / JavaScript**
- **GitHub Pages** for hosting
- **Mapshaper** for data processing

---

## Sources

- **COVID-19 Case Data:**  
  The New York Times COVID-19 dataset

- **Population Data:**  
  2018 ACS 5-Year Estimates

- **County Boundaries:**  
  U.S. Census Bureau

The datasets were processed and provided for this lab to support thematic mapping. COVID-19 case rates were calculated as cases per 1,000 residents.

---

## Data Processing

- Shapefiles were converted to GeoJSON format using Mapshaper.
- Unnecessary attributes were removed to reduce file size.
- Geometries were simplified for improved web performance.
- All datasets use a geographic coordinate system compatible with Mapbox GL JS.

---

## Map Features

- Interactive popups showing county-level statistics
- Custom legends for both maps
- Dark-themed basemap for visual contrast
- Proportional symbol scaling based on case counts
- Albers projection applied for U.S.-focused visualization

---
