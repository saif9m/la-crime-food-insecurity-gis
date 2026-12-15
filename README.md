# Mapping Crime Vulnerability & Food Insecurity in Los Angeles

**Course:** GEOG 176A — Introduction to Geographic Information Systems and Science (UC Santa Barbara)  
**Tools & Methods:** ArcGIS Pro, Network Analyst (Service Areas), Spatial Joins, Reclassification, Getis-Ord Gi* Hot Spot Analysis, Ordinary Least Squares (OLS) Linear Regression, Bivariate Choropleth Cartography  
**Coordinate System:** NAD 1983 StatePlane California V (FIPS 0405 Feet)

## Overview
This spatial analysis investigates how violent crime exposure and law enforcement accessibility interact with food access across the City of Los Angeles. By combining multi-year crime incident records, USDA SNAP retailer locations, law enforcement station drive-time service areas, and 2020 U.S. Census Block Groups, our team built a composite **Crime Vulnerability Index** and tested its spatial correlation with SNAP retailer density.

![Crime Vulnerability Hot Spots](hotspot-map.jpg)

## My Contributions
* **Spatial Statistics & Modeling:** Built and executed the **Getis-Ord Gi* Hot Spot Analysis** and **Linear Regression** models in ArcGIS Pro to test whether localized crime vulnerability clusters correlated with SNAP retailer density across 2,666 residential Census Block Groups ($Pop \ge 250$).
* **Cartographic Layout & Visual Design:** Designed the **Crime Vulnerability Hot Spots** map layout—including diverging 90%–99% confidence color ramps, excluded low-population masking, custom Gi-Bin distribution histogram inset, scale bar, and metadata—and collaborated on visual styling across the project's multi-map series.

## Data Sources
* **2020 Census Block Groups (Polygon):** Population attributes for spatial aggregation and per-capita normalization (U.S. Census TIGER/Line & ACS 5-Year).
* **Violent Crime Incidents, 2020–2024 (Point):** Geocoded offense records filtered by crime type (LAPD Open Data).
* **SNAP Retailers, 2005–2025 (Point):** Geocoded authorized food retailers used as a proxy for food access (USDA SNAP Locator).
* **LAPD & Sheriff Stations (Point) & LA County Road Network (Polyline):** Street network routing inputs for drive-time accessibility modeling (LA County GeoHub / TIGER).

## GIS Workflow & Methodology
1. **Data Cleaning & Normalization:** Clipped crime incidents, SNAP retailers, and Census Block Groups to the City of Los Angeles boundary, removed geometric sliver polygons, applied a definition query (`Population >= 250`) to filter out non-residential/industrial outliers, and normalized crime and SNAP counts per 1,000 residents via Spatial Joins.
2. **Network Drive-Time Service Areas:** Built a network dataset from the LA County road network and generated 5-, 10-, and 15-minute drive-time service area rings around LAPD and Sheriff stations using ArcGIS Network Analyst, dissolving overlapping polygons into clean accessibility zones.
3. **Crime Vulnerability Index:** Spatially joined service area response zones with normalized block-group crime rates, reclassified both variables onto a standardized ordinal scale, and combined them into a composite Crime Vulnerability Score (2–7).
4. **Spatial Clustering & Regression:**
   * Ran **Getis-Ord Gi* Hot Spot Analysis**, identifying **369 of 2,666 residential block groups (13.8%)** as statistically significant crime vulnerability hot spots at the 95%–99% confidence level ($p < 0.05$).
   * Ran **Linear Regression** comparing Crime Vulnerability against SNAP retailer density per 1,000 residents, discovering that localized spatial clustering explains vulnerability patterns far better than a simple citywide linear relationship ($R^2 \approx 0.01$).
   * Designed a **Bivariate Choropleth Map** to visualize overlapping zones of high crime vulnerability and low SNAP retailer access.

## Additional Project Maps

### Crime Vulnerability vs. SNAP Retailer Rate (Bivariate Choropleth)
![Crime Vulnerability vs SNAP Rate](bivariate-map.png)

### Law Enforcement Drive-Time Service Areas (5, 10 & 15 Minutes)
![Law Enforcement Service Areas](service-areas.png)

### Violent Crime Rate per 1,000 Residents
![Violent Crime Rate](crime-rate.png)

## Key Technical Takeaways
* **Topology & Boundary Precision:** Using `Select By Location` rather than raw clipping and dissolving overlapping network service rings prevented double-counting and sliver artifacts along municipal boundaries.
* **Data Filtering:** Excluding low-population block groups (`Pop < 250`) prevented extreme rate distortion in airports, ports, and industrial corridors.
